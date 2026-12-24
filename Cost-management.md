# Cost management

## Monthly operational cost breakdown

| Provider | Service | Pricing scheme | Estimated monthly cost | Cost levers |
|---|---|---|---|---|
| Azure | Virtual machine: B2ats v2 (Arm, 2 vCPU, 1 GiB) | [Free for 12 months](https://azure.microsoft.com/en-gb/pricing/free-services): 750 hours a month each of B2pts v2 and B2ats v2. Afterwards [£5.90/month](https://azure.microsoft.com/en-gb/pricing/details/virtual-machines/linux/#pricing) (pay-as-you-go)| £0 for 12 months | Switch from AMD to Arm. Resize to B2als v2 only at the first OOM kill (ADR-0006). A 1- or 3-year reservation once CSG adopts it |
| Azure | Managed disks: [OS disk and data disk](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview?googsrc=ai-uk#azure-vm-disk-roles) (2 × P6 Premium SSD, 64 GiB) | [Free for 12 months](https://azure.microsoft.com/en-gb/pricing/free-services): two 64 GB P6 SSDs and 2 million I/O operations. Afterwards [£9.42/month](https://azure.microsoft.com/en-gb/pricing/details/managed-disks/) (pay-as-you-go, excluding mount prices) | £0 for 12 months | The data is a few MB, so a smaller or Standard SSD disk would do after the free year |
| Azure | Disk Backup: incremental snapshots of the data disk | [No protected instance fee](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview). [Incremental snapshots](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots) are "billed for the used size only". The free offer includes 1 GB of snapshots | ~£0 (a few MB) | Retention period, and backup frequency |
| Azure | Static public IPv4 (Standardv2 - ARM) | [Hourly](https://azure.microsoft.com/en-gb/pricing/details/ip-addresses/), charged "irrespective of the associated resource" | £2.80 | None while the service needs a fixed address. Delete it with the stack, not separately |
| Azure | DNS: one zone (`doc-status.online`) | [Per zone and per query](https://azure.microsoft.com/en-gb/pricing/details/dns/): £0.382 per zone a month for the first 25 zones, £0.306 per million queries for the first billion | £0.40 | Delete the zone when the college domain (#19) replaces it |
| Azure | Storage account: OpenTofu state | [Free for 12 months](https://azure.microsoft.com/en-gb/pricing/free-services): 5 GB locally redundant storage (LRS) hot block with 20,000 read and 10,000 write operations. Afterwards [£0.0147/GB/month](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/) (pay-as-you-go). Cost of operations should be negligible. | ~£0 (one small blob) | — |
| Azure | Key Vault: two secrets | [Free for 12 months](https://azure.microsoft.com/en-gb/pricing/free-services): 10,000 transactions RSA 2048-bit keys or secret operations, Standard tier | ~£0 (a few reads per deploy) | — |
| Azure | Data transfer out | From North America, Europe to any destination: [free for first 100GB/month](https://azure.microsoft.com/en-us/pricing/details/bandwidth/) | ~£0 (dashboard traffic only) | — |
| Let's Encrypt | TLS certificates, issued and renewed by Caddy | Free | £0 | — |
| GitHub | Actions runners | Standard runners are free for [public repositories](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | £0 | Keep the repo public. If we migrate to DoC's GitLab, we will be using our existing runners. |
| Docker | Hardened Images (`dhi.io`) | DHI Community is [free](https://docs.docker.com/subscription-billing/plans/dhi/) | £0 | — |
| **Total** | | | **~£3.20 for the first 12 months** | |

**Offsets:** £100 of student credit, which more than covers the first year's IP and DNS (about £38). Student credit is valid for one year, and renews each year that I'm an active student ([Azure for Students](https://learn.microsoft.com/en-us/azure/education-hub/about-azure-for-students)).

For now, I have no payment method linked. The spending limit is on.

## One-off and annual costs

| Provider | Item | When | Cost | Notes |
|---|---|---|---|---|
| Spaceship | `doc-status.online` domain, one year | Once, at purchase | $1.18 | Not renewed: the college domain (#19) replaces it before it expires. |
| Azure | Free 12 months for the VM and disks | Ends 12 months after the account is created | — | After that, the VM and disks are billed at pay-as-you-go rates (above) |

## Proactive monitoring

I will set an Azure budget with email alerts on actual and forecast cost, defined in OpenTofu next to the rest of the stack. Start at £5 a month: above the expected £3.20, so it stays quiet in a normal month, but low enough to catch the VM or disks being billed unexpectedly.

## Renewals and deadlines

- Azure free 12 months: 21 Dec 2027 (account creation date + 12 months)
    - Billing date: 9th of every month
    - Student credit: valid for one year, renewable while I'm a student
    - My Imperial account: the handover must happen before I leave Imperial and lose it
- `doc-status.online` expiry: 21 Dec 2027. Move to the college domain before this date
