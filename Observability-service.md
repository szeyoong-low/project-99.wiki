## Health checks

### Service coverage (in order of priority)

- Frontend web servers (all) -> focus now

    > To figure out: are there dedicated health check endpoint?

- SSH connection (GitLab) -> leave for later

- Git operations - ingress (`git push`) and egress (`git pull`/`git fetch`) -> leave for later

- Backend APIs (Scientia, LabTS) -> leave for later

### Data to collect

- HTTP status

- Response time

- Out of scope: DNS, TLS certificate validity

### Probing mechanism

- Frequency: once per minute

> [GitLab's built-in Prometheus metrics](https://docs.gitlab.com/administration/monitoring/prometheus/) are available to anyone who can access them (no authentication required).
    - Question: What metrics are available?
    - Question: How can I export?
    - Question: Is it on in our instance?

> [GitLab's built-in Grafana integration](https://docs.gitlab.com/administration/monitoring/performance/grafana_configuration/): less preferable as I would like to consolidate all metrics under a single Prometheus instance

> Question: How does Blackbox Exporter work? How does it interact with Prometheus?

### References

- [GitLab system uptime](https://status.gitlab.com/)

- [GitHub status](https://www.githubstatus.com/)

## Metric scraping

> Question: How does Prometheus collect metrics? How can I configure its data sources?

## Metric storage

> Question: How does Prometheus work as a time series database? Do I need to set anything up? Where does it store the database?

## Metric querying

> Question: How can users make PromQL queries? Do I need to set up a server?

## Metric visualisation

> Question: How does Grafana integrate with Prometheus?

- Key metrics: uptime percentage, response time, downtime counter

- Time horizon: 2 months, as per convention

## Orchestration of components

For the demo, I will start with a locally hosted container cluster orchestrated by Docker Compose.

> Question: How does Grafana work? I read that is a server app, not a static frontend.

## Out of scope for now

- Alerting service

- Public access to the dashboard

- Annotate events with CSG notices and tickets

- Cloud deployment with Kubernetes/ECS outside of department network
