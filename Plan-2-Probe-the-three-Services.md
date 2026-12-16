# Plan: Probe the three Services and store the results in Prometheus

Ticket: [#2](https://github.com/szeyoong-low/project-99/issues/2). It is the tracer bullet for Phase 1 and blocks #3 to #7.

## Decisions

- **D1. Service label:** `service` ∈ {`gitlab`, `labts`, `scientia`}, from per-target `labels:`. It names the domain concept rather than the URL, and adding labels later is additive. See [ADR-0002](ADR-0002-Service-label).
- **D2. Modules:** one Blackbox module per Service. The shared settings are written out explicitly (`follow_redirects: false` defaults to true otherwise) and shared with a YAML anchor on the first module, because Blackbox rejects unknown top-level keys.
- **D3. Expected text:** the full `<title>` tag for each Service (`<title>Sign in · GitLab</title>`, `<title>LabTS</title>`, `<title>Scientia</title>`). It is stable across deploys and less likely to appear on an error page, and when it does break, it breaks loudly.
- **D4. Timeouts:** module `timeout: 10s`, `scrape_timeout: 15s`. Blackbox times out first, so a slow Probe is stored as Downtime (`probe_success 0`) rather than as a missing sample (No data).
- **D5. Storage:** a named volume `prometheus-data`, Compose `name: project-99`, `--storage.tsdb.retention.time=90d`. See [ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume).
- **D6. Tests:** Bats, installed on the host. The failure tests use Prometheus's own `/` (302) and `/-/healthy` (200, wrong text) as fixtures, and assert the cause as well as `probe_success 0`. The integration test asserts that each series exists, not that it equals 1.
- **D7. Images:** Docker Hardened Images, pinned by tag and index digest: `dhi.io/prometheus:3.17.0@sha256:187fe25def08739cb51d06fe48de208d757d2d70f8b12a49abe72be2a1a05e38` and `dhi.io/blackbox-exporter:0.30.0@sha256:de9c85456deb9eacbad258e61e20d7b40cdb60fdb889d8784cf91bc94b5fec3a`. The config checks run from the same images. Known cost: `docker login dhi.io` is a prerequisite.

## Steps

1. A config-check script (`promtool check config` and `blackbox_exporter --config.check`, run with `docker run` from the pinned images), with the Blackbox modules and a minimal Prometheus config.
2. A Compose stack probing GitLab only, end to end (the tracer bullet).
3. A Bats integration test, written red, turned green by adding LabTS and Scientia.
4. Failure semantics: a redirect and a missing text both fail, for the right reason.
5. Retention (90 days) and persistence across a restart.
6. README: prerequisites, the one start command, and the `down -v` warning.

## Deviations

None yet.
