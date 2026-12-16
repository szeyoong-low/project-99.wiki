---
status: accepted
---

# Prometheus, Blackbox Exporter and Grafana for monitoring

Phase 1 probes Services from outside the department network with [Blackbox Exporter](https://github.com/prometheus/blackbox_exporter), stores the results in [Prometheus](https://prometheus.io/) and shows them in [Grafana](https://grafana.com/docs/grafana/latest/introduction/).

We chose this stack over a ready-made status-page tool because one standard metrics store matters more for what comes later than getting a status page for free. Later plans include adding GitLab's own Prometheus metrics, which are [Prometheus-native](https://docs.gitlab.com/administration/monitoring/prometheus/gitlab_metrics/), putting Probe results alongside server logs, and handing the system over to CSG.

## Considered options

- **[Gatus](https://github.com/TwiN/gatus)**: achieves a lot of Project 99's Phase 1 objectives. It provides out of the box:

- HTTP, TCP and SSH Probes
- Supports conditions on status, body and response time
- Provides a status page with announcements and maintenance windows.
- Can expose Prometheus metrics at `/metrics`
- Alerting

Rejected as:

- It is a paid SaaS service, the cost of which CSG would like to avoid. It is not that hard to build rather than buy.

- Its history lives in its own storage, but CSG wants to own their data. I believe it is better for all Prometheus metrics to be housed in one instance so that it is easier to query across different data sources to get a holistic picture of all services.

- I want to retain customisability as I envision integrating the status page with the Incident reporting page during Phase 2.

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)**: supports HTTP keyword and TCP checks and multiple status pages. Its README doesn't mention Prometheus support. Rejected for the same reason.

## Consequences

- The status-page view (one bar per day for 90 days) has to be built as a Grafana dashboard. It doesn't come free.

- Prometheus keeps data for 15 days by default and must be set to 90 days. Its storage is local only ("not clustered or replicated") and NFS isn't supported ([storage](https://prometheus.io/docs/prometheus/latest/storage/)), so long-term storage means an always-on machine with a local disk and snapshot backups.
