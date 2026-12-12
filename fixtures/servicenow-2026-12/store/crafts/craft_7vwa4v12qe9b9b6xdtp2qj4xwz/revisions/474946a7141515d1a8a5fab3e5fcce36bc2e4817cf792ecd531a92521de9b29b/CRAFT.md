---
applicability_contexts:
  - "Linking to, or navigating to, a workspace built in a scoped ServiceNow app."
  - "A scoped workspace, including its generated home and list routes, shows 'The page you are looking for could not be found'."
  - "Writing ux_route ACLs for a scoped workspace."
csp_spec: "0.19.0"
description: "A scoped app's configurable workspace is served at /x/<vendor code>/<path>/ (the scope prefix without x_), not /now/<path>/; the /now/ form returns the generic 'page could not be found' with nothing in syslog and no client error."
id: "craft_7vwa4v12qe9b9b6xdtp2qj4xwz"
kinds:
  - "insight"
name: "workspace-url__scoped-apps-use-x-vendor-prefix"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:13.781Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "workspace"
  - "ui-builder"
  - "scoped-app"
  - "url"
---

Illustrative: scope `x_12345_app`, workspace path `app-admin` is at `/x/12345/app-admin/home`, and sub-routes take the same prefix (`/x/12345/app-admin/record/<table>/<sys_id>`). The reliable way to get the real URL is to open the workspace from the Workspaces menu in the header and read the address bar. Grep for `/now/<path>` after adding any link.

Route ACLs follow the prefix: ServiceNow's own scoped Notification Dashboard ships `ux_route` ACLs named both `x.<vendor>.<path>.*` and `now.<path>.*`.

The wrong prefix cost hours and three wrong diagnoses (route ACL, duplicate page registry, missing role) on a PDI in Sep 2026, because every route 404s identically.
