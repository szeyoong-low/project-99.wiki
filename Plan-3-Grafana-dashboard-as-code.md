# Plan: Show Probe results in a Grafana dashboard defined as code

Ticket: [#3](https://github.com/szeyoong-low/project-99/issues/3). It completes the Phase 1 tracer bullet (probe → store → see) and blocks #4 to #7.

## Decisions

- **D1. Format:** each dashboard is a `dashboard.grafana.app/v2` resource in a `.json` file under `src/grafana/dashboards/`. It is loaded by classic file provisioning (a `type: file` provider) from a read-only bind mount. A `.yaml` dashboard is silently ignored, so files must be `.json`. See [ADR-0004](ADR-0004-Dashboards-as-v2-resource-JSON).
- **D2. UI edits back to the repo:**
  - The dashboard provider sets `allowUiUpdates: true`. Grafana's database is only a scratch buffer, and the routine is *save → export → commit*.
  - The export is `scripts/export-dashboards.sh`, which wraps [gcx](https://grafana.com/docs/grafana/latest/ai-tools/grafana-cli/gcx/) run from its official image, pinned by digest.
  - Spec defaults that Grafana adds are committed once. Server-managed metadata (`resourceVersion`, `generation`, `creationTimestamp`, the `grafana.app/*` annotations, and so on) is stripped.
  - An export that writes nothing fails.
- **D3. Data source reference:** provisioned with `uid: prometheus` and `url: http://prometheus:9090`. Panels refer to it by that uid, with no data source variable, which keeps a future public dashboard possible.
- **D4. Grafana state:** no volume. Every recreate starts from the files alone. Unexported UI saves are lost on any recreate: `scripts/run-tests.sh`, `docker compose down`, or `up` after a config change. Credentials come from config, never from tokens created in the UI. A fresh start takes about 11 s, so the tests poll for readiness.
- **D5. Access:** anonymous `Editor` on `HOST_IP` (`127.0.0.1`), with no login. Anyone who can reach the port can edit, which is accepted and documented. The export needs no credentials: gcx reads dashboards through anonymous access (confirmed in step 4). `GRAFANA_SERVER` and `GRAFANA_ORG_ID` are fixed in `compose.yaml`, not in `.env`, because the service name and the org don't vary by host.
- **D6. Panels:**
  - *Latest Probe result:* a Stat panel on an **Instant** `probe_success` query, keyed on `service`. Calculation **Last**. Mappings: 1 → Up (green), 0 → Down (red), Null → No data (grey). **No value** is set to "No data".
  - *History:* a State timeline with "Connect null values" off and the same mappings.
  - The No data grey is shared with #4.
  - Known blind spot: when no staleness marker is written (Prometheus frozen or restarted), the last value carries forward for up to 5 minutes.
- **D7. Image:** `dhi.io/grafana:13.3@sha256:3cad220a6f4cf6fc7be25f47a48f4d13ef2acb46bb24a4394e9358e77458a209` (Grafana 13.3.3), pinned in `compose.yaml` only. It runs as user `65532`, has no shell and declares no `VOLUME`.
- **D8. Tests:**
  - A Bats test polls `GET /api/datasources/uid/prometheus/health` until it returns `OK`, or a deadline passes.
  - `scripts/run-tests.sh` runs a byte-for-byte round trip: export the freshly provisioned dashboards to a temporary folder, then `diff -r` against `src/grafana/dashboards/`. That proves the dashboard is provisioned with its uid and Europe/London time zone.
  - `scripts/check-config.sh` gets no new check.
  - **A broken dashboard file fails silently in the UI.** This was observed on Grafana 13.3.3 in step 3.
    - The provider rescans every `updateIntervalSeconds` (10 s). If a file won't parse (bad JSON) or doesn't match the v2 schema (for example a wrong field type), Grafana logs `level=error` under `logger=provisioning.dashboard`, with `failed to load dashboard from` or `failed to save dashboard`.
    - It keeps serving the last version that loaded. A new file that never loaded is simply missing.
    - To watch for errors: `docker compose logs -f grafana | grep provisioning.dashboard`.
    - Grafana stores the MD5 of the file it last loaded in the `grafana.app/sourceChecksum` annotation, and that equals `md5sum` of the file. A mismatch means the file on disk was rejected.
    - The round trip above also catches it: the export returns the old version, so `diff -r` fails.

## Steps

Grafana's files live under `src/grafana/`: `provisioning/` (data sources and the dashboard provider) and `dashboards/`.

0. ✅ ~~**Spike the image and the API.**~~ The facts are in D1 and D7, and in ADR-0004.
1. ✅ ~~**Integration test, red.**~~
   - Add `GRAFANA_URL=http://grafana:3000` to `test/test_helper.bash`.
   - Write `test/test-grafana.bats`. It polls the data source health check (D8) with BusyBox `wget` until it reports `OK`, or a deadline passes.
   - Watch it fail: there's no Grafana yet.
2. ✅ ~~**Tracer bullet: Grafana with the provisioned data source.**~~
   - Add a `grafana` service to `compose.yaml`:
     - the pinned image (D7)
     - the port `${HOST_IP:?}:${GRAFANA_PORT:?}:3000`
     - anonymous Editor, set with `GF_AUTH_ANONYMOUS_ENABLED` and `GF_AUTH_ANONYMOUS_ORG_ROLE` (D5)
     - `./src/grafana/provisioning` mounted read-only at `/etc/grafana/provisioning`
     - no volume, with a comment saying why (D4)
   - Add `GRAFANA_PORT` to `.env.development`.
   - Write `src/grafana/provisioning/datasources/prometheus-datasource.yml` with `uid: prometheus` (D3).
   - The test goes green. Point the URL at a wrong host once, to see it go red.
3. ✅ ~~**An empty dashboard, provisioned from a file.**~~
   - Write `src/grafana/provisioning/dashboards/dashboard.yml`: a `type: file` provider, `allowUiUpdates: true`, reading `/etc/grafana/dashboards`.
   - Mount `./src/grafana/dashboards` read-only at that path.
   - Add `src/grafana/dashboards/probes.json`: a v2 resource with `metadata.name: probes`, a title, `timeSettings.timezone: Europe/London`, and an empty layout.
   - Check it by hand through `/apis/dashboard.grafana.app/v2/namespaces/default/dashboards/probes`.
   - Break the JSON once and record what Grafana does (D8).
4. ✅ ~~**The export script, round-tripping the empty dashboard.**~~ This is the riskiest step.
   - *Red:* make `scripts/run-tests.sh` export into a temporary folder and `diff -r` it against `src/grafana/dashboards/`. It fails, because there's no script yet.
   - Add a `gcx` service to `compose.yaml` under a profile, pinned by digest like `bats`, with `GRAFANA_SERVER=http://grafana:3000`, `GRAFANA_ORG_ID=1`, `HOME=/tmp` and `working_dir: /tmp`.
   - Write `scripts/export-dashboards.sh [out-dir]`, defaulting to `src/grafana/dashboards/`. It runs `docker compose run --rm` on that service with the output folder mounted, and as the host user, so the files aren't owned by the image's user.
   - Findings, from gcx 1.12.0 against Grafana 13.3.3:
     - **Working directory and `HOME`:** run as the host user, gcx needs both changed, so the service sets `working_dir: /tmp` and `HOME=/tmp`.
       - gcx looks for `./.gcx.yaml` in its working directory. The image's `WorkingDir` is `/home/nonroot`, which only user `65532` can open, so it fails with `lstat /home/nonroot/.gcx.yaml: permission denied`.
       - The host UID has no entry in the image's `/etc/passwd`, so Docker sets `HOME=/`. gcx then fails with `mkdir /.config: permission denied` when it creates its config folder.
     - **Org ID:** for on-prem Grafana, gcx needs `GRAFANA_ORG_ID=1`, or it fails with `missing stacks.default.grafana.org-id`.
     - **Credentials (D5):** none needed. With `GRAFANA_USER` and `GRAFANA_PASSWORD` empty, it still pulls the dashboard through anonymous access.
     - **`--include-managed`:** needed. Without it, gcx skips the file-provisioned dashboard and still exits 0 with `0 resources pulled`.
     - **Fields it keeps:** gcx strips nothing useful. The export keeps `metadata.annotations` (six `grafana.app/*` keys, and `sourceChecksum` and `sourceTimestamp` change whenever the file does), `metadata.labels: {}` and `metadata.namespace: "default"`. So a `jq` post-filter is needed: `del(.metadata.annotations, .metadata.labels, .metadata.namespace)`. Run `jq` from a pinned image (`ghcr.io/jqlang/jq`, as a `jq` service under the same profile) rather than relying on the host.
     - **Spec defaults it adds:** under `timeSettings`, `autoRefresh: ""`, `autoRefreshIntervals: null`, `fiscalYearStartMonth: 0` and `hideTimepicker: false`.
     - **Key order:** keys are sorted alphabetically (`title` comes after `timeSettings`), so the committed file must be too.
     - **Layout:** gcx writes to `<out>/dashboards.v2.dashboard.grafana.app/probes.json`, not `<out>/probes.json`. So the script pulls into a scratch folder, then runs each file through `jq` into the output folder. That keeps the layout flat for `diff -r`, and a failed export leaves the output folder untouched.
   - Make an export that writes nothing fail. gcx itself exits 0 when it pulls nothing, so the script checks that at least one file was written.
   - *Green:* commit Grafana's spec defaults into `probes.json` once, so the round trip comes back byte for byte.
   - Then save a UI edit, export it, and check that the diff shows only that edit. Done through the API instead (a `PUT` of the v2 resource with a new title); the diff showed only the title.
5. ✅ ~~**The two panels, built in the UI and exported with the script**~~ (D6).
   - Build the Stat panel and the State timeline in the UI.
   - Stop Blackbox for 2 minutes: both panels show grey No data, not red and not a stale green.
   - Commit the export. The round trip stays green.
6. ✅ ~~**Docs and CI.**~~
   - `.env.development`: a comment next to `HOST_IP` saying Grafana is open to anyone who can reach the port.
   - `CONTRIBUTING.md`: the dashboard URL; the *save → export → commit* routine; what wipes unexported saves; and that dashboard files are always the script's output and never hand-formatted.
   - The README's prerequisites and commands.
   - Check that CI runs unchanged. The gcx image comes from Docker Hub, so it needs no new login.
7. ✅ ~~**Review, then close out.**~~
   - Run the full suite and the code review.
   - Bump the wiki submodule pointer.
   - Record any deviations here.

## Deviations

- **D7 image:** pinned to `13.3` (Grafana 13.3.3), not the `13.4.0` used in the spike and in ADR-0004. The 13.3 image also runs as `65532`, has no shell and declares no `VOLUME`.
- **Provisioning file names:** `prometheus-datasource.yml` and `dashboard.yml`, not `prometheus-datasource.yaml` and `dashboards.yaml`.
- **Step 4, `gcx` service:** it also sets `GCX_TELEMETRY=disabled`, which silences the notice gcx prints about telemetry collection on every run.
- **Step 4, spec defaults:** the step 4 export had `autoRefreshIntervals: null`. The UI save in step 5 replaced it with Grafana's full list (`5s` to `1d`), and the committed file keeps that list. The round trip is unaffected.
- **Step 6, README:** the prerequisites, commands and dashboard URL are in `CONTRIBUTING.md`, not the README, which is where Plan 2 put the setup steps.
- **Step 7, script name:** renamed `export-dashboard.sh` to `export-dashboards.sh` after the review, because it exports every dashboard. D2 and step 4 use the new name.
