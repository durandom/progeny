# progeny as orchestrator — design

Status: **design only, not implemented.** Scope: **ganymede only** (progeny-ak1.2).
Decision behind it: Slayer decision janitor-3tf.4 — alert handling lives in progeny
and nowhere else. Epic: progeny-3we.

Facts below are marked by source. Anything not verifiable from this repo or from
janitor's `docs/contract.md` is in [Open questions](#open-questions), not guessed.

## 1. What this adds

progenyd already samples the host every 15 s, evaluates `*.alert.json` rules
locally (SQLite over an in-memory mirror of `progeny_process_raw`), appends
firings to `alerts.ndjson`, and `progeny-alert-notify` (user LaunchAgent) turns a
firing into a report + notification (README "Alerting").

The orchestrator adds **sensors that progeny polls**, so the same rule engine can
watch things that are not processes:

```
 janitor --json ...  ─┐                      ┌─ alerts.ndjson ─▶ progeny-alert-notify ─┬─▶ PagerDuty
 ikmm ... --json     ─┴▶ sensor poller ─▶ rows ─▶ evaluator (existing) ─┘                  └─▶ agent run
      (pull, slow)        (new)         (new stream)   (unchanged)
```

Nothing pushes into progeny. janitor never pushes (contract); ikmm only answers
while its app runs. So progeny pulls, on its own schedule, and treats "no answer"
as data, not as an error.

## 2. Design rules

1. **Reuse the alert path.** Rules stay OpenObserve-shaped `*.alert.json`; the
   evaluator, `AlertRule.validate()`, the firing log and the notifier are reused.
   No second rule language, no second delivery path.
2. **One new stream, narrow shape.** Sensors write rows to a stream
   `progeny_sensor` (below). A rule is plain aggregate SQL over it, exactly the
   subset `AlertRule.validate()` already enforces (`CAST … AS BIGINT`, no
   `SELECT *`, no DataFusion-only functions).
3. **Sensors are untrusted and slow.** Every call has a timeout; a failure is a
   row (`poll_ok=0`), never a crash or a blocked tick.
4. **Absence is explicit.** A sensor that did not answer is distinguishable from a
   sensor that answered "all fine". ikmm being off is normal; janitor being
   silent for hours is not.
5. **Agents act on firings, not on raw sensor output.** The rule decides *that*
   something is wrong; the agent decides *what to look at*.

## 3. Sensor poller

### 3.1 Where it runs (decision needed — see OQ1)

janitor keeps its state under `$XDG_STATE_HOME/vega/janitor/` of the **user**
(contract: "State paths"), and `inventory scan|update` runs the walker through
`JANITOR_WALK_CMD` (e.g. `sudo -n …`). progenyd is a **root LaunchDaemon**. If the
daemon ran `janitor` itself it would read *root's* empty state dir.

Recommended: a small **user LaunchAgent** (same pattern as
`local.progeny-alert.plist`), `tools/progeny-sensor-poll`, that runs the sensor
commands as the user, and appends one NDJSON line per metric to a handover file
`sensors.ndjson` (user-owned, 0644, same cursor/inode technique as
`progeny-alert-notify`). progenyd tails that file each tick and inserts the rows
into the evaluator's table. Cost: one more file; gain: no privilege games and the
daemon never spawns subprocesses in its sampling loop.

Rejected: daemon spawns `janitor` with `XDG_STATE_HOME` forced to the user's dir
(root reading/writing user-owned DBs — janitor's read commands write the SQLite
cache, contract "Not read-only against the store").

### 3.2 Cadence

`inventory update` is kept current by janitor's own timer (`install-timer`,
default every 15 m). Polling faster than that only re-reads the same data. Poll
**every 15 min**, offset a few minutes after the timer; configurable
`PROGENY_SENSOR_INTERVAL_SEC` (default 900). The poller must **not** run
`inventory scan|update` — that is janitor's timer's job (and exit 75 means the
lock is held).

### 3.3 Stream `progeny_sensor` (narrow / long form)

One row per metric per poll, all columns TEXT except `_timestamp` (microseconds,
INTEGER) — the same convention as `progeny_process_raw` so one SQL string means
the same thing on SQLite and on OpenObserve.

| column | meaning |
| --- | --- |
| `_timestamp` | poll time, µs |
| `host_name` | `ganymede` |
| `sensor` | `janitor` \| `ikmm` |
| `metric` | dotted name, e.g. `weather.junk.reclaimable` |
| `key` | row identity inside the metric (a path, a kind), else `''` |
| `value` | number as text (`CAST(value AS DOUBLE)` in rules) |
| `detail` | short human string (command to run, reason) — not for filtering |

