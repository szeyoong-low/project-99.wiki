---
status: accepted
---

# The host is provisioned with OpenTofu and cloud-init, and deployed by managed Run Command from GitHub Actions

Azure resources are defined in OpenTofu, in `infra/`. cloud-init sets up only what rarely changes on the machine. On every push to `master`, a GitHub-hosted runner runs `tofu apply`, then deploys the pushed commit with a **managed** Run Command. On the VM, `scripts/deploy-observability-stack.sh` reads the secrets from Key Vault with the VM's managed identity. A one-off `scripts/bootstrap-azure.sh` creates what OpenTofu can't create for itself.

The provisioning tool, where state lives, how secrets reach the host and who can deploy are hard to change once a stack runs on them, and they set what CSG takes over at the handover. That is why this decision is recorded. It comes from [Plan 13](Plan-13-Host-on-the-cloud) (D3 and D6).

## Considered options

### Provisioning tool

- **Portal clicks or `az` scripts.** Rejected: neither prints a plan before a change, and neither can protect the data disk from being replaced.
- **Terraform.** Rejected: its licence isn't open source, and the project prefers open source so the handover carries no lock-in.
- **OpenTofu.** Chosen. It's open source, prints a plan before every `apply`, and gives `prevent_destroy` on the data disk ([ADR-0006](ADR-0006-Azure-VM-and-data-disk)). The `azurerm_*` code itself isn't portable to another cloud: only the tool and the skills are.

### State

- **Local state on the laptop.** Rejected: the pipeline couldn't read it.
- **The `azurerm` backend,** a blob in a storage account in the bootstrap resource group. Chosen: it supports locking ([OpenTofu azurerm backend](https://opentofu.org/docs/language/settings/backends/azurerm/)), and the pipeline reaches it over OIDC (`use_oidc`), with no account keys. No secret ever passes through OpenTofu, so state holds only resource IDs and an IP. OpenTofu's [state encryption](https://opentofu.org/docs/language/state/encryption/) is there if that changes.

### What cloud-init does

- **Everything, including the app.** Rejected: editing `custom_data` replaces the VM ([provider docs](https://github.com/hashicorp/terraform-provider-azurerm/blob/main/website/docs/r/linux_virtual_machine.html.markdown)), and the disk modules run once per instance ([modules](https://docs.cloud-init.io/en/latest/reference/modules.html)).
- **Only the machine.** Chosen. cloud-init installs Docker from Docker's apt repository with log rotation, adds a swap file, formats the data disk only if it is blank (with a small script, because the disk is attached after cloud-init's own disk modules have run), and creates `/data/prometheus` and `/data/caddy`, owned by each image's UID. The checkout, the secrets and `docker compose up` belong to the deploy script, which runs on every deploy.

### How a deploy reaches the host

- **SSH from the runner.** Rejected: it needs an open port and a long-lived key.
- **A self-hosted runner on the VM.** Rejected: self-hosted runners should "never be used for public repositories" ([Secure use](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)).
- **The VM pulls `master` on a timer** (GitOps-style). Rejected: the result lives on the VM, so a failed deploy leaves no red mark on the commit. It has no order with `tofu apply`, so Compose could start before a disk or NSG change lands. It deploys whatever `master` is when the timer fires, not a named commit.
- **Action Run Command** (`az vm run-command invoke`). Rejected: it "returns the output and any errors" ([Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/run-command)), but doesn't promise a Linux exit code, so a failing script can look like a success.
- **Managed Run Command** (`az vm run-command create`). Chosen. Its instance view holds the "exit code, standard output, and standard error", and "A nonzero ExitCode indicates an unsuccessful execution" ([managed Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/run-command-managed)). So the job fails on a real result. It needs no inbound port.

### Secrets

- **GitHub secrets passed through Run Command.** Rejected: the secrets would pass through GitHub and Azure's Run Command records.
- **`random_password` in OpenTofu.** Rejected: the password would land in state.
- **Key Vault, read by the VM's own identity.** Chosen. The `dhi.io` token and the Grafana admin password live in a Key Vault in the bootstrap resource group, with the RBAC model. Only the VM's user-assigned identity has Key Vault Secrets User ([RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)). The deploy script signs in as that identity and reads them with the Azure CLI, which cloud-init installs. The vault isn't in the stack's resource group because soft-delete keeps its name for 90 days after a delete ([soft-delete](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview)), which would break a `destroy` followed by an `apply`.

## Consequences

- **Bootstrap.** `scripts/bootstrap-azure.sh` is one-off and idempotent. It creates the bootstrap resource group, the state storage account and container, the Key Vault, the VM's user-assigned identity, and the GitHub deploy identity with its federated credential. It's the "one command" for a fresh subscription, and the handover's starting point.
- **One manual step remains:** seeding the vault once with `az keyvault secret set`. It's the cloud version of copying `.env`, which the project already accepts, and it isn't a deploy step.
- **Who can deploy.** The job uses the `production` environment, which only `master` may deploy to. The federated credential's subject is `repo:szeyoong-low@155276011/project-99@1496658933:environment:production` ([OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)), so no PR or other branch can get a token. That identity can write to the whole stack resource group, which is the same as root on the VM. **It is the identity to guard.** There's no separate, narrower Run Command role.
- **One named commit at a time.** `concurrency: production` with `cancel-in-progress: false` lets a running deploy finish and keeps only the newest waiting one ([concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)). The script deploys `${{ github.sha }}`.
- **The deploy's order.** First `tofu apply`, whose plan is printed so a VM replacement is visible. Then the Run Command, whose script waits for cloud-init, checks out the commit, fetches the secrets, logs in to `dhi.io` and runs `docker compose up -d`. It then sends Prometheus `SIGHUP` and runs `scripts/backfill-rules.sh`, so a renamed rule is backfilled in Production ([ADR-0005](ADR-0005-Daily-series-per-London-day)). Nothing is logged on the host, and the instance view keeps only the last 4 KB of output, so the start of a long deploy's output is lost.
- **A smoke test from the runner** against the public HTTPS URL checks the NSG, Caddy, the certificate and the containers in one go, from where Stakeholders stand. If it fails, the job goes red and I fix forward. Images are pinned by digest, so reverting the PR is the rollback.
- **CI gates the merge, not the deploy.** `ci.yml` is a required status check on `master`, set in GitHub's UI and recorded in CONTRIBUTING.
- **The password reaches Grafana as a file,** read with `$__file{}`, and never as an environment variable, which `docker inspect` would show. The file is readable only by Grafana's UID.
- **Residual risk, accepted:** any code on the VM can get the identity's token ([VM token](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)), so a container escape could read the vault. The `docker` group is root anyway.
