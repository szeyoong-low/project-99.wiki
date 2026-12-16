---
status: accepted
---

# Probe results are labelled with `service`, using the Glossary name

Every Probe result in Prometheus carries a `service` label whose value is the Service's Glossary name in lower case: `gitlab`, `labts` or `scientia`. The label comes from `labels:` on the target in the scrape config. `instance` still holds the probed URL, for debugging.

Every recording rule and dashboard panel keys on this label, so it is expensive to change later. A rename splits each Service's history in two: old series keep the old label, so queries must cover both forever, or the history before the rename is lost.

## Considered options

- **The default `instance` label (the probed URL)**, which the [multi-target exporter guide](https://prometheus.io/docs/guides/multi-target-exporter/) relabeling gives you for free. Rejected: a URL names *how* a Service is reached, not *which* Service it is. It changes whenever we probe a different page, such as Scientia's backend API in place of its frontend.
- **One scrape job per Service, with `job` as the name.** Rejected: it couples the Service's identity to how scraping is organised.
- **A hostname as the value** (`gitlab.doc.ic.ac.uk`). Rejected: CSG plans to split GitLab across instances ([Context](Context)), so hostnames will change while the Service students depend on doesn't.

Prometheus's own guidance is to "use labels to differentiate the characteristics of the thing that is being measured" ([Naming: Labels](https://prometheus.io/docs/practices/naming/#labels)). The thing measured here is a Service.

## Consequences

- Values are lower case, and PromQL matching is case-sensitive. `service="GitLab"` matches nothing, without any error.
- A Service with several Probes later (for example GitLab over SSH) gets a second label to tell them apart. That is additive: existing `service=` queries keep working.
- Queries must not key on `module` or `instance`, even though each currently maps one-to-one to a Service.
