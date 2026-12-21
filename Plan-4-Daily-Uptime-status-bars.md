# Plan: Daily Uptime status bars over 90 London days

Ticket: [#4](https://github.com/szeyoong-low/project-99/issues/4). It's the riskiest unknown in Phase 1. #5, #6 and #7 build on its day grouping and series shape.

## Decisions

- **D1. London day start:** a recording rule of its own, `london:day_start_timestamp_seconds`, holding the UTC time at which the current London day began. That's 00:00 UTC on a GMT day, and 23:00 UTC the day before on a BST day.
  - It lives in its own file and group, `london-time.yml`, so the backfill can run it before the rules that read it (D6).
  - It encodes the UK rule (BST runs from 01:00 UTC on the last Sunday of March to 01:00 UTC on the last Sunday of October) once, in Prometheus's UTC calendar functions. It evaluates the rule at two moments, 00:00 UTC today and 00:00 UTC tomorrow:
    - from 23:00 UTC, if BST is in force at 00:00 UTC tomorrow, the London day began at 23:00 UTC today;
    - otherwise it began at 00:00 UTC today, or an hour earlier if BST was in force then.
    - This works because the clocks only change at 01:00 UTC, so the offset at 00:00 UTC holds until 01:00 UTC the next day.
  - It's a pure function of time, so it gives the same answer live, in a test and in a backfill.
  - A comment in the rule file says it encodes the UK rule, and that `zdump -v Europe/London` checks it.
  - The other rules work out what they need from it:
    - the London date is the UTC date of (day start + 1 hour), in both seasons;
    - the minutes of the London day so far are (now − day start) ÷ 60, which is right on 23-, 24- and 25-hour days.
  - **Why the day start, and not the date or the offset:**
    - The date doesn't say when the day began. The length of the day so far could then only come from counting minutes that have a stored date. But a rule stores nothing while the laptop is off, so the gaps would drop out of coverage's denominator, and coverage would read about 100% whatever happened.
    - The offset gives London's clock time, and on the clock-change days clock time isn't elapsed time. At 23:59 on 25 October the clock shows 1,439 minutes, but 1,499 have passed.
- **D2. Series shape:** a running "London day so far" value, evaluated every minute, with a `day` label holding the London date. Each London day is its own series. See ADR-0005.
  - Grafana reads one value per London day on its UTC-midnight `1d` steps. For each step it takes the last sample in the following 24 hours and 1 minute, keeping only the series whose `day` matches the step's date:

    ```promql
    sum by (service) (
      last_over_time(<rule>[1d1m] offset -1d1m)
      and on(day)
      count_values("day", year() * 10000 + month() * 100 + day_of_month())
    )
    ```

  - It works because UTC midnight on date X always falls inside London day X.
  - The extra minute is there because a day's last value is written in the first minute of the next London day, which on a GMT day is after the next UTC midnight.
  - Without `and on(day)`, the next day's first minute (in GMT) or first hour (in BST) is added in.
  - Today's bar fills in as the day goes on. A missed midnight loses nothing.
  - **No `@` modifier in a rule.** The backfill evaluates each rule as a range query: `promtool` calls `QueryRange` once per block, with the group's interval as the step ([cmd/promtool/rules.go](https://raw.githubusercontent.com/prometheus/prometheus/main/cmd/promtool/rules.go)). In a range query, `start()` and `end()` "resolve to the start and end of the range query respectively and remain the same for all steps" ([Querying basics: @ modifier](https://prometheus.io/docs/prometheus/latest/querying/basics/)).
    - So the spiked `@ end()` inside the subquery would take "today" from the end of each backfill block. A block that crosses London midnight would get the wrong day, silently.
    - Live evaluation and `promtool test rules` both run instant queries, where `end()` is the evaluation time, so the tests pass either way.
    - A backfill of GMT days passes too. Each block is 2 hours by default, aligned to even UTC hours (`importRule` in [cmd/promtool/rules.go](https://raw.githubusercontent.com/prometheus/prometheus/main/cmd/promtool/rules.go), `getCompatibleBlockDuration` in [cmd/promtool/backfill.go](https://raw.githubusercontent.com/prometheus/prometheus/main/cmd/promtool/backfill.go)). So a block crosses London midnight only at 23:00 UTC on a BST day, and only that hour goes wrong.
    - Raw data starts in December, so no test of real data can see this until summer. Instead, `scripts/check-config.sh` fails if a rule expression uses `@` (step 4).
    - Instead, each minute gets its day from its own stored day start, and "today" is the day of the latest whole minute:
      - the subquery splits time into minutes (m − 1, m], on whole minutes. Each minute takes a `day` label from the day start stored just before it ends: `* on() group_left(day) count_values("day", <London date from london:day_start_timestamp_seconds offset 1ms>)`;
      - sum per `service` and `day`;
      - keep only today's series with `and on(day) last_over_time(count_values("day", <the same>)[1m:1m])`. That subquery has one step: the latest whole minute.
    - So a Probe counts towards the London day it ran in, and one at exactly 00:00:00 counts towards the day that's ending. A day's last value is written in the first minute of the next day.
    - **Why not the latest stored day start:** live, each rule group runs at its own second within the minute (`london-time` at about :06, `london-day` at about :15), but subquery steps fall on whole minutes. At the step for London midnight, the latest stored day start is still the old day's, while at the top level it's already the new day's. So the day's last minute was never written. Reading just before each minute ends, and taking "today" from the latest whole minute, gives the same answer whatever the two groups' seconds, live and in `promtool`.
    - A minute inside a laptop gap has no stored day start, but it has no Probes either, so nothing is lost.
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
  - These four rules live in `london-day.yml`. They read `london:day_start_timestamp_seconds` (D1) but never each other, because during a backfill "Rules in the same group cannot see the results of previous rules" ([Storage](https://prometheus.io/docs/prometheus/latest/storage/)). So `mean` divides an inlined copy of `sum` by an inlined copy of `count`, and doesn't read either rule. That way each Probe weighs the same.
- **D4. Panel:** *Status history* ([docs](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/status-history/)): one row per Service, one box per London day, 90 days, `1d` step.
  - Thresholds: green ≥ 99%, amber 90–99%, red < 90%.
  - **No data:** a day with no Probes has no data point, and Status history draws even nulls as gaps. So the panel query fills each missing day with −1, and a value mapping turns −1 into grey "No data":

    ```promql
    <the D2 read query>
    or on(service)
    (group by (service) (present_over_time(probe_success[1d] offset -1d @ end())) * 0 - 1)
    ```

    - The right-hand side lists the Services, one series each, with the same labels as the left so the −1 lands in the same row. Its value and `day` label don't matter.
    - `@ end()` gives it the same answer at every step. Grafana rounds a range query's end down to a multiple of the step, so with a `1d` step, `end()` is the UTC midnight at or before the dashboard's end, not now.
    - So the window looks forward from that midnight, like the read query: it's today so far. Any Probe since 00:00 UTC is enough.
    - If nothing has been probed since 00:00 UTC, the fill is empty and No data days show as gaps until the first Probe.
  - ~~**Open risk:** coverage in the same tooltip as Uptime.~~ It can't be done: a field hidden from the boxes drops out of the tooltip too (see Deviations, step 6). Coverage moves to its own Stat panel, showing the lowest daily coverage, in [#11](https://github.com/szeyoong-low/project-99/issues/11). The Uptime panel's tooltip stays in "Single" mode.
- **D5. Coverage:** minutes of the London day so far with at least one Probe ÷ minutes of the London day so far.
  - A full day is 100% on 23-, 24- and 25-hour days, and today's bar isn't understated.
  - It stays within 0 to 100% despite scrape drift. On the WSL2 laptop, scrapes come every 56 to 59 s.
  - The denominator is (latest whole minute − day start) ÷ 60, read in the same `[1m:1m]` step as "today" (D2). These are exactly the minutes the numerator labels today. It's a function of time, not of stored samples, so time when the laptop was off counts against coverage.
  - ~~**Open risk:** the two counts must agree to the minute~~ Settled in step 4: they agree whatever seconds the two groups run at. `test/prometheus/london-day-phases.test.yml` checks this with the day start stored before and after `london-day` within the minute.
  - This deviates from the ticket's "/ 1,440", and the deviation is recorded on #4.
- **D6. History before the rules:** `scripts/backfill-rules.sh`, built on `promtool tsdb create-blocks-from rules` ([Storage: Backfilling for recording rules](https://prometheus.io/docs/prometheus/latest/storage/)).
  - It runs in two steps, because the `london-day` rules read D1's rule, and "rules that refer to other rules being backfilled is not supported":
    1. it backfills `london-time.yml`;
    2. it waits until Prometheus can query step 1's samples, then backfills `london-day.yml`.
  - A running Prometheus reloads blocks from its data directory every minute (`defaultBlockReloadInterval = time.Minute` in [tsdb/db.go](https://raw.githubusercontent.com/prometheus/prometheus/main/tsdb/db.go)), so the wait should be short. The script polls the API for step 1's earliest sample, with a timeout, and doesn't sleep for a fixed time. Step 7 confirms this.
  - Each file's rules are deployed together, so they share an earliest sample. Each step backfills from the first raw Probe to just before that sample, and skips a file whose rules already reach the first raw Probe. So it is safe to re-run.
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
2. ✅ ~~**The London day start, then `count`, green**~~ (D1, D2).
   - *Spike first*, in the scratchpad:
     - the day start, from the UK rule evaluated at two moments;
     - the `count` pattern without `@`, with the day start inlined. Run it on the live stack as a range query across a London midnight, and compare each step with an instant query at the same time.
   - Create `src/prometheus/rules/london-time.yml`: one group, `london-time`, with `interval: 1m` and the day-start rule. Include the comment about `zdump`. Tests in `test/prometheus/london-time.test.yml`, using `start_timestamp` on real 2026 dates:
     - a GMT day starts at 00:00 UTC, and a BST day starts at 23:00 UTC the day before;
     - all of 29 March reads 00:00 UTC on 29 March, and all of 25 October reads 23:00 UTC on 24 October, up to and including 23:59 London;
     - at exactly London midnight, it moves to the new day.
   - Write `count` in `london-day.yml`. It reads the day start and uses no `@` (D2). Its test file lists both rule files and sets `group_eval_order: [london-time, london-day]`. Tests:
     - a GMT day gives 1,440, and a BST day gives 1,440;
     - 29 March gives 1,380, and 25 October gives 1,500;
     - a Probe at exactly London midnight counts towards the new day;
     - at 12:00 GMT the count is 721, and at 13:00 BST it's 781 (a partial day).
   - Break the UK rule once (for example, the wrong Sunday) and watch both test files go red.
3. ✅ ~~**Tracer bullet: a bare Status history panel reading `count`**~~ (D2).
   - Build it in the UI with the D2 read query, a `1d` step and "Last 90 days".
   - For each day since 17 Dec, check each bar against a direct `/api/v1/query` count over that London day.
   - Export it with `scripts/export-dashboards.sh`. The round trip stays green.
4. ✅ ~~**The other three rules, one behaviour per red–green cycle**~~ (D3, D5). Each test group asserts all four rules at once, so every rule's use of the day start is checked at the boundaries.
   - First, guard against `@` (D2): `scripts/check-config.sh` fails if a rule file uses `@` outside a comment. The rule files' comments mention `@`, so comment lines are skipped. Watch it go red once with `@ end()` added to `count`.
   - `sum` and `mean`:
     - a day of passing Probes gives a `mean` of 1;
     - a mix of passes and failures gives the expected share;
     - a day that's partly No data counts only the Probes that ran;
     - a day with no Probes has no series (No data, not 0%).
   - `coverage_ratio`:
     - a full 29 March gives 1, and so does a full 25 October;
     - 29 March with one hour of No data gives 1,320 ÷ 1,380;
     - two samples in one minute count as one minute;
     - ~~a full day still gives 1 with `london-day` evaluated before `london-time` (`group_eval_order` reversed), as can happen live (D5's open risk).~~ Replaced by the phase tests (see Deviations).
   - Extend the clock-change test groups to cover all four rules.
5. ✅ ~~**Spike: coverage in the Uptime tooltip**~~ (D4's open risk).
   - ~~Try hiding the coverage series from the boxes but keeping it in the tooltip.~~
   - ~~If that can't be done, take the fallback: a thin coverage row under each Service.~~
   - **Result:** ~~coverage goes in the tooltip, on its own lines, in "All" mode.~~ Overturned in step 6: hidden fields never reach the tooltip. See Deviations.
     - Query B reads `coverage_ratio` with the D2 read query. The override "Fields returned by query B" → **Hide in area** (`custom.hideFrom.viz`) hides its rows. Don't use the query's eye icon (`"hidden": true`): it stops the query from running, so its data never reaches the tooltip.
     - In "Single" mode the tooltip shows only the hovered box's value.
     - In "All" mode it shows every field at the hovered day, including those hidden with Hide in area. With three Services, that's six lines.
6. ✅ ~~**Panel polish**~~ (D4).
   - Switch the panel to `mean`.
   - Thresholds give the ticket's colours.
   - The −1 fill plus a value mapping gives grey "No data". Check it on the overnight gaps since 17 Dec.
   - ~~Coverage goes in the tooltip, as settled in step 5.~~ Coverage moves to [#11](https://github.com/szeyoong-low/project-99/issues/11). The panel has only query A, and the tooltip stays in "Single" mode.
   - Try the dashboard's **Graph tooltip** set to *Shared tooltip*. Hovering a day here then shows that day in the other daily panels too: Downtime (#5) and Response time (#7).
   - The panel text says the colours aren't an SLO, and that figures are partial until monitoring runs 24/7.
   - Export it. The round trip stays green.
7. ✅ ~~**Backfill script**~~ (D6).
   - *Red:* `scripts/run-tests.sh` runs the script after the stack starts. Then Bats tests assert that:
     - each rule's earliest sample is no later than the first raw `probe_success` sample, plus five minutes. It compares the data with itself, so it needs no deployment time and holds on any machine. The slack is there because the `london-day` rules first write up to two minutes after the first Probe, and the earliest sample is read from a `[90d:1m]` subquery, accurate to a minute. A rule that wasn't backfilled is days out;
     - the first whole London day of raw data has a last `count` that matches a direct `/api/v1/query` count over that day. If there's no whole day yet, the test skips. This catches a rule that's wrong on GMT days, but not `@` in a rule, which the step 4 guard catches (D2).
     - **Limit:** both only test the backfill on the first run on a machine whose raw data predates the rules. On a fresh clone, the rules start with the raw data, so both pass with nothing backfilled. Once the blocks are written, both pass whether the script still works or not. A throwaway Prometheus seeded with older synthetic Probes would test it on every run, but isn't worth it unless the backfill proves fragile.
   - Write `scripts/backfill-rules.sh`. For `london-time.yml`, then `london-day.yml`, it:
     - reads the first raw `probe_success` sample and the earliest sample of the file's rules from the API;
     - skips the file if nothing is missing;
     - runs `promtool tsdb create-blocks-from rules` on that file in the Prometheus container, with `--start` and `--end` set from those two samples;
     - moves the blocks into the data directory;
     - after `london-time.yml`, polls the API until the backfilled samples can be queried, with a timeout.
   - Check that a second run writes no blocks.
   - Record how long the backfilled samples took to become queryable. The expectation is within a minute (D6).
     - Results: It ran within a minute, though I forgot to record down the output.
8. ✅ ~~**Docs.**~~
   - Write ADR-0005 on the series shape, names, `day` label, the day-start rule, no `@` in rules, the two-step backfill, and renaming plus backfill for changed rules (D1, D2, D3, D6).
   - Add a **Day** entry to the Glossary: a calendar day in London time, 23 to 25 hours long.
   - `CONTRIBUTING.md`: where rules and rule tests live, and when to run the backfill script.
   - Comment on #4 about the D5 deviation, and that its "coverage in each tooltip" criterion moves to #11.
9. ✅ ~~**Review, then close out.**~~
   - Run the full suite and the code review.
   - Bump the wiki submodule pointer.
   - Record any deviations here.
   - Results (21 Dec 2026):
     - The full suite passed before the review. After the review's fixes, `test/test-backfill.bats` and the backfill script were re-run on the live stack, and both pass.
     - The code review found four issues. Three are fixed (see Deviations). **Open:** the dashboard is saved with "Last 6 hours", and the Uptime panel has no relative time of its own, so on load it shows one box per Service, not 90. D4 needs 90 days. Fix it in the UI (the panel's *Query options → Relative time* `90d`, or the dashboard range), then export.

## Deviations

- **20 Dec 2026, during step 2: the London day start becomes a rule of its own** (D1, D2, D3, D5, D6, steps 2, 4, 7 and 8).
  - Copying the UK rule into all four rules, and into more rules in #5–#7, was too much repetition. So D1 is now one rule, and the backfill runs in two steps.
  - The rule stores the day start. Storing the date would let laptop gaps drop out of coverage's denominator, and storing the offset gives clock time, which isn't elapsed time on clock-change days.
  - Found along the way: the spiked `@ end()` inside the subquery would give wrong data in any backfill, with one step or two, because the backfill runs range queries. D2 now rules out `@` in rules.
- **20 Dec 2026, step 2: the day start reads the UK rule at today's and tomorrow's 00:00 UTC** (D1).
  - The plan read it at the evaluation time and again at the London date's midnight. That nests the UK rule inside itself, and PromQL has no `let`, so the expression would grow many times over. The two midnights give the same answer, because the clocks only change at 01:00 UTC.
  - The spike checked an inlined copy against Python's `zoneinfo` on the live stack: every hour of 2025 to 2031, and every minute of each clock-change weekend. It found no differences.
  - The `count` spike agreed with an instant query and a direct count of raw samples at every step of range queries across London midnight on 19/20 Dec, with steps on and off the minute.
- **20 Dec 2026, step 2: the clock-change `count` tests start their Probes an hour before the day.**
  - Breaking the UK rule with the wrong Sunday (a week early) turned only `london-time` red. That mutant gives the right day starts on the real change days, and the `count` tests had no Probes from before the day, so nothing checked that they're left out.
  - With the earlier Probes, the mutant used was "the clocks change at 00:00, not 01:00", and it turned both test files red.
- **20 Dec 2026, reviewing step 2: a guard against `@` in rules** (D2, steps 4 and 7).
  - The backfill's range queries are 2 hours long, aligned to even UTC hours, so `end()` is the end of each 2-hour block. On GMT days no block crosses London midnight, so an `@ end()` rule would backfill correctly. It would only go wrong from 23:00 to 23:59 London time on BST days.
  - Step 7's check against a direct count only sees the GMT days since 17 Dec, so it can't catch this. A check in `scripts/check-config.sh` can, whatever the season.
- **20 Dec 2026, step 4: each London day lost its last minute live** (D2, D5, step 4; step 3's panel).
  - Before writing the coverage tests, the existing `count` was run in `promtool` with every Probe and evaluation at :30 past the minute, as live. Each day's last value was 1,439 of 1,440: the day's last minute was never written (D2 has why).
  - The planned test, `group_eval_order` reversed, can't show this. `promtool` evaluates every group at the same second, so the stored day starts all fall on whole minutes.
  - The fix, chosen over storing the day start of the next whole minute in `london-time`: each minute takes the day start stored just before it ends (`offset 1ms`), and "today" is the day of the latest whole minute (`[1m:1m]`). `london-time` is unchanged.
  - Consequences:
    - a Probe at exactly 00:00:00 counts towards the day that's ending. Live Probes never land on the second;
    - a day's last value is written just after London midnight, so the panel's read query widens to `[1d1m] offset -1d1m`;
    - the `london-day` tests now put Probes at :30, plus one on-the-minute test for midnight itself. Partial days read 720 at 12:00:30 GMT and 780 at 13:00:30 BST;
    - `test/prometheus/london-day-phases.test.yml` loads only `london-day.yml`, and supplies the day start as an input every 15 s. One group stores it before `london-day` runs within the minute, and one after. Dropping `offset 1ms` turns `london-day.test.yml` red. Reading "today" from the latest stored day start, not the latest whole minute, turns only the phase tests red.
  - No rename or backfill: the rules were deployed at 12:23 UTC on 20 Dec, with no London midnight since. Their values only differ in the minute after midnight.
- **20 Dec 2026, step 4: `mean` is `sum` ÷ `count`, inlined** (D3).
  - `avg_over_time` would weight each minute equally, not each Probe, and average the series' averages when a Service has more than one series.
- **20 Dec 2026, step 4: the rule tests are slow.** `london-day.test.yml` takes about 3 minutes (190 s), because each test group evaluates all four rules at every minute of a day or more, each with a 25-hour subquery. It runs in `scripts/check-config.sh`, and so in the pre-push hook. If that's too slow, the test files could run in parallel containers.
- **20 Dec 2026, step 5: coverage gets its own tooltip lines, and the fallback was never possible** (D4, step 6).
  - In "Single" mode, a Status history tooltip can't show anything but the hovered box's own value. Its tooltip, [`StateTimelineTooltip.tsx`](https://raw.githubusercontent.com/grafana/grafana/v13.3.3/public/app/plugins/panel/state-timeline/StateTimelineTooltip.tsx), builds its lines with `getFieldDisplayItems` ([`VizTooltip/utils.ts`](https://raw.githubusercontent.com/grafana/grafana/v13.3.3/packages/grafana-ui/src/components/VizTooltip/utils.ts)). In Single mode that skips every field but the hovered one. It can add extra fields, but Status history passes none.
  - In "All" mode it shows every field at the hovered time. It skips fields marked `hideFrom.tooltip`, but not those marked only `hideFrom.viz`. So coverage can be hidden from the boxes and still appear in the tooltip.
  - "Tooltip from field", which renders another field in a cell's tooltip, exists only in the Table panel ([`table/module.tsx`](https://raw.githubusercontent.com/grafana/grafana/v13.3.3/public/app/plugins/panel/table/module.tsx)). A Table with a column per day would need an override per day column, and the column names change daily. So it can't be kept as code.
  - The planned fallback, a thin coverage row under each Service, can't be built: row height is the panel option `rowHeight`, not a per-field setting.
  - The tooltip findings come from Grafana 13.3.3's source. The spike only saw Single mode in the UI, with query B turned off, so step 6 confirms All mode in the UI.
- **20 Dec 2026, step 6: hidden coverage never reaches the tooltip, so it moves to its own ticket** (D4, steps 5, 6 and 8).
  - In the UI, "All" mode showed no coverage lines. Step 5 read only the tooltip's filter, which lets `hideFrom.viz` fields through. It missed where each line's hovered value comes from (Grafana 13.3.3):
    - Hide in area sets `show: false` on the series ([`TimelineChart/utils.ts`](https://raw.githubusercontent.com/grafana/grafana/v13.3.3/public/app/core/components/TimelineChart/utils.ts)), so uPlot never draws it.
    - The timeline records a hover rectangle only for boxes it draws, and takes each row's hovered value from those rectangles: the cursor's `dataIdx` hook in [`timeline.ts`](https://raw.githubusercontent.com/grafana/grafana/v13.3.3/public/app/core/components/TimelineChart/timeline.ts). A hidden row's hovered value is `null`.
    - `getFieldDisplayItems` leaves out any field whose hovered value is `null` (`// omit non-hovered` in [`VizTooltip/utils.ts`](https://raw.githubusercontent.com/grafana/grafana/v13.3.3/packages/grafana-ui/src/components/VizTooltip/utils.ts)).
  - Also found: the tooltip's sort order sorts by value. "None" keeps the order the fields arrive in.
  - Coverage becomes a Stat panel showing the lowest daily coverage across all Services and days, in [#11](https://github.com/szeyoong-low/project-99/issues/11). This panel drops query B and its override, and its tooltip goes back to "Single" mode.
- **20 Dec 2026, step 6: the No data fill read the hour before the last UTC midnight** (D4).
  - With "Last 90 days" no grey boxes showed, but with "Previous week" they did.
  - Grafana rounds a range query's end down to a multiple of the step. Through Grafana's API, the last step of "Last 90 days" was 00:00 UTC on 20 Dec, not now. So `[1h] @ end()` read 23:00 to 00:00 UTC on 19 Dec, when the laptop was off. "Previous week" ends on 19 Dec, so its `end()` was 00:00 UTC on 19 Dec, and the hour before that had Probes.
  - The fill now reads forward from `end()`, like the read query: `present_over_time(probe_success[1d] offset -1d @ end())`, which is today so far. Through Grafana's API, it gives all three Services at all 91 steps of "Last 90 days".
- **20 Dec 2026, before step 7: the backfill tests compare rule data with raw data** (step 7).
  - "A sample from before the rules were deployed" only worked because of this laptop's history: the rules were first loaded at 12:23 UTC on 20 Dec, and raw data goes back to 17 Dec. On a fresh clone there's no such sample.
  - The tests now compare each rule's earliest sample with the first raw Probe, and check the first whole London day of raw data. They hold on any machine, but only test the backfill on its first run where raw data predates the rules (step 7 has the limit).
- **21 Dec 2026, step 9: the backfill skips the head block, and backfills a whole file up to its latest rule** (D6, step 7).
  - Prometheus's storage docs warn that "it is not safe to backfill data from the last 3 hours (the current head block)". When Prometheus opens its database, `db.reload` truncates the head to the newest in-order block's end ([tsdb/db.go](https://raw.githubusercontent.com/prometheus/prometheus/main/tsdb/db.go)), so a block ending minutes ago would drop the raw Probes not yet compacted. `scripts/run-tests.sh` restarts Prometheus every run. The script now backfills nothing, and says when to re-run, until a file's rules are 3 hours old.
    - The raw data shows no loss so far. 20 Dec has a gap from 12:59 to 13:31 UTC, but it's after the 12:23 deployment, and truncation only drops data before a block's end.
  - D6 assumed each file's rules are deployed together. A rule added to a file whose other rules have history was silently skipped, because the skip check used the earliest rule. It had already happened: `sum`, `mean` and `coverage_ratio` went live after `count`, so they had no samples from 12:24 to 16:59 UTC on 20 Dec. The panel was unaffected, as each day's last value is computed from raw data.
  - The script now backfills the whole file up to the first sample of the rule that starts latest, so the other rules are written again over that range. Tested on a throwaway Prometheus 3.17.0 with a copy of the live data, by backfilling `london-day.yml` over 18 Dec (already backfilled) and 20 Dec (recorded live). Prometheus merged the overlapping blocks within a minute:
    - 18 Dec was unchanged: same timestamps and values, no duplicates;
    - 20 Dec kept its timestamps, and the backfilled values replaced the live ones. Live `count` was wrong there (247 at 16:59 UTC against 429 raw Probes), because the rules went live before the day starts were backfilled. The backfill gave 428.
    - The timestamps match only if `promtool` reads the rule file from the same path as Prometheus, `/etc/prometheus/rules/`, because each group's second within the minute comes from a hash of its name and file path.
  - Rejected along the way: cutting single rules out of a file to backfill them alone, and a convention of one rule file per deployment. Both were more than the problem needs once duplicates proved harmless.
  - The 20 Dec hole was filled on the live stack with the script's `promtool` command over 12:00 to 17:00 UTC. Every rule now has a sample a minute, apart from the laptop gap from 12:59 to 13:31.
  - The script checks only where each rule's samples begin, so a backfill that dies partway can leave a hole that a re-run skips. Its header says how to fill one by hand, the way the 20 Dec hole was filled.
  - The script now backfills `london-time.yml`, then every other rule file, so new rule files in #5 to #7 need no change to it.
  - The first-whole-day Bats test took the day after (first Probe + 30 hours), not the day after the first Probe's day. When the first Probe came after 18:00, it skipped a day. It now starts from the first Probe's day start.
