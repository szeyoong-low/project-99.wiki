# Plan: Probe the three Services and store the results in Prometheus

Ticket: [#2](https://github.com/szeyoong-low/project-99/issues/2). It is the tracer bullet for Phase 1 and blocks #3 to #7.

## Decisions

- **D1. Service label:** `service` ∈ {`gitlab`, `labts`, `scientia`}, from per-target `labels:`. It names the domain concept rather than the URL, and adding labels later is additive. See [ADR-0002](ADR-0002-Service-label).
- **D2. Modules:** one Blackbox module per Service. The shared settings are written out explicitly (`follow_redirects: false` defaults to true otherwise) and shared with a YAML anchor on the first module, because Blackbox rejects unknown top-level keys.
- **D3. Expected text:** the full `<title>` tag for each Service (`<title>Sign in · GitLab</title>`, `<title>LabTS</title>`, `<title>Scientia</title>`). It is stable across deploys and less likely to appear on an error page, and when it does break, it breaks loudly.
- **D4. Timeouts:** module `timeout: 10s`, `scrape_timeout: 15s`. Blackbox times out first, so a slow Probe is stored as Downtime (`probe_success 0`) rather than as a missing sample (No data).
- **D5. Storage:** a named volume `prometheus-data`, Compose `name: project-99`, `--storage.tsdb.retention.time=90d`. See [ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume).
- **D6. Tests:** Bats, run from the pinned `bats/bats` image as a Compose service in the `test` profile, so it needs nothing on the host and runs on a standard GitHub Actions runner. It joins the Compose network and reaches the stack by service name. `scripts/run-tests.sh` recreates the stack, then runs it. The failure tests use Prometheus's own `/` (302) and `/-/healthy` (200, wrong text) as fixtures, and assert the cause as well as `probe_success 0`. The integration test asserts that each series exists, not that it equals 1.
- **D7. Images:** Docker Hardened Images, pinned by tag and index digest: `dhi.io/prometheus:3.17.0@sha256:187fe25def08739cb51d06fe48de208d757d2d70f8b12a49abe72be2a1a05e38` and `dhi.io/blackbox-exporter:0.30.0@sha256:de9c85456deb9eacbad258e61e20d7b40cdb60fdb889d8784cf91bc94b5fec3a`. The config checks run from the same images. From step 2 on, `compose.yaml` is the only place the pins are written, and the checks run through `docker compose run`, which also tests the mounts as Compose wires them. No `.env` holds the pins, so `.env` stays free for uncommitted settings later. Known cost: `docker login dhi.io` is a prerequisite.

## Steps

Code lives under `src/`, laid out as the steps describe.

0. ✅ ~~**Spike the hardened images.**~~ `promtool` ships in `dhi.io/prometheus`. The pins are those in D7. The images store data in `/var/prometheus`, read the Blackbox config from `/etc/blackbox_exporter/config.yml` and run as user `65532`. They have no shell.
1. ✅ ~~**Config check.**~~ Write `scripts/check-config.sh`. It runs `promtool check config` and `blackbox_exporter --config.check` with `docker run`, from the pinned images. Add `blackbox/config.yml`, holding the three per-Service modules (sharing an anchor on the first module), and a minimal `prometheus/prometheus.yml`. The checks must pass.
2. ✅ ~~**Tracer bullet: GitLab only.**~~ Write `compose.yaml` (at the project root) with `name: project-99`, both services, ports bound to `127.0.0.1` only, a scrape job with `scrape_interval: 1m` and `scrape_timeout: 15s`, the multi-target relabeling, and `labels: {service: gitlab}`. Query `probe_success{service="gitlab"}` by hand. Switch `scripts/check-config.sh` from `docker run` to `docker compose run --rm --no-deps` (with `--entrypoint promtool` for Prometheus), so that the pins live only in `compose.yaml`. The checks must still pass, and still fail on a broken config.
3. ✅ ~~**Integration test, red then green.**~~ Write `test/test-probes.bats`. It runs `docker compose up -d`, then polls `GET /api/v1/series` until each of `gitlab`, `labts` and `scientia` has a `probe_success` series, or a deadline passes. It checks that the series *exists*, not that it equals 1. Watch it fail on `labts`/`scientia`, then add those two targets.
4. ✅ ~~**Failure semantics.**~~ In the same Bats file, call Blackbox's `/probe` with the real `http_gitlab` module against `http://prometheus:9090/` (a 302) and `http://prometheus:9090/-/healthy` (a 200 with the wrong text). Assert `probe_success 0` *and* the cause: `probe_http_status_code 302`, and `probe_failed_due_to_regex 1`.
5. ✅ ~~**Retention and persistence.**~~ Add a named volume `prometheus-data` at `/var/prometheus`, and set `command:` to the config path, the storage path and `--storage.tsdb.retention.time=90d`. Overriding `command:` replaces all the image's default arguments, so all three must be listed. The test asserts the flag via `GET /api/v1/status/flags`. Check by hand once that a series survives `docker compose down && docker compose up -d`.
6. ✅ ~~**README.**~~ List the prerequisites (Docker, `docker login dhi.io`), give the one command `docker compose up -d`, warn about `down -v`, and say how to run the checks and the tests.
7. ✅ ~~**Review, then close out.**~~ Run the full suite, run the code review, bump the wiki submodule pointer, and record any deviations here.

## Deviations

- **Step 3:** Bats runs in a container (`bats/bats:1.14.0`, pinned in `compose.yaml`) rather than on the host, so that CI needs no install. The image has no Docker CLI and no `curl`, so the host script starts the stack, and the tests query it with BusyBox `wget`. The test file is `test/test-probes.bats`.
- **Steps 2 and 6:** the bind address and ports come from an uncommitted `.env`, copied by hand from `.env.development`, and `compose.yaml` uses `${VAR:?}` so `docker compose up -d` fails fast without it. So a fresh clone takes a copy step before the one command. This is an accepted exception to the issue's "one documented command" criterion: the values are host-specific and should be chosen on purpose. The setup steps are in `CONTRIBUTING.md`, not the README.
