## Health checks

### Service coverage

- Frontend web servers (Scientia, GitLab, LabTS)

### Probing mechanism

- Frequency: once per minute

- Blackbox Exporter probes each Service's URL

    - Challenge: it does not have support for SSH. Might need to build our own exporter if GitLab's built-in Prometheus metrics cannot be accessed. It might be possible to use its TCP probe to check reachability over SSH.
    
    - Challenge: Imperial's GitLab instance and LabTS do not have publicly accessible health check endpoints. Requesting for the home page redirects (302) to a sign in page (200). For now, I will just request the sign in pages.

    - Limitation: not meaningful for Scientia's frontend as it is a SPA. This will be addressed once we check the backend APIs. For now, I will still probe the frontend server until I get the backend endpoint.

    - Every check send a `User-Agent` header that names `"project-99"`

## Metrics of interest

### Raw data

- HTTP status

- Response time

### Conversion into metrics

- Classification of uptime

    - 2XX status code, contains expected text in body, do not follow redirects.

    - Time out after 10s.

    - Planned downtime counts as downtime for now.

    - Uptime = Probes that passed / Probes that ran, per Service per day

- Median and P95 Response time (total request time, including DNS and TLS).

    - Failed Probes are left out as they already count as Downtime.

## Scraping

The Prometheus server scrapes targets by making an HTTP request to each exporter (at `/metrics` by default). Most exporters just report metrics they already hold. Blackbox is different: Prometheus calls its `/probe?target=...&module=...` endpoint, and Blackbox makes a request to the target and translates the response into Prometheus format. A module can parameterise the translation. The server then runs the rule engine to decide whether to record or raise alerts.

## Storage

Prometheus writes metrics to its local time-series database, kept in a named Docker volume, `prometheus-data`. It keeps them for 90 days (`--storage.tsdb.retention.time=90d`; the default is 15 days). See [ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume).

- The Compose file sets the project name to `project-99`, so the stack finds the same volume whatever directory the repo is cloned into.

- `docker compose down -v` deletes the volume and every Probe result in it. Stop the stack with `docker compose down`.

- The volume lives on the host's local disk. Prometheus's local storage is "not clustered or replicated", so losing that disk loses the data. Back it up with [snapshots](https://prometheus.io/docs/prometheus/latest/storage/).

- Challenge: local storage. A remote filesystem is not an option: Prometheus doesn't support NFS or other non-POSIX filesystems ([storage](https://prometheus.io/docs/prometheus/latest/storage/)). Long-term storage means an always-on machine with a local disk or block storage (see [ADR-0001](ADR-0001-Prometheus-blackbox-and-grafana)). Think of Prometheus as a single replica database that's not meant to scale.

- Challenge: fault tolerance given the tight coupling of compute and storage. Can be relieved with replication (running 2 identidal instances with separate disks) or snapshoting of the block volume.

- If the need for long-term retention arises, we can use remote writes into object storage. Thanos and Mimir are options.

## Querying

Users can make PromQL queries out of the box by accessing the HTTP API or web page hosted by the Prometheus instance.

## Visualisation

Grafana is a server app. It takes Prometheus as a [data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/configure/) in its configuration file.

- Key metrics:
    
    - Uptime percentage by day.

    - Median and P95 Response time.
    
    - Minutes of Downtime per day (not accurate until 24/7 monitoring starts).

    - Outages per week.

- Time horizon: 90 days, and set the retention period to match.

- Time periods: display an individual bar for each day
- Display colours (caveat that they do not correspond to an SLO)

    - Green: >= 99%
    - Amber: 90-99%
    - Red: < 90%
    - Grey: No data at all throughout the day

- Days run midnight to midnight Europe/London time, changing with British Summer Time, rather than UTC

- Label each bar with coverage (Probes that ran / 1,440 Probes per day) in the tooltip.

- Caveat that figures are partial until monitoring runs 24/7.

- Dashboard should be configured as code.

## Testing

- Uptime, Outage and Response time as Prometheus recording rules. Their definitions then live in one place that can be tested, and Grafana just reads them.

- Unit tests with `promtool test rules`. For example, the `18:58 / 19:00–19:20` scenario should produce exactly one Outage.

- Config checks with `promtool check config` and Blackbox's `--config.check`.

- One integration test that starts Docker Compose and confirms Prometheus has a `probe_success` series for each Service.

## Deployment

For the demo, I will start with a locally hosted container cluster orchestrated by Docker Compose. I will ignore the implications of running it from my machine for now and mark gaps when my machine is offline as "no data".

Later, I will deploy it on the cloud, outside the department network. Factors to consider

- Cloud provider: candidates are AWS, Google, Microsoft, Oracle. Priority is security and trust by CSG and central ICT. Cost and ease of setting up are secondary.

- Provisioned virtual machine: CPU, RAM

- Persistent disc: mounted as local filesystem, storage capacity, snapshots

- Networking: static public IP address, no need for load balancing

- Terraform: IaC, state management via HCP Terraform

- Continuous deployment: SSH into VM in GH runner vs Git sync read only vs local repo provisioning

- Access control: anonymous read access to Grafana, admin-only access to everything else

## Out of scope for now

- Alerting service

- Annotate events with CSG notices and tickets.

- Cover more important access points

    - SSH connection (GitLab)

    - Git operations - ingress (`git push`) and egress (`git pull`/`git fetch`)

    - Backend APIs (Scientia, LabTS)

- [GitLab's built-in Prometheus metrics](https://docs.gitlab.com/administration/monitoring/prometheus/) (out of scope for now)

    - Challenge: while they are available to anyone who can access them (no authentication required), access is guarded by an [IP allowlist](https://docs.gitlab.com/administration/monitoring/ip_allowlist/). Same with the [health-check endpoints](https://docs.gitlab.com/administration/monitoring/health_check/#ip-allowlist). Without being whitelisted, I can only check the sign in pages.
 
    - [Available metrics](https://docs.gitlab.com/administration/monitoring/prometheus/gitlab_metrics/).

    - [GitLab's built-in Grafana integration](https://docs.gitlab.com/administration/monitoring/performance/grafana_configuration/): less preferable as I would like to consolidate all metrics under a single Prometheus instance for easy querying and integration with Grafana.

- Integrating with Imperial College Microsoft SSO

- College domain name

## References

- [Introduction to the Prometheus Monitoring System | Key Concepts and Features](https://youtu.be/STVMGrYIlfg?si=NWw5GCJbIOshZe4U)

- [GitLab system uptime](https://status.gitlab.com/)

- [GitHub status](https://www.githubstatus.com/)
