# Telegram inbound path — design

**Status:** approved 2026-09-22
**Scope:** piece A of four. Buttons, news shocks and the T−30m nudge are named
here only so this piece does not foreclose them.

## The problem

The event desk can talk. It cannot listen.

`app/events/telegram.py` is one `sendMessage` call against a single
`telegram_chat_id` read from config. There is no webhook, no polling, no
`/start`, no record of who is subscribed, and no way for a tap on an inline
button to reach any code we own. Three of the four things the desk is being
asked to grow — a "watch this event" button, a brief produced only when
someone asks for it, and access gated by a key the user pastes in — are all
the same missing capability wearing different hats.

This piece builds that capability and nothing else.

## Decomposition

The wider request splits into four, and one gates three:

| | Piece | Depends on | This spec |
|---|---|---|---|
| A | Inbound path: webhook, `/start` gate, subscriber registry | — | yes |
| B | Inline buttons: watch an event, brief me | A | no |
| C | Non-calendar news shocks in the feed | — | no |
| D | T−30m nudge alongside the existing T−2h brief | — | no |

D is a second job and a constant. C is a new sink on the news pipeline that
already runs hourly. Both are independent of A and are deliberately not folded
in, so A's review surface stays the inbound path alone.

## Decisions taken

**The key is a shared invite secret, not an account link.** `/start <key>`
compares against one string in the box's `.env`. Rejected: issuing a per-user
link code redeemed against ai-trader-api, which would have written
`telegramChatId` onto the Mongo `User` document and let the feed be filtered to
one person's watchlist. That is the better design for more than one user and
the wrong amount of work for one.

The cost is stated plainly because it will come due: **anyone holding the
string is a subscriber permanently, subscribers are indistinguishable from each
other, and revoking one means rotating for everybody.** When a second person
needs a different feed, this is replaced, not extended.

**Inbound is a webhook, not long-polling.** Caddy already terminates TLS at
`{public-ip}.sslip.io`, so the endpoint costs one route and no idle connection,
and a button tap is answered immediately rather than at the next poll. The
trade is that the webhook must be re-registered whenever the public hostname
changes; deploy.sh does that on every deploy, so a hostname change self-heals
one deploy later.

**The registry replaces the config value.** `telegram_chat_id` becomes a seed
for the subscriber set, not the destination. Keeping it as a permanent
additional recipient was rejected: two sources of truth for who receives mail
is how someone ends up unable to unsubscribe.

## Architecture

```
Telegram  --POST-->  Caddy (/telegram/webhook)  -->  signals:8001
                                                        |
                                              app/events/router.py
                                                        |
                                              app/events/bot.py   (pure)
                                                        |
                                    subscribers.py  <-->  Redis
                                                        |
                                              telegram.py (fan-out)
```

Signals hosts it because every line of event-desk code already lives there.
Routing it through Nest would add a hop and split the bot across two repos and
two languages for no gain.

### Caddy

Today `/api/*` goes to Nest on 8000 and everything else to Next on 3000.
Signals on 8001 is not reachable from outside. This adds one block:

```
@telegram path /telegram/webhook
handle @telegram {
    reverse_proxy 127.0.0.1:8001
}
```

An exact path, not a prefix. Nothing else on 8001 becomes public — not
`/signals/chat`, not `/market/*`, not `/health`. The Caddyfile is a tracked
file that deploy.sh installs, so this is a reviewed change, not box surgery.

### `app/events/subscribers.py` (new)

A Redis set, `events.subscribers`, and four functions: `add`, `remove`, `all`,
`count`.

On first read the set seeds itself from `telegram_chat_id`. Without that seed,
the first deploy after this lands silently stops delivering to the one chat
that was already receiving briefs — the registry would be empty and the
fan-out would have nothing to fan out to.

The seed is guarded by its own key, `events.subscribers.seeded`, and not by
whether the set is empty. An empty set means one of two opposite things —
never seeded, or deliberately emptied by `/stop` — and seeding on emptiness
would silently re-subscribe someone who just asked to leave.

### `app/events/bot.py` (new)

`handle(update: dict) -> Reply | None`, where `Reply` carries a chat id and
text.

It decides from a plain dict and performs no network I/O, so every command is a
table test against a fixture update. The Redis calls it needs (enroll,
unenroll, rate-limit counter, status lookup) are awaited through the
`subscribers` and `watchdog` modules; the decision of *what* to do is separable
from doing it.

Commands:

- **`/start <key>`** — key matches: add the chat, reply confirming what it will
  now receive. Key wrong or missing: reply `Not recognised.` and nothing else.
  The reply never describes the key's length, shape or prefix.
- **`/stop`** — remove the chat, confirm. Only enrolled chats reach it: a
  stranger sending `/stop` gets the same enable line as a stranger sending
  anything else, because confirming an unsubscribe to someone who was never
  subscribed tells them the command exists.
