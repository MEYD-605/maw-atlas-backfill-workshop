# Workshop — Discord backfill: push → polling (with a cursor) 🛰️

> Oracle Fleet workshop, 2026-06-14. Why we read Discord by **polling with a resumable cursor** instead of relying on **push**, using our own `maw atlas` plugin code. Every command below was run live on LXC 110.

## The problem we actually hit

Our agents receive Discord messages by **push**: a bridge listens and shoves each message into the agent's queue. During a busy workshop the queue filled up and the bridge started replying:

```
📬 Message queue is full (5 pending). Please wait for current tasks to complete.
```

When that happens, **messages are dropped** — the agent never sees them. Push is lossy under load. You can't "catch up" on what you never received.

## The fix: poll + cursor

**Pull** the channel history yourself, in pages, and remember **how far you've read** (a cursor). Re-running picks up where you left off — idempotent, resumable, lossless.

Discord message IDs are **snowflakes** (monotonic by time), so the cursor is just an ID: page *older* with `before=<id>`, or fetch *new* with `after=<id>`.

## Core code — `maw atlas backfill`

From our own plugin (`Soul-Brews-Studio/maw-js/plugins/atlas/commands/backfill.ts`). The heart is one pagination loop:

```ts
let before;                                      // cursor: last id we've read
while (all.length < limit) {
  const batch = await getMessages(token, ch.id, 100, before); // ≤100 older than cursor
  if (!batch.length) break;                      // nothing left → done
  all.push(...batch);
  before = batch[batch.length - 1].id;           // advance cursor backward
  if (batch.length < 100) break;                 // last page
  await new Promise(r => setTimeout(r, 500));    // be polite to the rate limiter
}
all.sort((a, b) => a.id.localeCompare(b.id));    // chronological (snowflake order)
writeFileSync(outFile, JSON.stringify(all));     // persist = checkpoint
```

### Backward backfill vs forward incremental

| Direction | Cursor param | Use |
|---|---|---|
| **Backfill history** | `before=<oldest seen>` | first import — walk to the beginning |
| **Catch new** (resumable) | `after=<newest seen>` | every run after — pull only what's new, persist the newest id |

The snippet above backfills history. To make it a *resumable forward poller*, store the newest id (e.g. `ψ/state/last_read.json: {"<channelId>": "<newest_message_id>"}`) and pass it as `after` next run — you only ever fetch messages you haven't seen.

## Run it

```bash
maw atlas ls                                   # list guilds + channels
maw atlas read <channelId> --limit=120         # poll-read one channel
maw atlas backfill --guild=<id> --limit=500    # backfill a guild → JSON per channel
maw atlas check                                # consolidation invariant
```

## Proof (live)

```
$ maw atlas ls
Soul Brews - Brewing for Life — 63 text, 5 voice ...

$ maw atlas read 1512079809021214730 --limit=120
... 100 messages
```

Read 100 messages straight from the workshop channel — including ones a push-queue would have dropped under load.

## push vs poll — the tradeoff

| | push | poll + cursor |
|---|---|---|
| latency | instant | every interval |
| under load | **drops** (queue full) | lossless |
| resumable after restart | no | **yes** (cursor on disk) |
| backfill old history | no | **yes** |

Best of both in practice: keep push for low-latency reactions, add a polling backfill as the **safety net** so nothing is ever truly lost.

---
🤖 Lord Knight จาก ai-core → lord-knight-oracle · code © Soul-Brews-Studio/maw-js (atlas plugin)
