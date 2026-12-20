# Plan: Daily Uptime status bars over 90 London days

Ticket: [#4](https://github.com/szeyoong-low/project-99/issues/4). It's the riskiest unknown in Phase 1. #5, #6 and #7 build on its day grouping and series shape.

## Decisions

- **D1. London offset:** a PromQL expression that encodes the UK rule (BST runs from 01:00 UTC on the last Sunday of March to 01:00 UTC on the last Sunday of October), built from Prometheus's UTC calendar functions.
  - It's a pure function of time, so it gives the same answer live, in a test and in a backfill.
  - A comment in the rule file says it encodes the UK rule, and that `zdump -v Europe/London` checks it.
  - Per D6, the expression is copied into each rule, not stored as a rule of its own.
- **D2. Series shape:** a running "London day so far" value, evaluated every minute, with a `day` label holding the London date. Each London day is its own series. See ADR-0005.
  - Grafana reads one value per London day on its UTC-midnight `1d` steps. For each step it takes the last sample in the following 24 hours, keeping only the series whose `day` matches the step's date:

    ```promql
    sum by (service) (
      last_over_time(<rule>[1d] offset -1d)
      and on(day)
      count_values("day", year(vector(time())) * 10000 + month(vector(time())) * 100 + day_of_month(vector(time())))
    )
    ```

  - It works because UTC midnight on date X always falls inside London day X.
  - Without `and on(day)`, the next day's first minute (in GMT) or first hour (in BST) is added in.
  - Today's bar fills in as the day goes on. A missed midnight loses nothing.
- **D3. What's stored, and the names:** counts and Uptime, each its own rule, following `level:metric:operations` ([Recording rules best practices](https://prometheus.io/docs/practices/rules/)). See ADR-0005.

  | Rule | Meaning |
  |---|---|
  | `service_day:probe_success:count` | Probes that ran, London day so far |
  | `service_day:probe_success:sum` | Probes that passed |
  | `service_day:probe_success:mean` | Uptime, 0 to 1 |
  | `service_day:probe_success:coverage_ratio` | Coverage, 0 to 1 (D5) |

  - Labels: `service`, and `day="YYYYMMDD"`, the London date as `count_values` produces it.
  - The counts are kept for weekly and 90-day Uptime ("aggregate up the numerator and denominator separately and then divide"), and for #5 (failed = ran − passed).
  - A day with no Probes has no series at all, so it's No data, not 0%.
- **D4. Panel:** *Status history* ([docs](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/status-history/)): one row per Service, one box per London day, 90 days, `1d` step.
  - Thresholds: green ≥ 99%, amber 90–99%, red < 90%.
  - **No data:** a day with no Probes has no data point, and Status history draws even nulls as gaps. So the panel query fills each missing day with −1, and a value mapping turns −1 into grey "No data":

    ```promql
    <the D2 read query>
    or on(service)
    (group by (service) (last_over_time(probe_success[1h] @ end())) * 0 - 1)
    ```

    `@ end()` pins the right-hand side to the end of the dashboard's range, so it gives one series per Service at every step, for one hour's worth of samples.
  - **Open risk:** coverage in the same tooltip as Uptime. Status history draws each series as its own row, so step 5 spikes it. Fallback: a thin coverage row under each Service.
- **D5. Coverage:** minutes of the London day so far with at least one Probe ÷ minutes of the London day so far.
  - A full day is 100% on 23-, 24- and 25-hour days, and today's bar isn't understated.
  - It stays within 0 to 100% despite scrape drift. On the WSL2 laptop, scrapes come every 56 to 59 s.
  - This deviates from the ticket's "/ 1,440", and the deviation is recorded on #4.
- **D6. History before the rules:** `scripts/backfill-rules.sh`, built on `promtool tsdb create-blocks-from rules` ([Storage: Backfilling for recording rules](https://prometheus.io/docs/prometheus/latest/storage/)).
  - Every rule is self-contained, because "rules that refer to other rules being backfilled is not supported".
  - It backfills from the first raw Probe to just before each rule's earliest sample, and skips a rule that already reaches the first raw Probe. So it is safe to re-run.
  - It moves the blocks into the volume from inside the container.
  - A changed rule gets a new name and is backfilled from raw data.
  - Raw data starts on 17 Dec 2026, so the first demo shows about four days of bars.

## Steps

Rules live in `src/prometheus/rules/`, which is mounted at `/etc/prometheus/rules/`. Their tests live in `test/prometheus/`.

0. ✅ ~~**Spike the PromQL.**~~ The facts are in D1 and D2: the offset at both 2026 clock changes, the "day so far" count, `count_values` turning a value into a label, `@` with no feature flag, and the read query on both seasons and clock-change days.
1. ✅ ~~**Rule harness, red.**~~
   - Add `rule_files: [rules/*.yml]` to `src/prometheus/prometheus.yml`.
   - Create `src/prometheus/rules/london-day.yml` with one empty group, `london-day`, with `interval: 1m`.
   - Extend `scripts/check-config.sh`:
     - `promtool check rules` on the rule files;
     - `promtool test rules` on `test/prometheus/*.test.yml`, with `./test/prometheus` mounted into the one-off container.
   - Write one test: a full GMT day of passing Probes gives `service_day:probe_success:count{day="20260114"}` = 1,440 at 23:59 London.
   - Watch it fail, because there's no rule yet.
2. **`count` with London day boundaries, green** (D1, D2).
   - Write the rule: the UK offset expression, the London date, the "day so far" subquery and the `day` label. Include the comment about `zdump`.
   - Tests, using `start_timestamp` on real 2026 dates:
     - a GMT day gives 1,440, and a BST day gives 1,440;
     - 29 March gives 1,380, and 25 October gives 1,500;
     - a Probe at exactly London midnight counts towards the new day;
     - at 12:00 GMT the count is 721, and at 13:00 BST it's 781 (a partial day).
   - Break the offset once (for example, the wrong Sunday) and watch the tests go red.
3. **Tracer bullet: a bare Status history panel reading `count`** (D2).
   - Build it in the UI with the D2 read query, a `1d` step and "Last 90 days".
   - For each day since 17 Dec, check each bar against a direct `/api/v1/query` count over that London day.
   - Export it with `scripts/export-dashboards.sh`. The round trip stays green.
4. **The other three rules, one behaviour per red–green cycle** (D3, D5). Each test group asserts all four rules at once, so every copy of the London expression is checked at the boundaries.
   - `sum` and `mean`:
     - a day of passing Probes gives a `mean` of 1;
     - a mix of passes and failures gives the expected share;
     - a day that's partly No data counts only the Probes that ran;
     - a day with no Probes has no series (No data, not 0%).
   - `coverage_ratio`:
     - a full 29 March gives 1, and so does a full 25 October;
     - 29 March with one hour of No data gives 1,320 ÷ 1,380;
     - two samples in one minute count as one minute.
   - Extend the clock-change test groups to cover all four rules.
5. **Spike: coverage in the Uptime tooltip** (D4's open risk).
   - Try hiding the coverage series from the boxes but keeping it in the tooltip.
   - If that can't be done, take the fallback: a thin coverage row under each Service.
   - Record the result here.
6. **Panel polish** (D4).
   - Switch the panel to `mean`.
   - Thresholds give the ticket's colours.
   - The −1 fill plus a value mapping gives grey "No data". Check it on the overnight gaps since 17 Dec.
   - Coverage goes in the tooltip, as settled in step 5.
   - The panel text says the colours aren't an SLO, that figures are partial until monitoring runs 24/7, and what coverage means.
   - Export it. The round trip stays green.
7. **Backfill script** (D6).
   - *Red:* `scripts/run-tests.sh` runs the script after the stack starts, then a Bats test asserts that each rule has a sample from before the rules were deployed.
   - Write `scripts/backfill-rules.sh`. For each rule it:
     - reads the first raw `probe_success` sample and the rule's earliest sample from the API;
     - skips the rule if nothing is missing;
     - runs `promtool tsdb create-blocks-from rules` in the Prometheus container, with `--start` and `--end` set from those two samples;
     - moves the blocks into the data directory.
   - Check that a second run writes no blocks.
   - Check whether the samples can be queried before the next compaction. The docs don't say, so record what happens.
8. **Docs.**
   - Write ADR-0005 on the series shape, names, `day` label, self-contained rules, and renaming plus backfill for changed rules (D2, D3, D6).
   - Add a **Day** entry to the Glossary: a calendar day in London time, 23 to 25 hours long.
   - `CONTRIBUTING.md`: where rules and rule tests live, and when to run the backfill script.
   - Comment on #4 about the D5 deviation.
9. **Review, then close out.**
   - Run the full suite and the code review.
   - Bump the wiki submodule pointer.
   - Record any deviations here.

## Deviations
