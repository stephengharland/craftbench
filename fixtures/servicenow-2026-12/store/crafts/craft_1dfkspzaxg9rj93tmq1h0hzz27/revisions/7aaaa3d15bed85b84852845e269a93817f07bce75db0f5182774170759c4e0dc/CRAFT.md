---
applicability_contexts:
  - "Running a ServiceNow background script (sys.scripts.do or Scripts - Background) in an application scope rather than global."
  - "A probe or load-test script needs both scoped table access and global-only tables or APIs."
csp_spec: "0.19.0"
description: "A background script run in an app scope cannot gs.print (use gs.warn or gs.info), cannot read syslog or write sys_alias or http_connection, and has gs.base64Encode but no GlideStringUtil.base64Encode; in global the reverse holds, and gs.base64Encode is undefined there and prints 'undefined' with no error."
id: "craft_1dfkspzaxg9rj93tmq1h0hzz27"
kinds:
  - "insight"
name: "background-script__scoped-vs-global-api-differences"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:25.084Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "background-script"
  - "scoped-app"
  - "global-scope"
---

| In the app scope | In global |
| --- | --- |
| `gs.print` refused; use `gs.warn` (shows past a warn-level log setting) | `gs.print` works |
| cannot read `syslog`; cannot write `sys_alias`, `http_connection` | can |
| `gs.base64Encode` works | `GlideStringUtil.base64Encode` works |
| reads and writes the app's tables | cannot read the app's tables (cross-scope policy) |

A step that needs both halves is two scripts, or one script run twice with a switch on `gs.getCurrentScopeName() === 'rhino.global'`. Encode any result with the running scope's own encoder. Seen on a PDI, Oct 2026.
