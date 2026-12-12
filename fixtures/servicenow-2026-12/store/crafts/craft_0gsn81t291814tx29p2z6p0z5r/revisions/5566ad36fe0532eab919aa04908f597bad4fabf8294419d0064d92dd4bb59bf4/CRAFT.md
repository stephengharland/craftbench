---
applicability_contexts:
  - "Creating ServiceNow users for an integration, CI job or benchmark that calls REST APIs with basic auth."
  - "A new user's REST calls return 401 while an older account with the same roles works."
csp_spec: "0.19.0"
description: "A newly created user, even one holding admin, got 401 on basic-auth REST calls until granted the role snc_basic_auth_api_access; grant it, where the role exists, when creating integration or test users that call REST with basic auth."
id: "craft_0gsn81t291814tx29p2z6p0z5r"
kinds:
  - "procedure"
name: "rest-basic-auth__needs-snc-basic-auth-api-access"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:49.088Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "rest"
  - "basic-auth"
  - "roles"
  - "integration-user"
---

Seen on a PDI, Dec 2026, when six new admin users were created for parallel test runs. Grant the role only if it exists on the instance (check `sys_user_role` by name), then retry. A wrong password also gives 401, so check the role before suspecting the credential.
