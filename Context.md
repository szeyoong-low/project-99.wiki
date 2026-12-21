## Scope

I will focus on Imperial Computing's teaching needs instead of their research needs.

## Key context

- All submission deadlines are at 7pm local time, commonly on a Friday.

## Systems covered

- [GitLab (self-hosted)](https://gitlab.doc.ic.ac.uk/)

    - Only one instance houses all of the deparment's version control needs: teaching, research, development of internal applications. There are plans to separate them.

    - Reachable over the public internet, not placed behind college firewall. Students do not have access to a VPN.

    - The storage layer is fault tolerant with at least 3 redundant copies, but only one of the four replicas serves reads and writes.

    - Weekly backups are made to a separate web storage platform and to tape.

    - Health checks not allowed on some ports. Repeated SSH authentication failure may lead to blacklisting.

    - Known weaknesses:

        - Web UI, SSH ingress and egress can be very slow or unavailable near deadlines.

        - Lots of regular maintenance and backup windows that take down the whole system: storage integrity checks at the start of every month, weekly backups that begin on Friday night and run into Sunday, emergency security patches.

        - CSG suspects that disc I/O is the main point of failure as they claim that compute, memory, and networking are sufficiently scaled to handle microbursts.

        - Frequent target of suspected DDoS attacks.

    - Managed by CSG.

- [LabTS server](https://teaching.doc.ic.ac.uk/labts/)

    - Web UI can be very slow or unavailable near deadlines.

    - No API exposed, all actions must be done through the web UI.

    - Developed and managed primarily by Mark Wheelhouse.

- [Scientia](https://scientia.doc.ic.ac.uk/2627/modules)

    - Web UI and assignment submission service can be unavailable near deadlines.

    - API not exposed, all actions must be done through the web UI.

    - Frontend is a single-page app (SPA) that requests from the [backend](https://scientia.doc.ic.ac.uk/api).

    - Developed by EdTech.

<img src="./labts-architecture.png" />

Image credits: LabTS website

Out of scope: Testing queue and clients, TeachDB, LabTS PostgreSQL, Edstem

## Key stakeholders

- Students (undergraduates, taught postgraduates)

    - Push code to and pull code from GitLab through the Git CLI.

    - Collaborate on Merge Requests and manage issue boards on GitLab's web UI.

    - Submit code commits and trigger automated testing reports on LabTS.

    - Submit documents on Scientia.

    - View assignments, module information, academic record, etc. on Scientia.

    - Swamp course Q&A boards with complaints about downtime and requests for extensions.

- Staff (teaching fellows, research postgraduates)

    - Conduct code reviews through GitLab's web UI.

    - Download code submissions from LabTS.

    - Upload assignment feedback on Scientia.

- [Computing Support Group (CSG)](https://www.imperial.ac.uk/computing/people/csg/)

    - Manage self-hosting of GitLab.

    - Manage infrastructure (inc. Linux and Windows system administration) for on-prem computing resources used to host applications developed by other teams, both on-site and in a remote data centre.

    - Manage incidents.

    - No concrete and binding SLOs, though that may change in the near future after some reorganisations to the deparment.
    
    - Not much observability and monitoring, rely on manual incident reporting.

    - There is a rudimentary incident management system: users send an email to a dedicated address ([doc-help@imperial.ac.uk](mailto:doc-help@imperial.ac.uk)) which creates tickets on a management system that only CSG staff can see. Virtually nobody knows about its existence.

    - Public service announcements are displayed on the deparment's website and lab computers.

    - Understaffed and under-resourced. They do not have sufficient manpower to administer the department's systems and complete crucial upgrades, let alone provide support outside of working hours when most incidents happen (especially around 7pm deadlines).

    - The architecture of systems is not publicly discussed, though there is no reason it cannot be.

    - Concerns about cost, data confidentiality, the stability of college-wide systems, and bad experiences with some providers are preventing them from moving to the cloud.

    - Reluctant to increase the surface area they are responsible for.

    - Key people: Sergio Maffeis (director), Lloyd Kamara (team lead), Duncan White (team lead).

- [Electronic marking systems](https://www.imperial.ac.uk/staff/educational-development/teaching-toolkit/remote-online-learning/case-studies/electronic-marking-and-tests/)

    - Build and maintain LabTS.

    - Key people: Mark Wheelhouse (director, team lead).

- [EdTech](https://edtech.pages.doc.ic.ac.uk/)

    - Build and maintain Scientia and other smaller intra-departmental services.

    - Key people: Robert Chatley (director), Ivan Procaccini (team lead).

- [Central ICT](https://www.imperial.ac.uk/admin-services/ict/)

    - Manage computing resources and services shared across the whole university, including some virtual machines, TLS certificates, DNS records, etc., some of which have interfered with departmental systems and caused downtime.

    - Have an extensive relationship with Microsoft Azure: they run VMWare servers on Azure data centres in Woking, use Microsoft SSO, have GitHub instances, buy MS365 subscriptions for all members of the college.

    - Pushing for the use of SSO and passkeys college-wide. However, there is a long backlog of services to be onboarded to SSO.

    - Highest priority is the security of the university's systems.

    - Run their own GitHub instances: most of it is hosted on the cloud while an on prem instance is reserved for projects that need a high level of data confidentiality

    - Third-party support from 6pm to 12am.

    - Communication about problems is at times inefficient. Central ICT may insist that there is no problem at all.

- Department leadership

    - Aware of some service degradations, and are currently discussing how to address problems.
