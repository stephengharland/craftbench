---
applicability_contexts:
  - "Verifying a portal widget's server-side behaviour for a non-admin user from a script or CI job."
  - "Testing what c.server.get or an input.action round trip returns for a specific user."
csp_spec: "0.19.0"
description: "To check what a Service Portal widget's server script returns for a given user without a browser, sign in as admin, impersonate over REST, re-read g_ck from a portal page, then POST the widget input to /api/now/sp/widget/<widget sys_id>; result.data is what the page receives."
id: "craft_0f7dvwad3e9mdvqn3mwahq46je"
kinds:
  - "procedure"
name: "service-portal__call-widget-server-as-another-user"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:09.522Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "service-portal"
  - "widget"
  - "impersonation"
  - "rest"
---

1. Sign in as admin with a form login and read `g_ck` (see the session-login pattern for instances that refuse basic auth).
2. `POST /api/now/ui/impersonate/<user sys_id>` with `X-UserToken` (201, `impersonatedUser` in the reply).
3. `GET /sp?id=<page>` and re-read `g_ck = '...'` from the page: the token changes.
4. `POST /api/now/sp/widget/<widget sys_id>?id=<page>` with the widget's `input` as the JSON body, exactly what `c.server.get` sends. Read `result.data`.

Use a cookie jar of its own so a browser session keeps its user. Two runners signing in at the same moment can fail; stagger sign-ins by about ten seconds. Worked on a PDI, Oct 2026.
