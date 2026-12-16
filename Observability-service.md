## Health checks

### Service coverage (in order of priority)

- Frontend web servers (Scientia, GitLab, LabTS) -> focus now

- SSH connection (GitLab) -> leave for later

- Git operations - ingress (`git push`) and egress (`git pull`/`git fetch`) -> leave for later

- Backend APIs (Scientia, LabTS) -> leave for later

### Data to collect

- HTTP status

- Response time

- Out of scope: DNS, TLS certificate validity

### Probing mechanism

- Frequency: once per minute

- [GitLab's built-in Prometheus metrics](https://docs.gitlab.com/administration/monitoring/prometheus/)

    - Challenge: while they are available to anyone who can access them (no authentication required), access is guarded by an [IP allowlist](https://docs.gitlab.com/administration/monitoring/ip_allowlist/). Same with the [health-check endpoints](https://docs.gitlab.com/administration/monitoring/health_check/#ip-allowlist). Without being whitelisted, I can only check the sign in pages.
 
    - [Available metrics](https://docs.gitlab.com/administration/monitoring/prometheus/gitlab_metrics/).

- [GitLab's built-in Grafana integration](https://docs.gitlab.com/administration/monitoring/performance/grafana_configuration/): less preferable as I would like to consolidate all metrics under a single Prometheus instance for easy querying and integration with Grafana.

- Blackbox Exporter for pinging public IP addresses

    - Challenge: it does not have support for SSH. Might need to build our own exporter if GitLab's built-in Prometheus metrics cannot be accessed.
    
    - Challenge: Imperial's GitLab instance and LabTS do not have publicly accessible health check endpoints. Requesting for the home page redirects (302) to a sign in page (200).

    - Limitation: not meaningful for Scientia's frontend as it is a SPA. This will be addressed once we check the backend APIs.

### References

- [GitLab system uptime](https://status.gitlab.com/)

- [GitHub status](https://www.githubstatus.com/)

## Metric scraping

The Prometheus server scrapes targets over HTTP by making a request to each exporter over HTTP (at the `/metrics` endpoint by default), who in turn request the target and translate responses into Prometheus format. A module can parameterise the translation. The server then runs the rule engine to decide whether to record or raise alerts.

## Metric storage

Metrics are written to a local time-series database at `./data`.

- Challenge: Long-term storage is needed by writing to a remote filesystem. This is the biggest hurdle to deployment as a cluster.

## Metric querying

Users can make PromQL queries out of the box by accessing the HTTP API or web page hosted by the Prometheus instance.

## Metric visualisation

Grafana is a server app. It takes Prometheus as a [data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/configure/) in its configuration file.

- Key metrics: uptime percentage, response time, downtime counter

- Time horizon: 90 days, and set the retention period to match. (This is only meaningful after deploment to the cloud.)

## Orchestration of components

For the demo, I will start with a locally hosted container cluster orchestrated by Docker Compose.

> Question: How does Grafana work? I read that is a server app, not a static frontend.

## Out of scope for now

- Alerting service

- Public access to the dashboard, private access to the querying interface.

- Annotate events with CSG notices and tickets.

- Cloud deployment outside of department network, first with EC2, then with Kubernetes/ECS.
