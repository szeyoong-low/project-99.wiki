# Cost management

What the Observability service costs to run, as planned in [Plan 13](Plan-13-Host-on-the-cloud) ([#13](https://github.com/szeyoong-low/project-99/issues/13)). Figures marked *to confirm* haven't been checked against a pricing page or the Azure pricing calculator yet. Check them, and compare the breakdown with the first real bills.

## Monthly operational cost breakdown

| Provider | Service | Pricing scheme | Estimated monthly cost | Cost levers |
|---|---|---|---|---|
| Azure | Virtual machine: B2pts v2 (Arm, 2 vCPU, 1 GiB) | [Free for 12 months](https://azure.microsoft.com/en-gb/pricing/free-services): 750 hours a month each of B2pts v2 and B2ats v2. Pay-as-you-go afterwards | £0 for 12 months. Afterwards *to confirm* (Arm is cheaper than the AMD B2ats v2) | Arm over AMD. Resize to B2pls v2 only at the first OOM kill (ADR-0006). A 1- or 3-year reservation once CSG adopts it |
| Azure | Managed disks: OS disk and data disk (2 × P6 Premium SSD, 64 GiB) | [Free for 12 months](https://azure.microsoft.com/en-gb/pricing/free-services): two 64 GB P6 SSDs and 2 million I/O operations | £0 for 12 months. Afterwards *to confirm* | The data is a few MB, so a smaller or Standard SSD disk would do after the free year |
| Azure | Static public IPv4 (Standard) | [Hourly](https://azure.microsoft.com/en-gb/pricing/details/ip-addresses/), charged "irrespective of the associated resource" | £2.80 | None while the service needs a fixed address. Delete it with the stack, not separately |
| Azure | DNS: one zone (`doc-status.online`) | [Per zone and per query](https://azure.microsoft.com/en-gb/pricing/details/dns/): £0.382 per zone a month for the first 25 zones, £0.306 per million queries for the first billion | £0.40 | Delete the zone when the college domain (#19) replaces it |
| Azure | Disk Backup: incremental snapshots of the data disk | [No protected instance fee](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview). [Incremental snapshots](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots) are "billed for the used size only". The free offer includes 1 GB of snapshots | ~£0 (a few MB) | Retention period, and backup frequency |
| Azure | Storage account: OpenTofu state | Pay-as-you-go, *to confirm* | ~£0 (one small blob) | — |
| Azure | Key Vault: two secrets | Per operation, *to confirm* | ~£0 (a few reads per deploy) | — |
| Azure | Data transfer out | *To confirm* | ~£0 (dashboard traffic only) | — |
| Let's Encrypt | TLS certificates, issued and renewed by Caddy | Free | £0 | — |
| GitHub | Actions: CI on PRs, deploy on merge to `master` | Free for a public repository, *to confirm* | £0 | Keep the repo public |
| Docker | Hardened Images (`dhi.io`) | *To confirm* | £0 so far | — |
| **Total** | | | **~£3.20 for the first 12 months** | |

> TODO: price the VM and the disks after the free year in the [pricing calculator](https://azure.microsoft.com/en-gb/pricing/calculator/) for UK South, and add the total after the free year.

**Offsets:** Azure for Students' USD 100 credit, if it applies to this subscription ([students page](https://azure.microsoft.com/en-gb/free/students)). It would cover the IP and DNS for the first year.

**Who pays:** I do, until the handover. Who pays after the handover is an open question for CSG.

## One-off and annual costs

| Provider | Item | When | Cost | Notes |
|---|---|---|---|---|
| Spaceship | `doc-status.online` domain, one year | Once, at purchase | $1.18 | Not renewed: the college domain (#19) replaces it before it expires. Put the expiry date under *Renewals and deadlines* |
| Azure | Free 12 months for the VM and disks | Ends 12 months after the account is created | — | After that, the VM and disks are billed at pay-as-you-go rates (above) |

## Proactive monitoring

> TODO: set an Azure budget with email alerts on actual and forecast cost, defined in OpenTofu next to the rest of the stack. Start at about £5 a month, so the first unexpected charge stands out.

## Renewals and deadlines

- Azure free 12 months: 21 Dec 2027 (account creation date + 12 months)
- Azure for Students: renews yearly while I'm a student. The handover must happen before it ends
- `doc-status.online` expiry: 21 Dec 2027. Move to the college domain before this date

## Notes

- The Azure account is under my Imperial email ([syl125@ic.ac.uk](mailto:syl125@ic.ac.uk)).