Long form means a new metric never needs a schema change on either engine.

## 4. janitor sensor

Contract: `~/src/durandom/janitor/docs/contract.md`, **schema 1**. Rules:
readers ignore unknown fields; the poller must check `schema == 1` and treat
other values as `poll_ok=0, detail="schema N"`. All times are Unix seconds. A
failure is `{"schema":1,"error":{"code","message","hint"}}` on **stdout** (exit
1; 2 usage; 75 inventory lock held).

### 4.1 Commands polled

| # | command | why |
| --- | --- | --- |
| a | `janitor --json inventory weather --since 7d` | one document: disk size, growth, junk, dead worktrees, autostart (cheapest) |
| b | `janitor --json report --limit 0` | worktree/clone hygiene totals |
| c | `janitor --json inventory growth --since 1d --limit 10` | per-directory growth over a short window (rates) |
| d | `janitor --json version` | schema check + heartbeat |

(`--limit 0` on `report` only needs `totals`; use `--limit 1` if the lists are
not wanted — they are not used by rules.)

### 4.2 Exact fields the rules read

Paths are JSON paths into the document.

**a. `inventory weather`**

| JSON path | type | used by | note |
| --- | --- | --- | --- |
| `schema` | int | all | must be 1 |
| `since`, `since_asked`, `clamped` | int, int, bool | growth | window actually used; `clamped` = history is younger than asked |
| `alloc_now` | int bytes | growth, disk | roots' rolled-up allocation now |
| `alloc_then` | int bytes \| `null` | growth | `null` ⇒ no history ⇒ growth rules must skip, not fire |
| `history` | object \| `null` | freshness | `null` ⇒ no `inventory-history.db`; else `{change_sets, first, last}` — **`history.last`** is the last update time (staleness) |
| `grew.total`, `grew.collapsed` | int | context | |
| `grew.rows[].path` | str | growth | |
| `grew.rows[].alloc_delta` | int bytes | **growth** | growth numbers (top 5, collapsed view) |
| `grew.rows[].alloc_then`, `.alloc_now` | int | growth | |
| `grew.rows[].files_then`, `.files_now` | int | file-count explosion | |
| `busiest.rows[].path`, `.events`, `.bytes_added`, `.bytes_removed`, `.files_created` | | churn (optional) | `busiest` is `null` without history |
| `junk.reclaimable` | int bytes | junk | total regenerable bytes ≥100M candidates |
| `junk.count` | int | junk | |
| `junk.older_30d.reclaimable`, `.count` | int | junk | the actionable part |
| `junk.kinds[].kind`, `.alloc`, `.count` | | detail | top 3 |
| `dead_worktrees` | object \| `null` | worktrees | `null` ⇒ no cached git index; skip |
| `dead_worktrees.count`, `.alloc` | int, int\|null | **worktrees** | merged worktrees; `alloc` null if inventory has no size |
| `autostart.total`, `.created`, `.edited` | int | **autostart** | new/edited LaunchAgents/Daemons/cron since window |
| `autostart.rows[].path`, `.kind`, `.changed`, `.created`, `.uid`, `.new` | | autostart | `new`: `created`\|`edited` |

`weather` carries no scan timestamp. Staleness of the inventory itself is read
from `history.last` (above); if `history` is `null`, staleness is unknown (OQ4).

**b. `report`** (`totals` only)

`totals.prunable_worktrees`, `totals.merged_worktrees`,
`totals.merged_worktrees_alloc` (int\|null), `totals.merged_branches`,
`totals.duplicate_clones`, `totals.stale_clones`, `totals.slow_status`.
`slow_status` > 0 means `git status` timed out in some checkout (also
`dirty: null` in rows).

**c. `inventory growth`**

`schema`, `since`, `rows[].path`, `rows[].alloc_delta`, `rows[].alloc_then`,
`rows[].alloc_now`, `rows[].files_then`, `rows[].files_now`, `total`,
`collapsed`, `history.last`. Error `no_history` ⇒ `poll_ok=0`
(janitor not set up), not a firing.

**d. `version`**: `schema`, `version`. Exit 0 + `schema==1` = heartbeat.

**Not used:** `list`/`find`/`describe`/`history` (human/agent lookups, not
monitoring), `inventory top-*`, `by-ext`, `junk` rows (the agent reads those
after a firing — §6), anything under `scan` (never re-run by the poller).

### 4.3 Mapping to `progeny_sensor` rows

