---
applicability_contexts:
  - "Scripting ServiceNow Table API writes, background scripts or GlideAjax calls with curl when basic auth is refused."
  - "A ServiceNow REST call gets 401 with WWW-Authenticate Basic although the credential works in the UI."
csp_spec: "0.19.0"
description: "When an instance answers 401 'User is not authenticated / Required to provide Auth information' to correct basic-auth credentials while the same user can log in through /login.do, script REST like a browser: form login, scrape g_ck, send the cookie jar plus X-UserToken on every call."
id: "craft_53z937kq0s8ppa5hmhpm2drpwj"
kinds:
  - "procedure"
name: "instance-rest__session-login-when-basic-auth-refused"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:08.807Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "rest"
  - "authentication"
  - "curl"
  - "pdi"
---

1. `GET /login.do` into a cookie jar (cookies and `sysparm_ck`).
2. `POST /login.do` with `user_name`, `user_password`, `sys_action=sysverb_login`.
3. `GET /incident_list.do` and scrape `var g_ck = '...'`.
4. Every call: `curl -b <jar> -H "X-UserToken: $g_ck" ...`. The cookie alone is not enough.

The same session drives `/sys.scripts.do` (background scripts; add `sys_scope=<scope sys_id>` to run in an app scope) and scoped GlideAjax through `/xmlhttp.do` with `sysparm_processor`, `sysparm_scope` and `sysparm_name`. The user supplies the password through their own credential store; never hard-code it.

Do not re-diagnose this 401 as a stale password when a form login with the same credential succeeds (verified on a PDI, Sep 2026).
