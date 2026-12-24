---
status: accepted
---

# The public interface is one HTTPS front door, Caddy, with anonymous read and admin-only write

In Production, Caddy is the only way in. It publishes ports 80 and 443 at `https://doc-status.online`, serves Grafana at `/` and a read-only Prometheus at `/prometheus/`, and gets its certificates automatically. Grafana gives anonymous visitors the `Viewer` role. Prometheus's query limits protect the 1 GiB host from heavy public queries.

The URL and paths Stakeholders bookmark, and what anyone on the internet may read or change, form a public interface. Once the link is shared, they are expensive to change. That is why this decision is recorded. It comes from [Plan 13](Plan-13-Host-on-the-cloud) (D4 and D5).

## Considered options

### Who can read and write

- **Anonymous Editor, as on the laptop.** Rejected: anyone on the internet could change dashboards.
- **A login for everyone.** Rejected: Stakeholders should see the dashboards without an account. SSO is a later ticket ([#18](https://github.com/szeyoong-low/project-99/issues/18)).
- **Anonymous `Viewer`, sign-up off, and an admin login for emergencies.** Chosen. A Viewer can't use Explore, but can "Query data sources directly" ([Roles and permissions](https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/)), so the risk on 1 GiB is one heavy query, not a write. Dashboards still change by *save → export → commit* on the laptop, and reach the host as files ([ADR-0004](ADR-0004-Dashboards-as-v2-resource-JSON)).

### How the ports are exposed

- **Grafana on 3000 and Prometheus on 9090, opened in the NSG.** Rejected: there would be no TLS, two ports to secure, and Prometheus's write and admin endpoints would be one flag away.
- **Caddy on 80 and 443, nothing else.** Chosen. Grafana and Prometheus publish no ports in Production. The NSG allows inbound TCP 80 and 443 from `Internet` only. The built-in `DenyAllInbound` blocks the rest, and replies go out because the NSG is stateful ([NSG overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)). There's no port 22 and no tunnel: the admin logs in over HTTPS.

### Prometheus's public routes

- **No public Prometheus.** Rejected: CSG and curious Stakeholders should be able to query the raw Probe results.
- **A read-only allowlist in Caddy.** Chosen. Explicit denies come first: `/api/v1/admin/`, `/-/`, `/api/v1/write` and `/api/v1/otlp`. Then `GET` is allowed under `/api/v1/` and the UI's paths, and `POST` only on `query`, `query_range`, `series` and `labels`. The write flags are already off, so the denies are defence in depth ([Security model](https://prometheus.io/docs/operating/security/)). Prometheus runs with `--web.external-url=https://doc-status.online/prometheus/` and `--web.route-prefix=/`, so everything inside the Compose network keeps today's paths.

### Protecting the host from heavy queries

- **Rate limiting in Caddy.** Rejected: standard Caddy has none ([rate_limit module](https://caddyserver.com/docs/modules/http.handlers.rate_limit)).
- **Prometheus's query limits**, where both public routes end up ([flags](https://prometheus.io/docs/prometheus/latest/command-line/prometheus/)). Chosen. `--query.max-samples` is lowered from 50,000,000 to 1,000,000: about 30 times the estimated heaviest dashboard query over 90 days, which leaves room for ad hoc queries, and roughly 16 MB per query at 16 bytes per sample. `--query.max-concurrency=2`, and `--query.timeout=30s`, matching Grafana's data proxy timeout.

### Domain and TLS

- **A bare IP over HTTP.** Rejected: every Stakeholder would see "Not secure", and nobody can remember an IP. TLS is there for that label more than for the admin password.
- **The college domain.** Preferred, but it's a later ticket ([#19](https://github.com/szeyoong-low/project-99/issues/19)).
- **A stopgap domain, `doc-status.online`, bought for one year and not renewed.** Chosen. This deviates from [#13](https://github.com/szeyoong-low/project-99/issues/13), which said no domain name was needed.
- **Certificates from Caddy's automatic HTTPS.** Chosen. Caddy gets them from Let's Encrypt, falls back to ZeroSSL, redirects HTTP to HTTPS, and renews with a third of the lifetime left ([Automatic HTTPS](https://caddyserver.com/docs/automatic-https), [tls directive](https://caddyserver.com/docs/caddyfile/directives/tls)). Azure has no certificate that fits a VM.

## Consequences

- **DNS is code.** An Azure DNS zone and an A record to the static IP live in OpenTofu, so the record can't drift from the IP. Delegating the domain at the registrar to all four name servers is a one-off manual step ([Delegate a domain](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns)). There's no CAA record for now.
- **Caddy's `/data` is a bind mount on the data disk.** It "must not be treated as a cache" ([Conventions](https://caddyserver.com/docs/conventions)). Losing it on each deploy would soon hit Let's Encrypt's limit of 5 certificates per 7 days ([Rate limits](https://letsencrypt.org/docs/rate-limits/)).
- **Grafana's `root_url` is the HTTPS URL** ([Configuration](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/)).
- **The same Caddyfile runs everywhere.** In dev and CI, Caddy serves a `*.localhost` site address with a certificate it issues itself. Only `SITE_DOMAIN` and the ports change, through `.env`.
- **No Prometheus admin endpoint.** Config and rules change through git and the pipeline, and the deploy reloads them with `SIGHUP` ([Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)). In an emergency, the admin uses Run Command or the Azure portal, which is root on the host.
- **The stopgap domain expires on 21 Dec 2027** ([Cost management](Cost-management)). The college domain replaces it before then. Stakeholders are told the new URL directly, because once the old domain lapses anyone can register it. The link is shared widely only after the handover.
- **Before the link is shared,** it is opened from the college network and emailed from an Imperial account, to check that neither web nor mail filtering flags or rewrites it.
- **Certificate expiry is watched like a Service.** A Blackbox probe of the service's own URL records `probe_ssl_earliest_cert_expiry`, and keeps nothing else, so no unlabelled `probe_success` reaches the per-Day rules.
- **Grafana's admin password** comes from a secret file ([ADR-0007](ADR-0007-OpenTofu-and-Run-Command)). The dashboard export doesn't use it: anonymous `Viewer` can read dashboards, so the export needs no login.
