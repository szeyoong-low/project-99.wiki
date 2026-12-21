Welcome to the project-99 wiki!

## Phase 1

### Tech stack

| Layer | Choice |
|---|---|
| Probing | Blackbox Exporter |
| Metrics and recording rules | Prometheus |
| Dashboards | Grafana |
| Reverse proxy and TLS | Caddy, Let's Encrypt |
| Hosting | Azure (Virtual Machines, Managed Disks, DNS, Key Vault, Run Command) |
| Infrastructure as code | OpenTofu, cloud-init |
| Containers | Docker Compose |
| DevOps | Git, GitHub Actions, Lefthook, Bash, jq |
| Testing | Bats |
| Coding agent | Claude Code (Skills: credit to Matt Pocock) |

Reverse proxy, hosting and infrastructure as code arrive with [Plan 13](Plan-13-Host-on-the-cloud).

### Architecture decision resolutions

- [ADR-0001: Prometheus, Blackbox Exporter and Grafana for monitoring](ADR-0001-Prometheus-blackbox-and-grafana)
- [ADR-0002: Probe results are labelled with `service`, using the Glossary name](ADR-0002-Service-label)
- [ADR-0003: Prometheus data lives in a named Docker volume, kept for 90 days](ADR-0003-Prometheus-data-in-a-named-volume)
- [ADR-0004: Dashboards are v2 resource JSON files, loaded by file provisioning](ADR-0004-Dashboards-as-v2-resource-JSON)
- [ADR-0005: Daily figures are recorded as one series per London day, from a stored day start](ADR-0005-Daily-series-per-London-day)
- [ADR-0006: The Observability service runs on one Azure B2pts v2 VM, with its data on a separate managed disk](ADR-0006-Azure-VM-and-data-disk)
- [ADR-0007: The host is provisioned with OpenTofu and cloud-init, and deployed by managed Run Command from GitHub Actions](ADR-0007-OpenTofu-and-Run-Command)
- [ADR-0008: The public interface is one HTTPS front door, Caddy, with anonymous read and admin-only write](ADR-0008-Public-interface-behind-Caddy)

### Plans

- [Plan 2: Probe the three Services and store the results in Prometheus](Plan-2-Probe-the-three-Services) ([#2](https://github.com/szeyoong-low/project-99/issues/2))
- [Plan 3: Show Probe results in a Grafana dashboard defined as code](Plan-3-Grafana-dashboard-as-code) ([#3](https://github.com/szeyoong-low/project-99/issues/3))
- [Plan 4: Daily Uptime status bars over 90 London days](Plan-4-Daily-Uptime-status-bars) ([#4](https://github.com/szeyoong-low/project-99/issues/4))
- [Plan 13: Host the Observability service on the cloud](Plan-13-Host-on-the-cloud) ([#13](https://github.com/szeyoong-low/project-99/issues/13))

### Operations

- [Cost management](Cost-management)
