# Glossary

The language of Project 99: making the reliability of Imperial Computing's teaching services visible and measurable.

## Language

### Monitoring

**Service**:
A department system that students and staff depend on and that Project 99 monitors. For now: GitLab, LabTS and Scientia.
_Avoid_: system, site, app

**Probe**:
One automated request to a Service from outside the department network, the way a student would make it. It passes or fails.
_Avoid_: ping, health check, heartbeat

**Downtime**:
Time during which Probes of a Service fail, whether or not the failure was planned.
_Avoid_: unavailability

**Planned downtime**:
Downtime that CSG announced in advance, such as weekly backups or monthly storage integrity checks. It still counts as Downtime.
_Avoid_: maintenance window, scheduled outage

**No data**:
A period in which no Probes ran because the probing machine was offline. It counts as neither up nor Downtime.
_Avoid_: gap, blackout

**Outage**:
A run of at least two consecutive failed Probes of a Service. It ends at the next Probe that passes.
_Avoid_: incident, downtime event

**Day**:
A calendar day in London time, from midnight to midnight, changing with British Summer Time. It is 24 hours long, or 23 or 25 on the days the clocks change. Daily figures such as Uptime are per Day.
_Avoid_: UTC day, 24 hours

**Uptime**:
The share of Probes of a Service that passed over a period, with No data left out.
_Avoid_: availability, health

**Response time**:
The total time a passing Probe takes, from DNS lookup to the last byte, as a student would wait for it.
_Avoid_: latency, ping time

### Hosting

**Production**:
The Observability service as Stakeholders see it, running on the Azure host at its public URL. Its Probes are the ones the figures come from.
_Avoid_: live, prod server, the cloud

**Dev**:
A copy of the stack on a contributor's machine, for changing and testing the service. Its Probes identify themselves as `doc-status-dev`, and its figures aren't published.
_Avoid_: local, the laptop

**Handover**:
Moving the Observability service, its history, and everything held in the project author's name into CSG's ownership.
_Avoid_: transfer, migration

### Incident management

**Incident**:
An issue with a Service that people report on Project 99's ticket board. It may or may not match an Outage.
_Avoid_: outage, ticket, complaint