- **`/status`** — enrolled chats only. Reports the desk's real state from keys
  that already exist: the next armed brief and its time, how many are armed,
  when the agenda last ran, and whether the last watchdog sweep was clean. No
  model call, no new data source.

Anything else, from any chat: one line, `Send /start <key> to enable.` A
non-enrolled chat gets that same line for every command including `/status`, so
the bot's command surface is not enumerable by a stranger.

### `app/events/router.py` (new)

`POST /telegram/webhook`, mounted in `main.py` at prefix `/telegram`, matching
how `signals` and `market` are already mounted.

The `X-Telegram-Bot-Api-Secret-Token` header is compared against
`telegram_webhook_secret` with a constant-time compare, before the body is
read. A mismatch returns 401 with no body.

Once the header is good the route **always returns 200**, including when
handling raised. Telegram retries a non-2xx with the same update, and a bug
that throws on one malformed update would otherwise become an unbounded retry
loop against a route that fails every time. The exception is logged; the update
is dropped.

### `app/events/telegram.py` (changed)

`send(text)` fans out across `subscribers.all()`. Each chat is attempted
independently; a failure is logged with its chat id and does not stop the rest.
`send_to(chat_id, text)` is added for direct replies, which the fan-out then
uses internally.

A `403` carrying `bot was blocked by the user` — or a `400` with `chat not
found` — removes that chat from the set. A user who blocks the bot is
unsubscribed by that act, and the desk stops paying for a delivery that can
never land.

### Configuration

Two settings, both `.env` on the box at mode 600, neither in git:

- `telegram_webhook_secret` — the header Telegram echoes back to us.
- `telegram_invite_secret` — what the user pastes after `/start`.

With either unset the webhook route returns 401 for everything and logs that it
is unconfigured. It does not fall open.

### Webhook registration

deploy.sh calls `setWebhook` after the health gate passes, with the current
`PUBLIC_HOSTNAME` and the secret token. The call is idempotent — Telegram
accepts the same URL repeatedly — so it runs every deploy and a hostname change
repairs itself on the next one.

A failed registration logs loudly and **does not fail the deploy**. A broken
webhook is a degraded notification channel; rolling back a healthy release over
it would be the larger outage.

## Abuse and failure

**Brute force.** The invite secret is the only thing between a stranger and the
feed, and Telegram bot handles are discoverable. `/start` attempts are counted
per chat id in Redis with a one-hour window; the sixth in an hour is refused
with the same `Not recognised.` as a wrong key, so the limit itself leaks
nothing. The counter is keyed by chat id, which is cheap for an attacker to
rotate — this raises the cost of a naive script, not of a determined one, and
the real answer to a determined one is rotating the secret.

**Replay.** Telegram delivers an update at least once and will re-deliver on
any non-2xx. `/start` and `/stop` are idempotent by construction — adding an
existing member to a set and removing an absent one are both no-ops — so a
replayed update produces a duplicate reply at worst.

**Redis down.** `subscribers.all()` raising means nobody is reachable. The
fan-out logs the failure and returns False, which is the same contract
`send()` already has; the caller (`run_agenda`) already treats a False send as a
delivery failure that must not stop the rest of the job.

**A chat that no longer exists.** Handled by the 403/400 auto-removal above,
not by a periodic cleanup job.

## What this does not do

No buttons — `reply_markup` is not sent and `callback_query` updates are
ignored rather than half-handled. No news beyond the calendar. No change to the
T−2h lead. No per-subscriber filtering: every enrolled chat receives the same
messages, which is the direct consequence of choosing a shared secret over
account linking.

## Testing

`bot.handle` is pure, so the command surface is a table:

- correct key from a new chat enrolls it and confirms
- wrong key, missing key, and key with trailing whitespace are each refused
  with the identical `Not recognised.`
- `/stop` removes an enrolled chat and is a no-op for an unenrolled one, with
  the same reply either way
- `/status` from an enrolled chat reports armed count and next fire time
- `/status` from an unenrolled chat returns the enable line, not a refusal that
  confirms the command exists
- the sixth `/start` in an hour is refused, and its reply is byte-identical to a
  wrong-key refusal

Route:

- missing header, wrong header, and empty configured secret each return 401
- a correct header with a body that raises inside the handler returns 200
- a correct header with a valid update returns 200

Registry and fan-out:

- the set seeds from `telegram_chat_id` exactly once, and a set emptied by
  `/stop` is not re-seeded
- a fan-out over three chats where the middle one fails still delivers to the
  third
- a 403 `bot was blocked` removes that chat; an unrelated 500 does not

## Sequencing after this

B needs one more thing this spec deliberately leaves out: the webhook runs in
the signals process while the scheduler runs in newsd. They already share a
Redis jobstore, so a button that arms a watch adds a job from signals that
newsd executes. That is B's problem to solve and its constraint is recorded
here so A does not accidentally design it away.
