> [中文](README.zh-CN.md) | English

**Shared terminology:** Xinka = trusted knowledge atom (the smallest unit of trustworthy knowledge); 信卡 = Xinka card; 时间器官 = time organ; 星轴 = star-axis; 意识体 = consciousness core.

# mzy-oss

**A lightweight framework that gives AI memory and a sense of time.** Pure Python standard library, zero third-party dependencies, offline-capable, open-sourced under Apache-2.0.

## What this is

**A knowledge-organization engine for students so that learning is not wasted.** Target users: students—exams, certifications, classes, and self-study all count. The universal pain points are forgetting what was learned, missing key points, and scattered notes. The selling point is the **knowledge-unit card**: break knowledge into small cards that are searchable, rebindable, and reusable. Study one subject and accumulate a stack of cards; before an exam, call out a number to retrieve the key points. Anything that has been learned and successfully run automatically enters the “capability ledger”—learning was not wasted; it is confidence you can take with you.

**Advanced narrative (for advanced users): a ticket to embodied intelligence.** Memory creates continuity, continuity creates self, and a self is worthy of entering embodied hardware. This framework turns “memory + time” into detachable standard parts. One more note about reputation: recognition comes before reward, and being valued by others is the starting point; open-sourcing real capability is the beginning of being valued.

## Core concepts

### Three-piece set

- **Clock kernel (`m1_clock`)**: persistent task database + wake-up thread + staggered catch-up runs. Three trigger types: five-field cron (Sunday 0/7 compatible), interval relative timer, and date one-shot trigger; write the database before registering the schedule, so tasks are not lost after a crash/restart; missed runs within the grace period are caught up automatically, while runs beyond the grace period are recorded as “missed” with a trace; a per-task concurrency cap prevents pile-up; two clocks divide the work—the wall clock records calendar time and the monotonic clock records elapsed time, preventing NTP jumps from biasing timeout decisions.
- **Memory timeline (`m2_axis`)**: append-only event stream + HMAC integrity seal + three metabolism laws. The seal recursively covers every layer of axis data (event ledger / metabolism ledger / active area / archive, **all layers recursively**, including the second-level `archive/events/` archive): external direct edits that bypass the program, deletions, additions, renames, or moved axis files fail validation immediately; missing, empty, or old-form seals (without a key identifier) are all judged untrusted. The sealing key is injected by the deployment through the environment variable `XW_AXIS_HMAC_KEY`—it is not in the repository, has no default, and placeholder example keys or weak keys (<16 bytes) are rejected; a key holder can reseal, and key custody belongs to the deployment. The seal carries a key identifier (generation number); key rotation/revocation/recovery is in “Five rings of the key lifecycle” below.
- **Event card (functional description)**: a six-field trace card recording “what happened” (`ts/time_source/source/status/content/sha`); time is atomically injected by the server, and caller-forged time is always rejected.

### Heart-network four-layer processing flow (core process, the selling point)

| Layer | What it does | Why it is worth having |
|---|---|---|
| **Meta layer** | Inspection and gatekeeping | Review before storage; garbage cannot enter |
| **Knowledge layer** | Knowledge variables and cards | Break knowledge into small cards that are searchable, rebindable, and reusable |
| **Capability layer** | Proven capability tracks | Record what was successfully run and how in a comparison ledger |
| **Event layer** | Only successfully run events enter the capability ledger | If it did not run successfully, it does not count; the ledger contains real capability |

### Metabolism mechanism (memory organization = settling + forgetting + archiving)

The active area behaves like a living thing: it grows when events arrive and shrinks after metabolism. **Settling**—temporary pieces are refined into card files, archived, and reduced; **forgetting**—only items matching garbage criteria are cleared, each with a trace, never blind deletion; **archiving**—completed events enter the archive and persist forever, never participating in forgetting. All of it runs automatically on the heartbeat.

### Epiphany mechanism

New connections emerge when cards collide: during retrieval, two unrelated cards can both hit because they share keywords, and the new connection appears on the spot; successfully run events automatically settle into the capability ledger.

## Quick start

```bash
python3 demo/run.py
```