| metric | key | value |
| --- | --- | --- |
| `poll_ok` | `janitor` | `1`/`0` (`detail`: error code or `schema N`) |
| `weather.alloc_now` | `''` | bytes |
| `weather.alloc_then` | `''` | bytes (row omitted when `null`) |
| `weather.grew` | path | `alloc_delta` |
| `weather.junk.reclaimable` | `''` | bytes |
| `weather.junk.older_30d.reclaimable` | `''` | bytes |
| `weather.dead_worktrees.count` | `''` | n (omitted when `null`) |
| `weather.dead_worktrees.alloc` | `''` | bytes (omitted when `null`) |
| `weather.autostart.new` | path | `1`; `detail` = `kind/new` |
| `weather.history.last` | `''` | Unix s |
| `report.<totals field>` | `''` | n |
| `growth.1d` | path | `alloc_delta` |

Omit, never zero-fill, a `null`: "unknown" must not look like "zero".

### 4.4 Candidate rules (janitor)

Thresholds are **placeholders to calibrate** on ganymede data (the existing rule
was calibrated on 7 days of real data; do the same — no number below is measured).
Each is one `*.alert.json`, `stream_name: progeny_sensor`.

| rule | fires when | key fields |
| --- | --- | --- |
| `janitor_fast_growth` | any `growth.1d` key with `alloc_delta` ≥ **X GiB** in the period | `growth.1d` |
| `janitor_disk_growth_total` | `max(weather.alloc_now) - min(weather.alloc_now)` over 24 h ≥ **X GiB** | `weather.alloc_now` |
| `janitor_junk_pileup` | latest `weather.junk.older_30d.reclaimable` ≥ **X GiB** (low severity, long silence) | junk |
| `janitor_dead_worktrees` | latest `weather.dead_worktrees.alloc` ≥ **X GiB** or count ≥ **N** | worktrees |
| `janitor_new_autostart` | any `weather.autostart.new` row with `new=created` in period | autostart (security-relevant, high severity) |
| `janitor_slow_status` | `report.slow_status` ≥ 1 over 3 consecutive polls | hygiene |
| `janitor_sensor_silent` | **no** `poll_ok=1` janitor row in the last **2 h** (dead-man) | heartbeat |
| `janitor_inventory_stale` | `now - weather.history.last` > **2 h** | freshness |

Engine caveats to verify before writing the JSON (not tested here — this host has
neither SQLite-in-progenyd nor OpenObserve):

- "Latest value" needs a portable form (`max(_timestamp)` join or a
  `GROUP BY … HAVING` on `max`); check it evaluates identically on both engines.
- The dead-man rules need a query that returns a row when **count is zero**
  (`SELECT … HAVING count(*) < 1` without `GROUP BY`). Verify on DataFusion;
  fall back to evaluating it in the poller if not portable.
- `autostart.new` rows repeat every poll while the file stays inside `--since`
  7 d; the rule's `silence` and a dedup key on the path (§5) must absorb that.

## 5. Delivery: PagerDuty

Local path (existing): evaluator → `alerts.ndjson` → `progeny-alert-notify`.
Server path (existing design): rule file is also installable in OpenObserve via
the rule's `destinations`. `progeny_sensor` is not shipped to OpenObserve today,
so for sensor rules **the local path is the source of truth**.

**Proposal:** extend `progeny-alert-notify` with a PagerDuty step, after the
facts-only report exists (so an alert is never lost to a delivery failure — keep
that invariant):

- Call PagerDuty Events API v2 (`POST https://events.pagerduty.com/v2/enqueue`,
  `event_action: trigger`).
- `dedup_key` = `<rule name>:<host>:<first result key>` so a path that keeps
  growing is one incident, not one per poll.
- `payload.summary` = rule description + top row; `source` = `ganymede`;
  `severity` from a new optional field in the rule file (see OQ6).
- The routing key is a **secret**: read from a file outside the repo
  (`PROGENY_PD_ROUTING_KEY_FILE`, mode 0600), never committed, never in the plist.
- Delivery order: report → notification → PagerDuty → agent hand-off; each step's
  failure is logged and does not skip the next.

How orrery does this today was **not verifiable from this host** (OQ2). The aim is
the same destination and the same payload conventions; align once orrery's is
readable.

## 6. Agent handling

PagerDuty is the page; the **agent** is who looks. Alert handling lives only in
progeny (janitor-3tf.4), so the runbook lives here:

- Per rule, `deploy/alerts/<rule>.runbook.md`: what the rule means, which janitor
  commands to run for detail, what is safe to do.
