Welcome to the project-99 wiki!

## Phase 1

### Tech stack

| Function | Tool |
|---|---|
| Metric scraping, storage, querying | Prometheus |
| Service probing | Blackbox exporter |
| Visualisation | Grafana |
| Containerisation | Docker and Docker Compose |
| Scripting | Bash, jq |
| CI | GitHub Actions |
| Testing | Bats |
| Context engineering | Claude skills (creds: Matt Pocock) |

### Architecture decision resolutions

- [ADR-0001: Prometheus, Blackbox Exporter and Grafana for monitoring](ADR-0001-Prometheus-blackbox-and-grafana)
- [ADR-0002: Probe results are labelled with `service`, using the Glossary name](ADR-0002-Service-label)
- [ADR-0003: Prometheus data lives in a named Docker volume, kept for 90 days](ADR-0003-Prometheus-data-in-a-named-volume)
- [ADR-0004: Dashboards are v2 resource JSON files, loaded by file provisioning](ADR-0004-Dashboards-as-v2-resource-JSON)
- [ADR-0005: Daily figures are recorded as one series per London day, from a stored day start](ADR-0005-Daily-series-per-London-day)

### Plans

- [Plan 2: Probe the three Services and store the results in Prometheus](Plan-2-Probe-the-three-Services) ([#2](https://github.com/szeyoong-low/project-99/issues/2))
- [Plan 3: Show Probe results in a Grafana dashboard defined as code](Plan-3-Grafana-dashboard-as-code) ([#3](https://github.com/szeyoong-low/project-99/issues/3))
- [Plan 4: Daily Uptime status bars over 90 London days](Plan-4-Daily-Uptime-status-bars) ([#4](https://github.com/szeyoong-low/project-99/issues/4))
- [Plan 13: Host the Observability service on the cloud](Plan-13-Host-on-the-cloud) ([#13](https://github.com/szeyoong-low/project-99/issues/13))

### Operations

- [Cost management](Cost-management)
