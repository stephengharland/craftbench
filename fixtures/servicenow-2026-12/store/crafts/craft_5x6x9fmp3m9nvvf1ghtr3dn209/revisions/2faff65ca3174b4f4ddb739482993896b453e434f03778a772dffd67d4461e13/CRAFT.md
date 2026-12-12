---
applicability_contexts:
  - "A jsn command that POSTs to a ServiceNow API other than the Table API fails with HTTP 401 while table reads with the same profile work."
  - "Debugging intermittent authentication failures from jsn against a busy or flaky instance."
csp_spec: "0.19.0"
description: "The jsn CLI sends POSTs to non-table APIs (/api/sn_cicd and others) with UI-session cookies plus X-UserToken, not Basic; when the instance's login answers without a user token, the POST gets a transient 'Authentication rejected ... (HTTP 401)' even with good credentials. Check nothing was queued and retry once."
id: "craft_5x6x9fmp3m9nvvf1ghtr3dn209"
kinds:
  - "procedure"
name: "jsn-cli__transient-401-on-non-table-post"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:49.790Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "jsn"
  - "rest"
  - "authentication"
  - "sn_cicd"
---

Only `/api/now/table/`, `stats`, `v1/batch` and `import` go out as stateless REST (`STATELESS_REST_PREFIXES` in `cli/src/sdk.js`, as of Nov 2026); everything else uses an `angular.do` session login. When that login returned cookies but no `x-usertoken-response`, the next POST got 401; the same credentials worked over plain Basic, and the next fresh sessions got the token. The instance was giving intermittent load balancer 500s at the time.

Do not chase the credentials. To check auth on the session path without side effects, POST to `/api/sn_cicd/plugin/com.example.no_such_plugin/activate`: a 404 "Plugin ID is not valid" means authentication worked.
