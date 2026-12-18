---
status: accepted
---

# Dashboards are v2 resource JSON files, loaded by file provisioning

Every Grafana dashboard is committed to the repo as a `dashboard.grafana.app/v2` resource in a `.json` file. The file holds `apiVersion`, `kind: Dashboard`, `metadata.name` (the dashboard's uid) and `spec`. Grafana loads these files through classic file provisioning (a `type: file` dashboard provider), from a read-only bind mount, so the dashboards that run are the files on disk. The committed file is the source of truth. Edits made in the UI reach the repo only through an export script. The Prometheus data source is file-provisioned as well.

Every dashboard panel from [#4](https://github.com/szeyoong-low/project-99/issues/4) to [#7](https://github.com/szeyoong-low/project-99/issues/7) is written in this format, so changing it later means rewriting all of them. That is why this decision is recorded.

## Considered options

- **Classic dashboard JSON.** This is what the UI's "Classic" export produces, and the format the Grafana community catalog requires. Rejected: Grafana 13 edits dashboards as v2, and converts a classic dashboard on load: "V1 dashboards are migrated to v2 automatically when loaded" ([Dynamic dashboards GA](https://grafana.com/whats-new/2026-04-08-dynamic-dashboards-is-now-generally-available/)). A spike on 13.4.0 confirmed it: a classic file stays stored as `v0alpha1` and is converted on every read. A classic file in the repo would need a conversion on every round trip between the UI and the repo. Dynamic dashboard layouts also need the resource format: "You *must* use the Kubernetes resource format to provision dashboards v2 / dynamic dashboards" ([Provision Grafana](https://grafana.com/docs/grafana/latest/administration/provisioning/)). The stakeholder pitch needs those layouts.
- **A `dashboard.grafana.app/v1` resource.** It wraps the classic JSON model, so it has the same conversion cost. Rejected for the same reason.
- **v2 resources in YAML.** The UI can export a V2 Resource as JSON or YAML ([Share dashboards and panels](https://grafana.com/docs/grafana/latest/dashboards/share-dashboards-panels/)). Rejected: on 13.4.0, classic file provisioning **silently ignored** a `.yaml` dashboard, with no error in the log. The API also returns JSON, so an export script would need a YAML converter.
- **Generated dashboards: the [Foundation SDK](https://grafana.com/docs/grafana/latest/as-code/observability-as-code/) or [Grafonnet](https://grafana.github.io/grafonnet/).** Rejected: a generator turns code into JSON in one direction only, so an edit made in the UI can't flow back into the code. Grafonnet also describes itself as "experimental", and Grafana says it "is not officially supported".
- **[Git Sync](https://grafana.com/docs/grafana/latest/as-code/git-sync/) as the loader.** Deferred, not rejected. Grafana "polls the provisioned Git resources to synchronize", so it reads the remote branch, and tests can't see a change that hasn't been pushed. It is configured with `provisioning.grafana.app/v0alpha1` resources applied to a running Grafana ([Set up as code](https://grafana.com/docs/grafana/latest/as-code/git-sync/git-sync-setup/set-up-code/)), and it "only supports dashboards and folders". It is the expected loader for a deployed instance later, read-only (an empty `workflows` list makes a repository read-only). Because the files are already v2 resources, switching to it later changes the loader, not the files.

## Consequences

- Files name the stable `dashboard.grafana.app/v2`. Grafana 13.4.0 serves six dashboard API versions (`v2`, `v2beta1`, `v2alpha1`, `v1`, `v1beta1` and `v0alpha1`), and names `v2` as the preferred one. Pinning the stable version stops an upgrade from quietly changing the file shape.
- Dashboard files must end in `.json`. A `.yaml` file fails silently: the stack looks healthy and the dashboard is missing.
- The export script reads `/apis/dashboard.grafana.app/v2/namespaces/default/dashboards/<uid>`. For a v2 dashboard, the legacy `/api/dashboards/uid/<uid>` route returns a classic conversion. "Starting in Grafana 13, `/api` endpoints are being deprecated in favor of the `/apis` route" ([HTTP API](https://grafana.com/docs/grafana/latest/developers/http_api/)).
- Reading back through `/apis` adds defaults to `spec` (`annotations`, `cursorSync`, `links`, `preload`, `tags`, `variables`) and `grafana.app/*` annotations to `metadata`. The export script has to handle them, or every export shows them as a diff.
- Publishing a dashboard to the community catalog would need a separate Classic export.
- Moving to Git Sync means taking these dashboards off the file provider first: "Git Sync cannot take ownership of a resource while an unmanaged resource with the same UID exists in Grafana" ([Usage and limitations](https://grafana.com/docs/grafana/latest/as-code/git-sync/usage-limits/)).
