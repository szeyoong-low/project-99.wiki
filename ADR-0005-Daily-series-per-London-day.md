---
status: accepted
---

# Daily figures are recorded as one series per London day, from a stored day start

Prometheus has no time zones, and both rule evaluation and range-query steps line up with UTC. Project 99's days run from midnight to midnight in London (see **Day** in the [Glossary](Glossary)). This ADR fixes how per-Day figures are stored, so that [#5](https://github.com/szeyoong-low/project-99/issues/5) to [#7](https://github.com/szeyoong-low/project-99/issues/7) can reuse the same Day grouping.

- **The Day start is a rule of its own.** `london:day_start_timestamp_seconds`, in `src/prometheus/rules/london-time.yml`, holds the UTC time at which the current Day began: 00:00 UTC on a GMT day, and 23:00 UTC the day before on a BST day. It encodes the UK rule once (BST runs from 01:00 UTC on the last Sunday of March to 01:00 UTC on the last Sunday of October), using Prometheus's UTC calendar functions. It is a pure function of time, so it gives the same answer live, in a test and in a backfill. Other rules work out what they need from it:
  - the London date is the UTC date of (Day start + 1 hour), in both seasons;
  - the minutes of the Day so far are (now − Day start) ÷ 60, which is right on 23-, 24- and 25-hour days.
