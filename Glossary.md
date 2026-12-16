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

**Uptime**:
The share of Probes of a Service that passed over a period, with No data left out.
_Avoid_: availability, health

**Response time**:
The total time a passing Probe takes, from DNS lookup to the last byte, as a student would wait for it.
_Avoid_: latency, ping time

### Incident management

**Incident**:
An issue with a Service that people report on Project 99's ticket board. It may or may not match an Outage.
_Avoid_: outage, ticket, complaint
