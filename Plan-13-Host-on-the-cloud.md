# Plan: Host the Observability service on the cloud

Ticket: [#13](https://github.com/szeyoong-low/project-99/issues/13). It moves the stack from the laptop to an Azure VM, so Stakeholders can open the dashboards at any time and Probes run 24/7. #5, #6, #7 and #11 will land on this host. #18 (SSO) is out of scope. #19 (college domain) is out of scope too, but D5 buys a stopgap domain until it arrives.

## Decisions

- **D1. Cloud provider: Azure, ~~UK South~~ Denmark East (see Deviations), on my own subscription in Imperial's tenant.** One-way door. See ADR-0006.
  - **Why Azure:** Central ICT has "an extensive relationship with Microsoft Azure" ([Context](Context)), and the [Observability service](Observability-service) puts CSG's and ICT's trust first.
  - **Why the others lose:**
    - GCP's always-free `e2-micro` runs only in US regions ([Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features))~~, and GitLab refuses non-UK IPs~~ (GitLab does accept non-UK IPs, see Deviations).
    - AWS's free option is credits that run out ([Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/)), where Azure names a VM and disks free for 12 months ([Free services](https://azure.microsoft.com/en-gb/pricing/free-services)).
    - I couldn't open a source for Oracle's free tier.
  - **Account:** signed up with my Imperial email, so the subscription sits in Imperial's Entra tenant. It has £100 of student credit, and the portal labels it pay-as-you-go. **To check before step 3:** its offer ID and spending limit, which decide how the billing is handed over and whether charges can go past the credit. Also check that the subscription's overview page lists the 12-month free services. If it doesn't, they aren't available ([check free services](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/check-free-service-usage)), and the VM and disks cost money from day one.
  - **Running cost:** about £3.20 a month:
    - a **Standard** static IPv4 at £2.80 a month. Basic public IPs were retired on 30 Sep 2025 ([upgrade guidance](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)), and a static IP is billed "irrespective of the associated resource" ([IP pricing](https://azure.microsoft.com/en-gb/pricing/details/ip-addresses/));
    - Azure DNS at about £0.40 a month (D5);
    - pennies for snapshots, state storage and Key Vault.
  - **Trade-off to name in the ADR:** until handover, I'm the subscription's owner and its billing is in my name. It's in Imperial's tenant, so CSG can be given a role on it at any time, such as Reader to audit it.
  - **Handover:** CSG takes over the subscription as it stands, with nothing rebuilt or restored. There are two parts:
    - *Access* is a role change: CSG gets Owner on the subscription, and mine is removed.
    - *Billing* is separate: I transfer the billing ownership to CSG's account. Pay-as-you-go supports that ([transfer](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/billing-subscription-transfer)), but the student offer is "nontransferable" ([Azure for Students](https://learn.microsoft.com/en-us/azure/education-hub/about-azure-for-students)), so if the offer ID turns out to be the student one, I upgrade first ([upgrade](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/upgrade-azure-subscription)).
    - If CSG would rather use a subscription of their own, they re-apply the IaC there and restore the data disk from a snapshot (D2, D7).
  - The handover must happen before I leave Imperial and lose the account. Who pays after handover is an open question for CSG, not a fact.
- **D2. VM size and storage: a free ~~B2pts v2~~ B2ats v2 (see Deviations), with Prometheus data on its own managed disk.** One-way door (storage). See ADR-0006 and the amended ADR-0003.
  - **Size:** ~~B2pts v2, Arm,~~ B2ats v2, AMD, 2 vCPU and 1 GiB ([Basv2 sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/basv2-series)). ~~Every image in `compose.yaml` publishes `linux/arm64`.~~
    - The kernel, `dockerd`, the Azure agent and the three containers (about 315 MiB on the laptop) all share the 1 GiB.
    - Size isn't a one-way door. A resize restarts the VM, and "The OS and data disks are not affected" ([resize](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/resize-vm)).
    - Running out of memory is made cheap and visible: a `mem_limit` on Grafana, so a spike kills Grafana (which restarts) and not Prometheus; a swap file; and a written trigger: **resize to ~~B2pls v2~~ B2als v2 (4 GiB) at the first OOM kill or unexplained container restart.**
    - Having a 2GB swap file (as per the [rule of thumb](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/managing_storage_devices/getting-started-with-swap_managing-storage-devices)) helps take some pressure off.
  - **Disk:** a separate P6 managed data disk. It outlives the VM, and the free allowance's two P6 disks cover one OS disk and one data disk.
    - The disk and its attachment are their own resources, with `prevent_destroy`, so replacing the VM never replaces the disk.
    - Attached at a fixed LUN 0, found by cloud-init at `/dev/disk/azure/scsi1/lun0` ([device names](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-device-names-problems)), and mounted at `/data` by filesystem label, with `nofail`.
    - Prometheus's data is a **strict bind mount** of `/data/prometheus`, with `create_host_path: false` ([Compose spec](https://docs.docker.com/reference/compose-file/container-spec/)). If the disk is missing, `compose up` fails loudly instead of Prometheus starting empty on the OS disk. Docker's data root stays on the OS disk.
  - **Backups:** Azure Disk Backup takes scheduled incremental snapshots of the data disk ([Disk Backup](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview), [incremental snapshots](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots)).
    - They guard against my mistakes (a bad `apply`, a deleted volume, a corrupted TSDB), not against a disk dying: LRS already keeps three replicas.
    - The snapshots go in the long-lived bootstrap resource group, not the stack's, so destroying the stack keeps them.
    - A snapshot of a running Prometheus is only crash-consistent, so one restore is tested (~~step 5~~ [#23](https://github.com/szeyoong-low/project-99/issues/23)).
- **D3. Provisioning: OpenTofu, with cloud-init for the machine only.** See ADR-0007.
  - **Why OpenTofu:** it's open source, so the handover carries no vendor lock-in. It gives `prevent_destroy` on the data disk and a printed plan before every apply. The `azurerm_*` code itself is not portable to another cloud; only the tool and the skills are.
  - **State:** the `azurerm` backend, a blob in a storage account in the bootstrap resource group. It supports locking ([OpenTofu azurerm backend](https://opentofu.org/docs/language/settings/backends/azurerm/)), and the pipeline reaches it over OIDC (`use_oidc`), with no account keys.
    - No secret ever passes through OpenTofu, so state holds only resource IDs and an IP. OpenTofu's state encryption ([State encryption](https://opentofu.org/docs/language/state/encryption/)) is there if that changes.
  - **Bootstrap:** a one-off, idempotent `scripts/bootstrap-azure.sh` creates what the config can't create for itself: the bootstrap resource group, the state storage account, the Key Vault (D6), the VM's user-assigned identity, and the GitHub deploy identity with its federated credential. It's the "one command" for a fresh subscription.
    - **To check first:** Imperial's tenant may not let me create an app registration, because admins can turn that off for ordinary users ([delegate app registration](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/delegate-app-roles)). If so, the deploy identity becomes a user-assigned managed identity, which can also hold a GitHub federated credential and needs only an Azure role ([federated credentials](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust-user-assigned-managed-identity)).
  - **cloud-init holds only what rarely changes**, because editing `custom_data` replaces the VM ([provider docs](https://github.com/hashicorp/terraform-provider-azurerm/blob/main/website/docs/r/linux_virtual_machine.html.markdown)), and its disk modules run once per instance ([modules](https://docs.cloud-init.io/en/latest/reference/modules.html)):
    - Docker from Docker's apt repository, with log rotation;
    - the swap file;
    - formatting the data disk with the defaults (`overwrite: false`, `partition: auto`), which skip a disk that already has a filesystem. Never `overwrite: true` or `partition: none`;
    - `/data/prometheus` and `/data/caddy`, owned by each image's UID, read from `docker image inspect`.
  - **The app half** (checkout, secrets, `compose up`) is the deploy script's, run on every deploy (D6).
  - **On merge:** `tofu apply`, then the deploy. The workflow prints the plan, so a VM replacement is visible.
- **D4. Public read, admin-only write: one HTTPS front door.** One-way door (public interface). See ADR-0008.
  - **Grafana:** anonymous `Viewer`, sign-up off, and the admin password from a secret file.
    - A Viewer can't use Explore, but can "Query data sources directly" ([Roles and permissions](https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/)). So the risk on 1 GiB is one heavy query, not a write.
    - The admin login on production is for emergencies only. Dashboards still change by *save → export → commit* on the laptop, and arrive on the host as files.
  - **Prometheus query limits**, where both routes for public queries end up ([flags](https://prometheus.io/docs/prometheus/latest/command-line/prometheus/)):
    - `--query.max-samples` lowered from 50,000,000 to a few times the heaviest dashboard query (measured in step 2);
    - `--query.max-concurrency=2`;
    - `--query.timeout=30s`, matching Grafana's data proxy timeout.
  - **Caddy is the only way in.** It publishes 80 and 443. Grafana and Prometheus publish nothing in production, and the NSG allows only 80 and 443 (D5).
    - Grafana at `/`, Prometheus at `/prometheus/` with the prefix stripped. Prometheus runs with `--web.external-url=https://<domain>/prometheus/` and `--web.route-prefix=/`, so everything inside the Compose network keeps today's paths.
    - Prometheus is read-only by allowlist: `GET` under `/api/v1/` and the UI's paths; `POST` only on `query`, `query_range`, `series` and `labels`.
    - Explicit denies, checked first: `/api/v1/admin/`, `/-/` (except `GET /-/ready`, see Deviations), `/api/v1/write` and `/api/v1/otlp`. The write flags are already off, so this is defence in depth ([Security model](https://prometheus.io/docs/operating/security/)).
  - **No Prometheus admin endpoint.** Config and rules change through git and the pipeline. The deploy reloads them with `SIGHUP` ([Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)). In an emergency, the admin uses Run Command or the Azure portal, which is root on the host.
  - **No rate limiting.** Standard Caddy has none ([rate_limit module](https://caddyserver.com/docs/modules/http.handlers.rate_limit)), and the query limits do the job.
- **D5. TLS: a stopgap domain, `doc-status.online`, with Caddy's automatic HTTPS.** See ADR-0008.
  - **This is a deviation from #13** ("no domain name is needed"), to be commented on the ticket. A bare IP looks untrustworthy and nobody can remember it. The reason for TLS is the "Not secure" label every Stakeholder would see, not the admin password.
  - **The domain is bought for one year and not renewed.** The college domain (#19) replaces it before it lapses. Stakeholders are told the new URL directly, because once it lapses anyone can register it. The link is shared widely only after the handover. Its expiry date goes on the handover list.
  - **Before sharing it,** open the URL from the college network, and email it from my Imperial account. Neither web nor mail filtering may flag or rewrite it.
  - **DNS:** an Azure DNS zone with an A record pointing at the static IP, both in OpenTofu, so the record can't drift from the IP. Delegation is a one-off manual step at the registrar, with all four name servers ([Delegate a domain](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns)). No CAA record for now.
  - **Certificates:** Caddy gets them from Let's Encrypt, falls back to ZeroSSL, redirects HTTP to HTTPS, and renews with a third of the lifetime left ([Automatic HTTPS](https://caddyserver.com/docs/automatic-https), [tls directive](https://caddyserver.com/docs/caddyfile/directives/tls)). Azure has no certificate that fits a VM.
    - Caddy's `/data` is a bind mount on the data disk. It "must not be treated as a cache" ([Conventions](https://caddyserver.com/docs/conventions)), and losing it on each deploy would soon hit Let's Encrypt's limit of 5 certificates per 7 days ([Rate limits](https://letsencrypt.org/docs/rate-limits/)).
    - Grafana's `root_url` is the HTTPS URL ([Configuration](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/)).
  - **NSG:** inbound TCP 80 and 443 from `Internet`, nothing else. No 22, 3000 or 9090. The built-in `DenyAllInbound` blocks the rest, and replies go out because the NSG is stateful ([NSG overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)).
  - **No tunnel:** the admin logs in over HTTPS.
  - **Locally and in CI,** Caddy serves a `*.localhost` site address, for which it issues its own certificate (~~to confirm in~~ confirmed in step 2), so the same Caddyfile runs everywhere. This stands in for D5's `tls internal`.
  - **Expiry is watched like a Service:** in production, a Blackbox probe of the service's own URL records its certificate's expiry.
- **D6. Deploy: managed Run Command from a GitHub-hosted runner, secrets from Key Vault.** See ADR-0007.
  - **Trigger:** push to `master`, in a job using the `production` environment, which only `master` may deploy to. The Azure federated credential's subject is ~~`repo:szeyoong-low/project-99:environment:production`~~ `repo:szeyoong-low@155276011/project-99@1496658933:environment:production` ([OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)), so no PR or other branch can get a token. That identity can write the whole resource group, so it's the one to guard. There's no separate narrow Run Command role.
  - **One named commit at a time:** `concurrency: production` with `cancel-in-progress: false` ([concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)), and the script deploys `${{ github.sha }}`.
  - **Order:** `tofu apply`, then a **managed** Run Command (`az vm run-command create`). Its instance view gives an exit code, so the job fails on a real result ([managed Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/run-command-managed)). On the VM, the script:
    1. waits for cloud-init (`cloud-init status --wait`), in case the apply just made the VM;
    2. checks out the commit;
    3. fetches the secrets from Key Vault with the VM's managed identity;
    4. logs in to `dhi.io` and runs `docker compose up -d`;
    5. sends Prometheus `SIGHUP`;
    6. runs `scripts/backfill-rules.sh`, so a renamed rule is backfilled in production (ADR-0005);
    7. ~~logs to the host, and prints a short verdict~~ (dropped, see Deviations). Output is cut to the last 4 KB.
  - **Then a smoke test from the runner,** against the public HTTPS URL. If it fails, the job goes red and I fix forward. Images are pinned by digest, so reverting the PR is the rollback.
  - **Secrets** (the `dhi.io` token and the Grafana admin password) live in a Key Vault in the bootstrap resource group, with the RBAC model. Only the VM's identity has Key Vault Secrets User ([RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)).
    - They're seeded once by hand with `az keyvault secret set`, the cloud version of copying `.env`. It isn't a deploy step, so "no manual steps" still holds.
    - The vault isn't in the stack's group because soft-delete keeps its name for 90 days after a delete ([soft-delete](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview)).
    - The password reaches Grafana as a file, read with `$__file{}`, never as an env var that `docker inspect` would show. The file is readable only by Grafana's UID, not only by root, because Grafana doesn't run as root.
    - **Residual risk:** any code on the VM can get the identity's token ([VM token](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)), so a container escape could read the vault. Accepted: the `docker` group is root anyway.
  - **CI gates the merge,** not the deploy: `ci.yml` becomes a required status check on `master`, set in the UI and recorded in CONTRIBUTING.
  - **Rejected:** SSH (an open port and a long-lived key); a self-hosted runner, which should "never be used for public repositories" ([Secure use](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)); and pull by a timer (no result on the commit, no order with `apply`, and no named commit).
- **D7. History: start fresh on the host.** See ADR-0006.
  - The laptop probed from wherever the laptop was, so its history answers a different question from a VM in ~~UK South~~ Denmark East. The laptop's volume stays where it is, unmigrated.
  - The 90-day view fills one Day at a time. Grey reads as No data (ADR-0005). A line on the dashboard says when production probing began.
  - The laptop becomes dev-only, with its own `User-Agent`, ~~`project-99-dev`~~ `doc-status-dev-<shortcode>` (see Deviations), so CSG can tell the two apart.

## Steps

Infrastructure lives in `infra/`. Compose stays at the root: `compose.yaml` is the base, used in dev and CI, and `compose.production.yaml` overlays it on the host, as the Compose docs suggest ([Compose in production](https://docs.docker.com/compose/how-tos/production/)). On the host, `.env` sets `COMPOSE_FILE=compose.yaml:compose.production.yaml`, so plain `docker compose` and the existing scripts work unchanged.

> **Reminder (D2): watch memory closely in Azure Monitor** from the first deploy (step 4). Check available memory and container restarts, and resize to ~~B2pls v2~~ B2als v2 at the first OOM kill. Expect it to be very tight on 1 GiB.

0. ~~✅**One-off human set-up.**~~
   - Sign up for Azure. Record which account and email.
   - Buy `doc-status.online` for one year. Note its expiry date.
1. ~~✅**Lock down Grafana locally, red then green** (D4).~~
   - *Red:* ~~a new `test/test-public-interface.bats`~~ new tests in `test/test-grafana.bats` (see Deviations), for now against Grafana on the Compose network:
     - an anonymous `GET` of the Probes dashboard returns 200;
     - an anonymous ~~`POST /api/dashboards/db`~~ `POST /apis/dashboard.grafana.app/v2/namespaces/default/dashboards` is refused (401 or 403) (see Deviations);
     - logging in as `admin` with the password `admin` fails;
     - signing up is refused.
   - *Green,* in `compose.yaml`:
     - `GF_AUTH_ANONYMOUS_ORG_ROLE=Viewer`, and `GF_USERS_ALLOW_SIGN_UP=false`, set explicitly;
     - the admin password from a Compose secret, read with `$__file{}`. Its source path comes from `.env` (`GRAFANA_ADMIN_PASSWORD_FILE`, gitignored, made once per clone). CI writes a random one.
   - **The export loses anonymous Editor.** Grafana keeps no volume, so a service-account token made in the UI wouldn't survive a recreate. ~~So `gcx` logs in as `admin` with the same password file. This deviates from D4's "service-account token". Check `gcx`'s variable names in the configuration docs linked in `compose.yaml`.~~ `gcx` needs no login: anonymous Viewer can read dashboards (see Deviations). The round-trip diff in `scripts/run-tests.sh` must stay green.
   - Update CONTRIBUTING: the password file, and that the local UI needs the admin login to edit.

   > TIL: `/apis/dashboard.grafana.app/v2/` is for managing Grafana dashboards as resources. `/api/` is for other backend operations.
   >
   > TIL: Grafana exposes OpenAPI docs at the `/swagger` endpoint.
2. ~~✅**Caddy as the front door, and Prometheus's limits, red then green** (D4, D5).~~
   - *Spike first:* check that Caddy issues its own certificate for a `*.localhost` site address. Pick the image: a DHI Caddy if `dhi.io` has one, otherwise the official image, pinned by digest either way. Results, from a throwaway stack with a draft Caddyfile:
     - **Certificate:** Caddy's local authority issues one for `doc-status.localhost` with no `tls` directive. HTTP redirects to HTTPS with a 308.
     - **Image:** `dhi.io/caddy:2.11` (2.11.9), for amd64 and arm64. It runs as UID 65532, has no shell, reads `/etc/caddy/Caddyfile` and keeps its certificates in `/data`. With no Caddyfile mounted, it runs its default: a static file server on port 80.
     - **Hostname:** `https://caddy` fails the TLS handshake, because Caddy has no certificate for that name. So the service needs the network alias `doc-status.localhost`.
     - **`wget` is enough, no `curl` needed.** BusyBox `wget` sends POSTs with `--post-data`, prints statuses with `-S`, and accepts `--no-check-certificate`, though its `--help` doesn't list it.
     - **Caddy sorts directives itself** ([directive order](https://caddyserver.com/docs/caddyfile/directives#directive-order)). A bare `respond 403` ran before `reverse_proxy` and blocked all of `/prometheus/`. Put the denies, the allowlist and the final 403 in sibling `handle` blocks: only the first match runs.
     - **The prefix works** with `handle_path /prometheus/*` and D4's two Prometheus flags. `/prometheus/` redirects to `/prometheus/query`, and the page's assets load. `/prometheus` without the slash needs its own redirect.
     - **The UI needs `GET /-/ready`,** which the `/-/` deny would block (see Deviations).
     - **Path tricks don't get past the denies:** `//-/healthy`, `/%2D/healthy`, `/x/../-/healthy` and `/api/v1/admin//tsdb/snapshot` all return 403.
   - *Red:* point ~~`test/test-public-interface.bats`~~ the public-interface tests in `test/test-grafana.bats` at `BASE_URL`, which for now is Caddy on the Compose network (`https://doc-status.localhost`, a network alias of the Caddy service, with certificate checks off). Add:
     - `http://` redirects to `https://`;
     - `GET /prometheus/api/v1/query?query=up` returns 200, and so does the Prometheus UI under `/prometheus/`;
     - `POST /prometheus/api/v1/query` returns 200;
     - `POST /prometheus/api/v1/admin/tsdb/delete_series`, `POST /prometheus/-/reload`, `POST /prometheus/api/v1/write` and `POST /prometheus/api/v1/otlp/v1/metrics` return 403;
     - optionally, a deliberately huge query fails fast. ~~For now a skipped test with a TODO, until `--query.max-samples` is set~~ Done: a query of 2 million samples returns 422;
     - added after the spike: `GET /prometheus/-/ready` returns 200, and `GET /prometheus/-/healthy` returns 403 (see Deviations).
     - Bats needs to send POSTs and read status codes. Check what the image's `wget` can do before reaching for `curl`.
   - *Green:* `src/caddy/Caddyfile` with the denies, then the allowlist, then Grafana. A `caddy` service in `compose.yaml` with `SITE_DOMAIN`, `HTTP_PORT` and `HTTPS_PORT` from `.env`. Add Prometheus's `--web.external-url`, `--web.route-prefix=/` and query limits. Add Grafana's `GF_SERVER_ROOT_URL`.
   - ~~Measure the heaviest dashboard query's samples (`stats=all` on the query API), and set `--query.max-samples` to a few times that.~~ Set to 1,000,000 (see Deviations). Check that every panel still loads over 90 days, once there are 90 days of data. To measure the Uptime panel's query again, and compare `peakSamples` with the limit:

     ```bash
     QUERY=$(jq -r '[..|objects|.expr?|strings|select(test("service_day"))][0]' src/grafana/dashboards/probes.json)
     END=$(date +%s)
     curl -sS http://127.0.0.1:9090/api/v1/query_range \
       --data-urlencode "query=$QUERY" \
       -d start=$((END - 90*86400)) -d end=$END -d step=86400 -d stats=all |
       jq '{status, error, samples: (.data.stats.samples | {peakSamples, totalQueryableSamples})}'
     ```
   - Open the Prometheus UI through Caddy with the browser's network tab open, and check that nothing returns 403.
   - Dev keeps Grafana and Prometheus on their `HOST_IP` ports for convenience. Production removes them (step 3).
   - `scripts/check-config.sh` adds `caddy validate` on the Caddyfile.
3. ~~✅**Provision the host as code** (D1, D2, D3, D5).~~
> Note: I am the Owner of my Subscription.

   - `scripts/bootstrap-azure.sh`, idempotent: the bootstrap resource group, the state storage account and container, the Key Vault (RBAC model), the VM's user-assigned identity with Key Vault Secrets User on the vault, and the deploy identity: an app registration (or a user-assigned managed identity, if Imperial's tenant blocks app registrations, see D3) with the federated credential for the `production` environment, roles on both resource groups, Cost Management Contributor on the subscription (for the budget below), and Storage Blob Data Contributor on the state container. Run it once.
   - Seed the vault by hand: the `dhi.io` token and a generated Grafana admin password.
   - `infra/`, applied from the laptop for now:
     - the stack's resource group, VNet and subnet, and an NSG allowing TCP 80 and 443 only;
     - a Standard static IPv4 and a network card;
     - the ~~B2pts v2 VM (Ubuntu LTS, arm64)~~ B2ats v2 VM (Ubuntu LTS, amd64) with the user-assigned identity and its cloud-init;
     - the P6 data disk and its attachment at LUN 0, both with `prevent_destroy`;
     - the DNS zone and A record;
     - the Backup vault, a daily policy, and a backup instance for the data disk, with snapshots in the bootstrap resource group;
     - a monthly budget on the whole subscription, so it covers both resource groups, with email alerts on actual and forecast cost ([budget resource](https://github.com/hashicorp/terraform-provider-azurerm/blob/main/website/docs/r/consumption_budget_subscription.html.markdown)). The amount is in [Cost management](Cost-management). Alerts go to the subscription's `Owner` role, so no email address is committed and they follow the handover. A budget only alerts: it doesn't stop anything ([budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)).
   - `check-config.sh` adds `tofu fmt -check` and `tofu validate`, in a pinned OpenTofu container. Neither needs credentials.
   - Delegate the domain at the registrar to Azure DNS's four name servers.
   - On the VM, through Run Command: run `free -m` before any stack runs, and record the base OS's memory. Check that `/data` is mounted by label, and that the two directories have the right owners.
    ```
                      total        used        free      shared  buff/cache   available
      Mem:             836         282          72           3         505         553
      Swap:           2047           0        2047
    ``` 
   - Check that `tofu plan` shows no changes right after `apply`, and that replacing the VM keeps the disk: taint it once, re-apply, and check that the disk's ID is unchanged.
4. ~~✅**Tracer bullet: a scripted first deploy, run by hand** (D4, D6, D7).~~
   - `compose.production.yaml`:
     - `ports: !reset []` on Grafana and Prometheus (confirm that Compose's `!reset` does this);
     - the strict bind mounts for `/data/prometheus` and `/data/caddy`;
     - `mem_limit` on Grafana;
     - `restart: always` on every long-running service;
     - the admin password file at the path the deploy script writes.
   - `.env.production`, committed: no secrets, just the domain and ports, and `COMPOSE_FILE`.
   - `check-config.sh` asserts that `docker compose -f compose.yaml -f compose.production.yaml config` publishes only Caddy's 80 and 443.
   - ~~`scripts/deploy.sh <sha>`~~ `scripts/deploy-observability-stack.sh` (see Deviations), run on the host. It does D6's steps ~~1 to 7~~ 3 to 6. It writes `.env` from `.env.production`, writes the password file readable only by Grafana's UID, and fetches the secrets with ~~an IMDS token and `curl`, so the VM needs no Azure CLI~~ the Azure CLI (see Deviations). Run Command's inline script waits for cloud-init, clones the repo if it's missing, checks out the SHA, and runs ~~`scripts/deploy.sh`~~ `scripts/deploy-observability-stack.sh`.
   - *Spike* while running it by hand with `az vm run-command create`:
     - does re-running `create` under the same name run the script again, or does each deploy need a new name (and old ones deleted)? **No, not if nothing in the command changed.** The name can stay the same if a parameter changes (see Deviations).
     - does a failing script give a nonzero exit code in the instance view? **Yes.**
   - Run ~~`test/test-public-interface.bats`~~ the public-interface tests in `test/test-grafana.bats` against `https://doc-status.online` with certificate checks on. Then check from outside that ports 22, 3000 and 9090 don't answer.
5. ~~✅**The CD pipeline** (D6).~~
   - `.github/workflows/deploy.yml` on push to `master`: environment `production`, `concurrency: production` with `cancel-in-progress: false`, and `id-token: write`. It runs `azure/login` with OIDC, then `tofu init`~~, `plan`~~ and `apply` (see Deviations), then the Run Command with `${{ github.sha }}`. The job fails on a nonzero exit code ~~, then runs the public-interface suite against the live URL, plus the closed-ports check~~ (moved to [#21](https://github.com/szeyoong-low/project-99/issues/21), see Deviations).
   - In the UI: create the `production` environment, limited to `master`, and make `ci.yml` a required check on `master`. Record both in CONTRIBUTING.
   - ~~The first change through the pipeline is D5's self-probe: a separate scrape job of `https://doc-status.online` that keeps only `probe_ssl_earliest_cert_expiry` (`metric_relabel_configs`), so no `probe_success` without a `service` label reaches the per-Day rules or the panels.~~ Moved to [#22](https://github.com/szeyoong-low/project-99/issues/22) (see Deviations).
   - Check a failing deploy turns the job red: run the Run Command once by hand with a SHA that doesn't exist.
6. ~~✅**The laptop becomes dev-only, and the restore is tested** (D2, D7).~~
   - `src/blackbox/config.dev.yml` with ~~`User-Agent: project-99-dev`~~ `User-Agent: doc-status-dev-<shortcode>` (see Deviations), used by `compose.yaml`. `compose.production.yaml` points Blackbox at `config.yml`. Blackbox can't expand environment variables in its config, so the two files are kept identical apart from that line by a check in `check-config.sh`.
   - Leave the laptop's `prometheus-data` volume as it is.
   - ~~Restore the latest data-disk snapshot to a new disk, attach it to the VM at LUN 1, and start a throwaway Prometheus on a copy of it. Check that it replays the WAL and serves the same `service_day:probe_success:count` as production for yesterday. Detach and delete it.~~ Moved to [#23](https://github.com/szeyoong-low/project-99/issues/23) (see Deviations).
   - Find out from the docs whether a disk restore can cross subscriptions, for the handover. If not, write down what to do instead.
     - Answered in step 8: Disk Backup can restore to another subscription, but not to another tenant ([support matrix](https://learn.microsoft.com/en-us/azure/backup/disk-backup-support-matrix)). The handover only needs this if CSG uses a subscription of their own (D1). CSG should be in the same tenant as me, so that limit shouldn't matter. The procedure will go on the Handover page ([#24](https://github.com/szeyoong-low/project-99/issues/24)). ~~Check its commands while doing this step.~~ Its commands are checked in [#23](https://github.com/szeyoong-low/project-99/issues/23).
7. ~~✅**Polish what Stakeholders see.**~~
   - The Imperial DoC services dashboard is Grafana's home, so the bare URL opens it.
   - The dashboard says "Probing from Azure ~~UK South~~ Denmark East since 〈first deploy date〉".
   - If Plan 4's open issue (the dashboard saved with "Last 6 hours") is still open, fix it now.
   - The filtering test: open the URL from the college network, and email it from my Imperial account (D5).
   - ~~README: the public URL. CONTRIBUTING: deploying, the emergency admin path, and the resize trigger.~~ Done. The bootstrap and seeding the vault go on the Handover page ([#24](https://github.com/szeyoong-low/project-99/issues/24), see Deviations).
8. ~~✅**VM health**~~
   - Set up VM memory watch (see the reminder above).
9. ~~✅**Docs.**~~
   - **ADR-0006: Azure, one ~~B2pts v2~~ B2ats v2 VM and a data disk** (D1, D2, D7): why Azure, the costs, my subscription until handover and its deadline, the resize trigger, snapshots, and starting fresh.
   - **Amend ADR-0003:** in production, Prometheus data is a strict bind mount on the data disk.
   - **ADR-0007: Provisioning and deploying** (D3, D6): OpenTofu, state, bootstrap, cloud-init's share, Run Command, secrets, and the rejected options.
   - **ADR-0008: The public interface** (D4, D5): Caddy as the only door, the paths, the query limits, anonymous Viewer, the stopgap domain and TLS.
   - ~~A **Handover** wiki page listing what's in my name: the subscription and its deadline, the domain and its expiry date, who pays, the bootstrap, and the restore procedure.~~ Moved to [#24](https://github.com/szeyoong-low/project-99/issues/24) (see Deviations).
   - Glossary entries if needed (for example, *Production*).
   - ~~Comment on #13: the domain deviation, and the export logging in as admin.~~ Recorded under Deviations instead.
9. ~~✅**Review, then close out.**~~
   - Run the full suite and the code review.
   - Bump the wiki submodule pointer.
   - Record any deviations here.

## Deviations

- **21 Dec 2026, step 9: deviations from #13 go here, not in a comment on the ticket** (step 8).
  - **A domain name after all** (D5). #13 said no domain name was needed. A bare IP shows "Not secure" to every Stakeholder, and nobody can remember it, so `doc-status.online` is bought for one year as a stopgap, with TLS from Caddy. It isn't renewed: the college domain (#19) replaces it before it expires on 21 Dec 2027. See [ADR-0008](ADR-0008-Public-interface-behind-Caddy).
  - ~~**The dashboard export logs in as `admin`** (D4, step 1). Grafana is no longer anonymous Editor, and it keeps no volume, so a service-account token made in the UI wouldn't survive a recreate. The export script reads the same admin password file as Grafana.~~ Superseded on 23 Dec 2026: the export needs no login (see below).
- **21 Dec 2026, step 9: Production's setup and restore will live on the Handover page, not in CONTRIBUTING** (steps 3, 6 and 7).
  - The bootstrap, seeding the vault, the first `apply`, delegating the domain and the restore procedure are done once per subscription, or at the handover. They sit with the rest of the handover, so CSG finds them in one place. CONTRIBUTING keeps the day-to-day work: deploying, the emergency admin path and the resize trigger (step 7).

- **22 Dec 2026, step 0: Azure subscription is under Imperial's tenant**
  - I ended up signing up with my Imperial student email, and a pleasant surprise is that because I'm already a user in the college Entra ID directory, my subscription is under their tenant. CSG trusts Azure because of *Imperial's* relationship with Microsoft, and that trust attaches to Imperial's tenant. This also makes handover much simpler: CSG can take over the running subscription, with no rebuild or restore. Access is just a role change. Billing is a separate transfer of ownership (D1).
  - One new risk: Imperial's tenant settings now apply to me, and they may block the app registration for the deploy identity (D3). Check before step 3.

- **23 Dec 2026, step 1: the public-interface tests live in `test/test-grafana.bats`, and use Grafana's new dashboard API** (steps 1, 2, 4 and 5).
  - **No separate `test/test-public-interface.bats`.** The data source health check in `test-grafana.bats` runs first and waits for Grafana to start, so the public-interface tests don't need a wait of their own.
  - **`/apis/dashboard.grafana.app/v2/` instead of `/api/dashboards/db`.** Grafana's `/swagger` docs mark the old endpoint as deprecated. The new one validates the body before checking permissions, so the test must send a valid dashboard: an invalid one gets 422 even when the caller may not write. `?dryRun=All` can't be used either, as it returns 201 even for a Viewer.

- **23 Dec 2026, step 1: the dashboard export stays anonymous, with no admin login** (D4, step 1).
  - **Viewer is enough.** The export only reads dashboards. With no credentials, `gcx` pulls the Probes dashboard as anonymous Viewer, and the filtered export matches the committed file exactly. This also keeps the admin password out of the `gcx` container.
  - **What logging in would have taken.** `$__file{}` is Grafana's own config syntax, so `gcx` sent it as the literal password and got a 401. With the right password, `gcx login` still failed, because the container has no OS keychain to save it in.
  - **A successful export doesn't prove that credentials work.** `gcx resources pull` also succeeded with a wrong password, probably by falling back to anonymous access.

- **23 Dec 2026, step 2: `GET /-/ready` is public, and Prometheus's public-interface tests get their own file** (D4, step 2).
  - **One exception to the `/-/` deny.** The Prometheus UI fetches `/-/ready` to check whether Prometheus is ready. It only reads, so only `GET` on that exact path is allowed.
  - **A test on `/-/healthy` as well as `/-/reload`.** Prometheus itself answers `/-/reload` with 403, because its lifecycle API is off, so that test passes even if Caddy lets the request through. Prometheus answers `/-/healthy` with 200, so a 403 can only come from Caddy. With the denies removed, every forbidden-endpoint test failed except the reload one.
  - **`test/test-prometheus-public.bats`** holds the Prometheus tests. Grafana's, and the HTTPS redirect, stay in `test/test-grafana.bats`. Steps 4 and 5 must run both files against the live URL.

- **23 Dec 2026, step 2: use doc-status.localhost instead of project-99.localhost as the network alias of Caddy**

- **24 Dec 2026, step 2: `--query.max-samples` is 1,000,000, more than "a few times" the heaviest dashboard query** (D4, step 2).
  - **What was measured.** Over 90 days, `peakSamples` was 834 for Uptime (1-day step), 806 for Probe history (15-minute step) and 3 for Latest Probe result. `peakSamples` is the one to compare with the limit, which caps the samples a query holds in memory at once. `totalQueryableSamples` adds up every step.
  - **Those peaks are too low to size from,** because the local Prometheus held only about 3 days of data. Estimates for 90 full days: 5,000 to 10,000 for Uptime, and at most about 33,000 for Probe history (3 Services at Prometheus's cap of 11,000 points per series).
  - **Why 1,000,000.** It's about 30 times that worst case, which leaves room for ad hoc queries in the public Prometheus UI. At roughly 16 bytes per sample, that's about 16 MB per query. The default of 50,000,000 could take about 800 MB, on a VM with 1 GiB.
  - **Still to do:** measure again with 90 days of data.

- **24 Dec 2026, step 3: Denmark East instead of UK South, and B2ats v2 instead of B2pts v2** (D1, D2).
  - **UK South is blocked.** The subscription is Azure for Students (`AzureForStudents_2018-01-01`), with the spending limit on. Its `sys.regionrestriction` policy allows only Denmark East, Belgium Central, Spain Central, Germany West Central and North Central US. To see it, run `az policy assignment list --disable-scope-strict-match`.
  - **Why Denmark East.** Belgium Central is closer to the UK, but Denmark East is the only allowed European region where the subscription can use small B-series VMs. The other three list them as `NotAvailableForSubscription`.
  - **Why B2ats v2.** Denmark East has no Arm B-series. B2ats v2 (AMD, 2 vCPU, 1 GiB) is the nearest match, and the free offer names it too ([Free services](https://azure.microsoft.com/en-gb/pricing/free-services)). The first resize step becomes B2als v2 (AMD, 4 GiB, [Basv2 sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/basv2-series)).
  - **GitLab does accept non-UK IPs.** D1 said it didn't. From a temporary container in Denmark East, the GitLab, LabTS and Scientia pages each returned 200 with the right title, 3 times out of 3.
  - **Consequence:** Probes now cross from Denmark to London, so their durations include that trip, and a network fault on the way can look like a Service outage.
  - **Upgrading to pay-as-you-go was put off.** Microsoft's docs don't say whether a student subscription keeps its credit and free services, or whether the region policy goes away. The student offer is nontransferable, so this has to be settled before the handover (D1).
  - **Still to do:** the price of B2ats v2 in Denmark East after the free year, for [Cost management](Cost-management).

- **24 Dec 2026, step 3: resources are named after `doc-status`, not `project-99`** (D5, step 3).
  - **Two names, two meanings.** Project 99 is still the umbrella name for the whole project, including the repo and this wiki. `doc-status` names the running service and its resources, and matches the domain.
  - **Azure names** are `<type>-doc-status-<purpose>`, for example `rg-doc-status-bootstrap` and `kv-doc-status-bootstrap`, with [Microsoft's abbreviations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations) for the type. The state storage account is `stdocstatustofu`, because storage accounts allow only lowercase letters and numbers. Most Azure names can't be changed after creation ([naming convention](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)), so these outlive the stopgap domain.
  - **Also renamed:** the Compose project, and the `User-Agent` that Probes send. Both were `project-99` ([ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume), [Observability service](Observability-service)). The dev `User-Agent` will be `doc-status-dev` (step 6).
  - **Consequence:** Compose prefixes volumes with the project name, so the local stack now starts with an empty `doc-status_prometheus-data`. The old history stays in `project-99_prometheus-data`. Production isn't affected: it hasn't started yet, and uses a bind mount.

- **24 Dec 2026, step 3: resource naming will follow a standard naming convention**
  - Names are `<type>-doc-status-<purpose>`, with Microsoft's [type abbreviations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations).

- **24 Dec 2026, step 3: how the deploy identity is set up** (D3, D6, step 3).
  - **A user-assigned managed identity, not an app registration.** Imperial's tenant blocks app registrations for ordinary users (`allowedToCreateApps` is `false`), so D3's fallback applies.
  - **GitHub's subject includes numeric IDs.** Repos created after 15 July 2026 get this format ([OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)), so the subject in D6 would never have matched.
  - **The bootstrap creates the production resource group, not `infra/`.** The deploy identity's Contributor role needs a group to be scoped to. The alternative is Contributor on the whole subscription. `infra/` reads the group as a data source.
  - **Only Reader on the bootstrap resource group,** plus Managed Identity Operator on the VM's identity, to attach it to the VM. Contributor there could change the vault, the state account and the identities themselves.
  - **No Key Vault role.** The pipeline never handles secrets. Key Vault Secrets Officer goes to whoever runs the bootstrap, to seed the vault.
  - **Consequence:** the deploy identity can't assign roles. The Backup vault's two roles ([back up managed disks](https://learn.microsoft.com/en-us/azure/backup/backup-managed-disks)) must be created by the first `apply`, from the laptop as Owner.

- **24 Dec 2026, step 3: OpenTofu runs from our own image for the checks, and natively for `plan` and `apply`** (D3, steps 3 and 5).
  - **Why our own image.** Since 1.10, OpenTofu's official images can't be used directly ([Docker install](https://opentofu.org/docs/v1.13/intro/install/docker/)). `infra/Dockerfile` copies the binary from the official `minimal` image into the hardened Alpine base (`dhi.io/alpine-base`). The `minimal` image alone can't run `tofu init`, because it has no CA certificates.
  - **Not pushed to a registry.** The laptop and CI each build it from the Dockerfile, so there are no extra credentials and nothing more to hand over. Both base images are multi-arch, so the build works on amd64 and arm64 without an image index of our own.
  - **`plan` and `apply` don't use it.** The `azurerm` provider's CLI login needs `az` on the PATH ([Azure CLI guide](https://github.com/hashicorp/terraform-provider-azurerm/blob/main/website/docs/guides/azure_cli.html.markdown)), which the image doesn't have. The laptop uses a host install, and `deploy.yml` will use [`opentofu/setup-opentofu`](https://github.com/opentofu/setup-opentofu).
  - **One version everywhere:** `infra/versions.tf` pins the exact version, so any other one refuses to run. The pin is in a `language` block, because OpenTofu 1.13 takes `required_version` in `.tf` files as a Terraform constraint and ignores it ([Settings](https://opentofu.org/docs/v1.13/language/settings/)).

- **24 Dec 2026, step 3: how `infra/` differs from the plan** (D2, D3, step 3).
  - **`prevent_destroy` is on the data disk only, not on its attachment.** A new VM needs a new attachment ([provider docs](https://github.com/hashicorp/terraform-provider-azurerm/blob/v5.16.0/website/docs/r/virtual_machine_data_disk_attachment.html.markdown)), so protecting the attachment would block every VM replacement.
  - **A script formats and mounts the data disk, not cloud-init's disk modules.** OpenTofu attaches the disk after the VM exists, but those modules run early in the first boot. `cloud-init.yml` writes a script that waits for LUN 0 and formats the disk only if it's blank.
  - **The SSH key is a dummy.** Azure needs an SSH key or a password to create a VM. The config holds only a public key, whose private half was deleted, so no secret is in the state.
  - **The bootstrap also registers the resource providers `infra/` needs.** Version 5 of `azurerm` no longer registers them by default, and the deploy identity can't.
  - **Chosen here:** Ubuntu ~~24.04~~ 26.04 LTS (corrected on 25 Dec 2026: `vm.tf` has always used 26.04), a daily snapshot at 03:00 UTC kept for 14 days, and a 2 GiB swap file.

- **25 Dec 2026, step 4: separate out VM health monitoring to step 8**

- **25 Dec 2026, step 4: how the deploy differs from the plan** (D3, D6, step 4).
  - **The VM reads its secrets with the Azure CLI, not `curl`.** `az login --identity` and `az keyvault secret show` replace two hand-written HTTP requests and the JSON parsing. `cloud-init.yml` installs `azure-cli` from [Microsoft's apt repository](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt), and `jq`.
  - **Consequence:** editing `cloud-init.yml` replaces the VM, but the data disk stays. The CLI takes about 630 MB on the OS disk, and some of the 1 GiB of memory while it runs, so watch memory during deploys.
  - **Run Command's inline script waits for cloud-init and checks out the commit (D6's steps 1 and 2), not the deploy script.** So the deploy script is always the version in the commit being deployed, and never replaces itself while Bash is reading it. The inline script is `scripts/apply-changes-to-vm.sh`, and the deploy script is `scripts/deploy-observability-stack.sh`, not `scripts/deploy.sh` as planned.
  - **Each deploy also restarts Caddy, Blackbox and Grafana.** `docker compose up -d` doesn't recreate a container when only the contents of a bind mount change, so an edited Caddyfile would have no effect. This costs a few seconds of downtime per deploy. Prometheus still reloads with `SIGHUP`.
  - **`scripts/trigger-deployment.sh <sha> [deploy ID]` starts the deploy,** by hand now and from the pipeline in step 5. It has two safeguards. The first is a `DEPLOY_ID` parameter that must be different every time, because Azure skips a Run Command that hasn't changed. It defaults to a timestamp. The pipeline should pass `${{ github.run_id }}-${{ github.run_attempt }}`, because `run_id` alone stays the same when a job is re-run ([contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts)). Without it, retrying a failed deploy of the same commit would do nothing and show the old result. The second is checking the execution state and exit code in the instance view, and failing if the script on the VM failed.
  - **The SHA reaches the inline script as an environment variable,** `COMMIT_SHA`, not as `$1`. The Azure CLI names every parameter, and named ones become environment variables ([managed Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/run-command-managed)).
  - **The deploy script writes no log on the host, and prints no verdict** (D6's step 7). `trigger-deployment.sh` prints the output and errors from the instance view, then says whether the deploy succeeded, and when. The instance view keeps only the last 4 KB of output, so the start of a long deploy's output is lost.

- **25 Dec 2026, step 5: the live-site checks and the self-probe are now their own issues** (D5, D6, step 5).
  - **[#21](https://github.com/szeyoong-low/project-99/issues/21): the public-interface tests and the closed-ports check** after each deploy. **[#22](https://github.com/szeyoong-low/project-99/issues/22): the self-probe** that records the certificate's expiry. Both are blocked by #13, and neither is needed for its acceptance criteria. The decisions in D5 and D6 still stand.
  - **Consequence:** until #21 is done, a green deploy only means that the script on the VM succeeded, not that the site is reachable. Until #22 is done, nothing records a failed certificate renewal.

- **25 Dec 2026, step 5: the workflow has no separate `tofu plan`.** `tofu apply -auto-approve` prints the same plan before it applies, so a VM replacement is still visible in the log (D3). A separate plan would only help if a person or a script checked it before the apply.

- **25 Dec 2026, step 6: the restore rehearsal is now its own issue,** [#23](https://github.com/szeyoong-low/project-99/issues/23) (D2, step 6). It isn't needed for #13's acceptance criteria. D2 still stands.
  - **Consequence:** until #23 is done, the backups are untested, and the restore procedure on the Handover page is unproven.

- **25 Dec 2026, step 6: the dev `User-Agent` is `doc-status-dev-<shortcode>`, not `doc-status-dev`** (D7, step 6).
  - **Each contributor fills in their own shortcode** in `src/blackbox/config.dev.yml` (see CONTRIBUTING), so the `User-Agent` shows whose machine a Probe came from, not only that it's a dev one.
  - **The check in `check-config.sh` accepts any shortcode,** including the unfilled placeholder. It fails if anything else differs between the two files, or if the dev config uses production's `User-Agent`. A second check fails if production doesn't load `config.yml`.

- **25 Dec 2026, step 7: writing the handover runbook is now its own issue,** [#24](https://github.com/szeyoong-low/project-99/issues/24) (D1, step 9). It's the Handover wiki page, and it isn't needed for #13's acceptance criteria.
  - **Consequence:** until #24 is done, the steps for setting up a fresh subscription are only in the scripts, their comments and this plan.