- **Series shape.** Each per-Day rule is a running "Day so far" value, evaluated every minute, with a `day` label holding the London date as `YYYYMMDD` (the form `count_values` produces). Each Day is its own series. A Day with no Probes has no series at all, so it reads as No data, not 0%.
- **Names** follow `level:metric:operations` ([Recording rules](https://prometheus.io/docs/practices/rules/)), with `service_day` as the level. The counts are stored alongside the ratios, so that longer periods can "aggregate up the numerator and denominator separately and then divide":

  | Rule | Meaning |
  |---|---|
  | `service_day:probe_success:count` | Probes that ran, Day so far |
  | `service_day:probe_success:sum` | Probes that passed |
  | `service_day:probe_success:mean` | Uptime, 0 to 1 |
  | `service_day:probe_success:coverage_ratio` | Minutes with at least one Probe ÷ minutes of the Day so far |

- **No `@` modifier in a rule.** Each minute takes its `day` from the Day start stored just before that minute ends, and "today" is the `day` of the latest whole minute. `scripts/check-config.sh` fails if a rule uses `@`.
- **Two-step backfill.** `scripts/backfill-rules.sh` backfills `london-time.yml` first, waits until Prometheus can query it, and then backfills `london-day.yml`.
- **A changed rule gets a new name**, and is backfilled from raw data under that name.

Every dashboard panel from [#4](https://github.com/szeyoong-low/project-99/issues/4) to [#7](https://github.com/szeyoong-low/project-99/issues/7) reads these series, and stored history can't be reshaped after the fact, so this decision is recorded.

## Considered options

### What the London rule stores

- **The London date.** Rejected: a date doesn't say when the Day began. The length of the Day so far could then only come from counting minutes that have a stored date, and a rule stores nothing while the probing machine is off. Those gaps would drop out of coverage's denominator, and coverage would read about 100% whatever happened.
- **The UTC offset.** Rejected: the offset gives London's clock time, and on clock-change days clock time isn't elapsed time. At 23:59 on 25 October the clock shows 1,439 minutes, but 1,499 have passed.
- **The UK rule copied into each per-Day rule.** Rejected: it repeats a long expression in every rule here and in [#5](https://github.com/szeyoong-low/project-99/issues/5) to [#7](https://github.com/szeyoong-low/project-99/issues/7). It was the first plan, and was dropped during the build.
- **The Day start.** Chosen, for the reasons above.

### Series shape

- **One series per Service, reset at London midnight.** Rejected: Grafana reads a value per UTC-midnight step, so it would need to know when each London day ended to pick its last value. With a `day` label, the read query keeps only the series whose `day` matches the step's date, because UTC midnight on date X always falls inside London day X.
- **Compute the Day in Grafana at query time.** Rejected: [#4](https://github.com/szeyoong-low/project-99/issues/4) asks for Uptime to be a recording rule, "so its definition lives in one place that can be tested".
- **One series per Day, with a `day` label.** Chosen. Today's bar fills in as the Day goes on, and a missed midnight loses nothing, because the Day's last value stays in its own series.

### `@` in rules

- **`@ end()` to read "today".** Rejected: the backfill evaluates each rule as a range query, `promtool` calling `QueryRange` once per block ([cmd/promtool/rules.go](https://raw.githubusercontent.com/prometheus/prometheus/main/cmd/promtool/rules.go)), and in a range query `start()` and `end()` "resolve to the start and end of the range query respectively and remain the same for all steps" ([Querying basics: @ modifier](https://prometheus.io/docs/prometheus/latest/querying/basics/)). A backfill block that crosses London midnight would then get the wrong Day, silently. Blocks are 2 hours long and aligned to even UTC hours, so that only happens from 23:00 UTC on BST days. Live evaluation and `promtool test rules` run instant queries, so tests pass either way.
- **"Today" from the latest stored Day start.** Rejected: live, each rule group runs at its own second within the minute, but subquery steps fall on whole minutes. At the step for London midnight, the latest stored Day start was still the old Day's, so each Day lost its last minute.
- **The Day start stored just before each minute ends (`offset 1ms`), and "today" from the latest whole minute (`[1m:1m]`).** Chosen: it gives the same answer whatever second each group runs at, live and in `promtool`.

### Backfill

- **One step over both files.** Not possible: when backfilling, "rules that refer to other rules being backfilled is not supported" ([Storage: Backfilling for recording rules](https://prometheus.io/docs/prometheus/latest/storage/)).
- **Two steps, polling between them.** Chosen. A running Prometheus reloads blocks from its data directory every minute (`defaultBlockReloadInterval` in [tsdb/db.go](https://raw.githubusercontent.com/prometheus/prometheus/main/tsdb/db.go)), so the script polls the API for the first step's samples, with a timeout.

### A changed rule

- **Keep the name.** Rejected: the old and new definitions' samples would mix in one series. The backfill only adds samples, and the script skips any file whose rules already reach the first raw Probe, so the old samples would stay.
- **A new name, backfilled from raw data.** Chosen. Raw data is kept for 90 days ([ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume)), the same span the dashboard shows, so a renamed rule can be rebuilt in full. Older samples under the old name age out.

## Consequences

- Day boundaries come from a hand-written copy of the UK rule. A comment in `london-time.yml` says it is checked against `zdump -v Europe/London`. If the UK changes its clock rule, this rule changes, under a new name.
- Panels read a Day with the read query below. The extra minute is there because a Day's last value is written in the first minute of the next Day. `and on(day)` stops the next Day's first minute (GMT) or hour (BST) from being added in.

  ```promql
  sum by (service) (
    last_over_time(<rule>[1d1m] offset -1d1m)
    and on(day)
    count_values("day", year() * 10000 + month() * 100 + day_of_month())
  )
  ```

- Rules in one group can't read each other during a backfill ([Storage](https://prometheus.io/docs/prometheus/latest/storage/)), so each `london-day` rule works from `probe_success` alone. `mean` divides an inlined copy of `sum` by an inlined copy of `count`, so each Probe weighs the same. The rule file repeats itself.
- A Probe at exactly 00:00:00 counts towards the Day that's ending. Live Probes never land on the second.
- Coverage's denominator is a function of time, not of stored samples, so time when the probing machine was off counts against it. This replaces [#4](https://github.com/szeyoong-low/project-99/issues/4)'s "÷ 1,440", which is wrong on 23- and 25-hour days.
- The rule tests are slow: each test group evaluates a 25-hour subquery at every minute of a Day or more. `test/prometheus/london-day.test.yml` takes about 3 minutes.
- Raw data predating the rules needs `scripts/backfill-rules.sh`. `scripts/run-tests.sh` runs it after the stack starts.
- The backfill works a whole rule file at a time, up to the first sample of the rule that starts latest. A new or renamed rule in an existing file is filled in, and the file's other rules are written again over that range. Prometheus merges the overlapping blocks: tested on 3.17.0, rewritten samples kept their timestamps, gained no duplicates, and where a live value differed, the backfilled one replaced it. The rewritten samples have the same timestamps only if `promtool` reads the rule file from the same path as Prometheus, because each group's second within the minute comes from a hash of its name and file path.
- Backfilling the last 3 hours isn't safe: on its next start, Prometheus drops head samples older than the newest block's end (`db.reload` in [tsdb/db.go](https://raw.githubusercontent.com/prometheus/prometheus/main/tsdb/db.go)), raw Probes included. The script backfills nothing until the rules are 3 hours old.