- `progeny-alert-notify` already runs `claude -p` with the `progeny-analyze`
  skill; it additionally passes the runbook for the firing rule. For janitor rules
  the agent's lookups are the **detail commands**: `inventory junk`, `inventory
  top-dirs`, `inventory history PATH`, `inventory churn`, `report`, `describe PATH`.
- **Default is read-only.** janitor deletes nothing and never runs the `cmd` it
  prints (contract); the agent reports `cmd` lines for a human. Any destructive
  action (removing a worktree, clearing a junk dir) needs a human, per the
  estate's rule that destructive/out-of-scope actions are asked first.
- The agent's output is the report file (existing `reports/`), and on resolve
  ideally an annotation on the PagerDuty incident (OQ6).

How a PagerDuty page reaches *an agent session elsewhere* (vs. the local
`claude -p`) is open (OQ3).

## 7. ikmm sensor

Closed source and not runnable here: **its JSON schema is unknown to this doc.**
Known only from the task brief: commands `ikmm status|top|ports|agents|events
--json`; optional; answers only while its app runs. So this doc fixes the
*adapter behaviour* and leaves the fields open.

- Poll `ikmm status --json` first, short timeout (e.g. 5 s). Any failure
  (not installed, app off, timeout, bad JSON) → one row
  `sensor=ikmm, metric=poll_ok, value=0, detail=<reason>`. **No alert on that
  alone** — app off is normal. Only further `ikmm` commands when `status` answered.
- Poller stores `ikmm` payloads it cannot interpret **raw** for the agent
  (`detail` / a side file), so an agent can read what rules could not.
- Rules over ikmm fields are **blocked** until the schema is known (OQ5). The one
  safe rule today: `ikmm_up_but_unhealthy`, once `status` defines "unhealthy".
- Everything the poller learns about ikmm output should be written back here
  (field list, like §4.2) when someone with the app runs it.

## 8. Rollout (ganymede only)

1. Land the poller + `sensors.ndjson` tail + stream (Swift; separate bead — this
   branch is design only).
2. Ship **only** `janitor_sensor_silent` + `janitor_inventory_stale` first (they
   need no thresholds), watch a week of `progeny_sensor` data.
3. Calibrate thresholds on that data; ship the rest.
4. PagerDuty step behind `PROGENY_PD_ENABLED=0` default; test with
   `progeny-alert-notify --last`-style replay and a PagerDuty test service.
5. ikmm adapter after OQ5.
6. Other hosts: out of scope (progeny-ak1.2).

## Open questions

- **OQ1 — Where does the poller run?** §3.1 recommends a user LaunchAgent +
  `sensors.ndjson`. Confirm, or choose daemon-spawn.
- **OQ2 — How does orrery page PagerDuty?** (Events API vs OpenObserve
  destination, routing-key location, severity/dedup conventions.) Orrery is not
  present on this host; nothing here asserts how it works.
- **OQ3 — How does a page reach an agent?** Local `claude -p` in the notifier
  (exists), or a PagerDuty→webhook→UAC/vega mail path? Who owns it?
- **OQ4 — Inventory freshness field.** `weather` has no `scan.finished`; the doc
  uses `history.last`, which is `null` without history. Is there / should janitor
  expose a scan timestamp in `weather`? (Otherwise a `top-dirs --limit 1` call
  adds `scan.finished`.)
- **OQ5 — ikmm schema.** Field names/types of `status/top/ports/agents/events`
  `--json`, and a stable meaning of "healthy". Needs someone who can run it.
- **OQ6 — Severity, resolve and incident annotation.** Rule format has no
  severity; add an optional extension field? Do firings ever `resolve`? (The
  evaluator only emits firings; there is no "cleared" event today.)
- **OQ7 — `--since` granularity.** Contract lists `7d/2w/3m` for `inventory
  growth|churn` and `6h` for `autostart`; is an hour unit accepted for `growth`?
  §4.1 uses `1d` to stay inside what is documented.
- **OQ8 — janitor-yt9.6 not read.** The bead was not readable from this checkout
  (`group_database_missing` when run from janitor's repo). The field list in §4.2
  comes from `docs/contract.md` only; if yt9.6 defines specific growth numbers
  beyond `inventory growth` / `weather.grew`, reconcile.
- **OQ9 — Thresholds.** Every `X` in §4.4 is uncalibrated.
- **OQ10 — Portable SQL forms** for "latest value" and "zero rows" rules (§4.4).
- **OQ11 — Walker privilege.** `inventory update` may need
  `JANITOR_WALK_CMD='sudo -n …'`; assumed set up by janitor's own timer on
  ganymede, not by progeny.
