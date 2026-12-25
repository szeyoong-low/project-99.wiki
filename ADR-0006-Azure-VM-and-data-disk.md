---
status: accepted
---

# The Observability service runs on one Azure B2ats v2 VM, with its data on a separate managed disk

The [Observability service](Observability-service) runs in Production on one Azure VM in Denmark East, in my own subscription, inside Imperial's Entra tenant, until the handover. The VM is a B2ats v2 (AMD, 2 vCPU, 1 GiB). Prometheus's data lives on a separate P6 managed data disk, and Azure Disk Backup takes daily incremental snapshots of it. Production starts with no history: the laptop's data stays on the laptop.

The provider, the storage layout and the starting history are all expensive to reverse. Moving clouds means rewriting the infrastructure code, and stored Probe results can't be reshaped or recovered later. That is why this decision is recorded. It comes from [Plan 13](Plan-13-Host-on-the-cloud) (D1, D2 and D7).

## Considered options

### Cloud provider

- **Google Cloud.** Rejected: its always-free `e2-micro` runs only in US regions ([Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features)), far from the Services it would probe.
- **AWS.** Rejected: its free option is credits that run out ([Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/)). Azure names a VM and disks that are free for 12 months ([Free services](https://azure.microsoft.com/en-gb/pricing/free-services)).
- **Oracle Cloud.** Not considered further: I couldn't open a source for its free tier.
- **Azure.** Chosen. Central ICT has "an extensive relationship with Microsoft Azure" ([Context](Context)), and the Observability service puts CSG's and ICT's trust first. The subscription sits in Imperial's own tenant, so that relationship covers it more directly than a personal account would.

### Region

- **UK South.** The first choice, as it's closest to the Services. Rejected: a policy on my Azure for Students subscription (`sys.regionrestriction`) blocks it.
- **Belgium Central, Spain Central or Germany West Central.** Allowed by the policy. Rejected: on 24 Dec 2026, their small B-series VMs were `NotAvailableForSubscription`.
- **North Central US.** Allowed, and has B2pts v2. Rejected: too far from the Services.
- **Denmark East.** Chosen: the only allowed European region with small B-series VMs. GitLab, LabTS and Scientia all answered normally from there on 24 Dec 2026.

### VM size

- **B2pts v2 (Arm, 1 GiB).** Also in the free offer, and the first choice, because Arm costs less once the free year ends. Rejected: Denmark East has no Arm B-series.
- **B2als v2 (AMD, 4 GiB).** Not free. Kept as the first resize step.
- **B2ats v2 (AMD, 2 vCPU, 1 GiB).** Chosen ([Basv2 sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/basv2-series)). It's in the free offer ([Free services](https://azure.microsoft.com/en-gb/pricing/free-services)). The kernel, `dockerd`, the Azure agent and the containers share 1 GiB, and the containers alone used about 315 MiB on the laptop. Size isn't a one-way door: a resize restarts the VM, and "The OS and data disks are not affected" ([resize](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/resize-vm)).

### Where Prometheus's data lives

- **A named volume on the OS disk, as on the laptop ([ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume)).** Rejected: the OS disk goes with the VM. Changing cloud-init replaces the VM ([ADR-0007](ADR-0007-OpenTofu-and-Run-Command)), so the history would go with it.
- **A separate P6 managed data disk.** Chosen. It outlives the VM, and the free offer's two P6 disks cover one OS disk and one data disk. The disk and its attachment are separate OpenTofu resources, so replacing the VM never replaces the disk. The disk has `prevent_destroy`. The attachment can't have it, because a new VM needs a new attachment. It is attached at LUN 0, found at `/dev/disk/azure/scsi1/lun0` ([device names](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-device-names-problems)), and mounted at `/data` by filesystem label, with `nofail`.

### Backups

- **None, relying on LRS.** Rejected: LRS's three replicas guard against a dying disk, not against my mistakes, such as a bad `apply`, a deleted directory or a corrupted TSDB.
- **Azure Disk Backup.** Chosen: scheduled incremental snapshots of the data disk ([Disk Backup](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview), [incremental snapshots](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots)), with no protected-instance fee. The snapshots go in the long-lived bootstrap resource group, not the stack's, so destroying the stack keeps them.

### Starting history

- **Move the laptop's volume to the host.** Rejected: the laptop probed from wherever the laptop happened to be (on campus, at home, or asleep). Its `probe_success` answers a different question from a VM in Denmark East, and mixing the two in one series would make a bar mean two different things.
- **Start fresh, and keep the laptop probing in parallel.** Rejected: two probers with the same `User-Agent` look the same to CSG.
- **Start fresh on the host.** Chosen. The laptop's volume stays where it is, unmigrated. The laptop becomes dev-only, with its own `User-Agent: doc-status-dev`.

## Consequences

- **Probes cross from Denmark to London.** Their durations include that trip, and a network fault on the way can look like a Service outage.
- **The running cost is about £3.20 a month** for the first 12 months: a Standard static IPv4 (£2.80) and an Azure DNS zone (about £0.40). Snapshots, state storage and Key Vault cost pennies. Basic public IPs were retired on 30 Sep 2025 ([upgrade guidance](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)), and a static IP is billed "irrespective of the associated resource" ([IP pricing](https://azure.microsoft.com/en-gb/pricing/details/ip-addresses/)). The breakdown and the free year's end date are in [Cost management](Cost-management).
- **Until the handover, I own the subscription and its billing is in my name.** It's in Imperial's tenant, so CSG can be given a role on it at any time, such as Reader to audit it.
- **At the handover, CSG can take over the running subscription,** with nothing rebuilt. Access is a role change. Billing is separate: I transfer the billing ownership to CSG's account ([transfer](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/billing-subscription-transfer)), after an upgrade to pay-as-you-go if the subscription turns out to be on the non-transferable student offer ([Azure for Students](https://learn.microsoft.com/en-us/azure/education-hub/about-azure-for-students)). This is untested, and must happen before I leave Imperial and lose the account. Who pays after that is an open question for CSG.
- **Memory is the tightest resource.** Grafana has a `mem_limit`, so a spike kills Grafana (which restarts) and not Prometheus, and the host has a swap file. **Resize trigger: resize to B2als v2 (4 GiB) at the first OOM kill or unexplained container restart.** Watch available memory and container restarts in Azure Monitor.
- **Prometheus's data is a strict bind mount of `/data/prometheus`**, with `create_host_path: false` ([Compose spec](https://docs.docker.com/reference/compose-file/container-spec/)). If the disk is missing, `docker compose up` fails loudly instead of Prometheus starting empty on the OS disk. Docker's data root stays on the OS disk. This amends [ADR-0003](ADR-0003-Prometheus-data-in-a-named-volume) for Production.
- **A snapshot of a running Prometheus is only crash-consistent.** On restore, Prometheus has to replay its WAL. The restore is untested until [#23](https://github.com/szeyoong-low/project-99/issues/23) is done.
- **A restore can cross subscriptions, but not tenants.** "Restoring a disk from backup to the same or a different subscription is supported", but "you can't backup/restore Azure Disks across tenant" ([support matrix](https://learn.microsoft.com/en-us/azure/backup/disk-backup-support-matrix)). Incremental snapshots themselves "can't be moved between subscriptions" ([incremental snapshots](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots)), so if CSG rebuilds in a subscription of their own instead, the history goes through a Disk Backup restore, not a snapshot move.
- **The 90-day view fills one Day at a time.** Until then, the earlier Days are grey, which reads as No data ([ADR-0005](ADR-0005-Daily-series-per-London-day)). A line on the dashboard says when Production probing began.