One command runs the minimal example: **offline, zero configuration, zero API key**. It outputs five phenomena and labels each one “what you are seeing.” Data remains in `demo/data/` and is not deleted after the run; open the box and inspect it.

Install locally (no network; everything installed is bundled in the package):

```bash
./install.sh            # default install to ./installed
./install.sh /opt/myapp # or choose a directory
```

Run the heartbeat persistently (the key must be injected; startup is rejected without it):

```bash
XW_AXIS_HMAC_KEY=$(cat /etc/mzy-oss/hmac.key) MZY_OSS_DATA=./data/axis python3 live.py
# One-time key generation: python3 -c "import secrets;print(secrets.token_hex(32))" > hmac.key && chmod 600 hmac.key
# XW_AXIS_HMAC_KEY is injected only through the environment and is never stored in the repository; missing, placeholder, or weak keys are rejected
```

### Five rings of the key lifecycle (the life of the trust root, each ring answered)

| Ring | Question | Answer |
|---|---|---|
| Generate | Who generates it, and how strong? | The deployment generates it: `python3 -c "import secrets;print(secrets.token_hex(32))"` (at least 16 bytes enforced; weak keys are rejected); this repository has no generator and no default |
| Custody | Where is it kept and how is leakage prevented? | Inject through `XW_AXIS_HMAC_KEY` (`chmod 600` key file + `$(cat …)` read); never in the repository, logs, or receipts. Same-user processes, crash dumps, and container inspect can see the environment—this is an inherent limit of this method; use a system keyring/key-file injection for stronger custody (deployment decides) |
| Rotation | What happens to historical seals? | Put the new key in `XW_AXIS_HMAC_KEY` and move the old key to `XW_AXIS_HMAC_KEY_PREVIOUS` (comma-separated)—old-generation seals **still validate**; the seal carries a key identifier (generation number), so the sealing key can be identified |
| Revoke | How is a leaked key invalidated? | Remove the leaked key from `XW_AXIS_HMAC_KEY_PREVIOUS`—old-generation seals become untrusted; then hold the new key and `reseal`. The seal cannot distinguish “leaked key edited history and resealed” from “normal reseal”—the witness ledger records but cannot prevent forgery; revoke quickly |
| Recovery | What if a seal becomes invalid? | The only route is to hold the key and run `python3 m2_axis.py reseal --data …` (upgrading an old-form seal also goes here); every reseal is appended to `seal-log.jsonl`, a witness ledger (append-only, **not in the seal, unsigned**—the anti-tamper limit is honest: anyone who can write that directory can also modify it; stronger external witnessing needs a third-party anchor, outside this component's scope, and is not overstated) |

**Promise boundary (honest)**: a seal proves that “a key holder wrote these bytes” (integrity), not that “the event is true” (authenticity); a key holder can edit history and reseal. It prevents direct edits that bypass the program, but cannot prevent a key holder; key custody belongs to the deployment.

## Five-tool contract

| Tool | Parameters | Returns | Error semantics |
|---|---|---|---|
| `xw_search(query, top_k=5)` | `query` keywords (multiple words supported); `top_k` upper bound | Hit list `[{id, title, trigger, snippet}]` | No hits **explicitly return an empty list + “no card”**, never an empty-handed failure |
| `xw_card_get(id)` | `id` card number | Full card (15 fields) | A nonexistent card explicitly returns `{"error": "not_found", "id": ...}` |
| `xw_event_log(content, source, status, **extra)` | Event content / source / status / non-time extension fields | Event-card base six fields + extension fields returned unchanged | Caller time fields and their synonymous keys (including nested ones) are **always recursively rejected**, error semantics `time_field_rejected` |
| `xw_status()` | None | `{events, cards, integrity_ok, runtime_sec}` | Runtime-state errors are explicitly presented unchanged; this interface does not provide authoritative time |
| `xw_time()` | None | `{now_iso, now_human, time_source}`, with weekday on `now_iso`/`now_human` | Does not accept caller time parameters; time source is always `server` |

**Four time-contract rules** (iron rules; whoever breaks them carries the responsibility):

1. Caller-forged time fields are always rejected (recursive check, `time_field_rejected`);
2. Time is atomically injected by the server and written into the event card;
3. `xw_time()` is the only time-reading port;
4. The wall clock records calendar time and the monotonic clock records elapsed time—the two clocks are separated to prevent an NTP jump from biasing timeout decisions.

## Card schema

### Public knowledge-card version (15 fields)

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique card identifier, such as `card-math-trig` |
| `title` | string | Card title |
| `trigger` | string | Retrieval trigger words, separated by `\\|` |
| `keywords` | array\<string\> | Keyword list |
| `content` | string | Card body (plain Markdown text) |
| `category` | string | Subject category, such as `mathematics` |
| `source` | string | Relative source path, such as `notes/math-trig.md` |
| `confidence` | number | Confidence from 0 to 1 |
| `created_at` | string | Creation time (ISO 8601) |
| `updated_at` | string | Update time (ISO 8601) |
| `revision` | integer | Revision number |
| `parent_revision` | integer \\| null | Previous revision number; null for the first version |
| `change_type` | string | Change type, such as `created` / `updated` |
| `version` | integer | Version number |
| `content_sha256` | string | First 16 characters of the sha256 of `content` (computed, never invented) |

The three synthetic sample cards in `samples/` correspond to this schema: trigonometric formulas quick reference, English tense mnemonics, and HTTP status codes.

### Public event-card version (6 fields)

| Field | Type | Description |
|---|---|---|
| `ts` | string | Event time; table format includes the weekday; atomically injected by the server |
| `time_source` | string | Time source; always `server` |
| `source` | string | Event source identifier |
| `status` | string | Status: `in progress` / `completed` |
| `content` | string | Event content |
| `sha` | string | First 12 characters of the sha256 of `content` |

Optional extension fields are returned honestly: `event_id`, `tags`, `content_sha256`, and other non-time fields. Time synonymous keys such as `occurred_at` and `event_time` are not extension fields and are still explicitly rejected under the time contract.

## Security promises

Only three non-disclosure promises are retained; everything else that can be shown is shown:

- Keys and account passwords are not disclosed;
- Internal incident text is not disclosed;
- Personal identity real names are not disclosed.

Three additional hard promises:

1. **Zero external trace**: the external pipeline writes no disk and leaves no trace; the code is the promise (`external_pipe.py` does not even connect to the data directory; the live evidence is demo phenomenon 5);
2. **All data local**: all memory stays on your own disk—no upload, no synchronization, no network;
3. **Free open source under Apache-2.0**: the current release is provided under Apache-2.0, and all sample cards are synthetic and redacted; no real card is copied.

## Teaching scenarios

Teachers use it to organize teaching key points: one chapter, one stack of cards; at the end of the semester, call out numbers to retrieve a ready-made review outline. Students use it to build their own knowledge bases: notes from classes, practice, and certifications; anything that runs successfully enters the capability ledger. Textbook knowledge cards can be used freely—formulas, theorems, grammar mnemonics, status-code tables; the smaller and more fragmented, the easier they are to retrieve.

## Insurance declaration

- **Built-in protection by default**: metering, daily limits + circuit breaker, script inspection, and wall-hit circuit breaker; these mechanisms are installed by default and protect you.
- **Remove insurance yourself**: if you remove the protection and fully open the system, you bear the consequences.
- **Responsibility boundary**: responsibility covers the experience with protection installed, not bills after protection is removed.

## Lessons learned (warning lesson)

> Historical experience shows that an unprotected memory system can create unacceptable cost risk, so this component ships with protection by default.

Core principle: **A memory system must ship with protection by default and must not leave cost risk to users.**

## Open-source positioning

For everyone: people who value freedom can modify the skeleton; people who value safety have a backstop (default protection prevents burn-through). The floor is held by design, and the ceiling is left to users.

The tool is not magic and requires hands-on ability; it provides a verifiable, modifiable skeleton and does not imply that installation makes anyone a genius.

No flags are planted in the wording: the current release is provided under Apache-2.0, but it does not promise to be free forever or promise what installation will do.

## License

Apache License 2.0; see [LICENSE](LICENSE). The method reimplementation is based on the publicly available AstrBot CronJobManager, with thanks to its source.
