---
applicability_contexts:
  - "A scoped script include call fails with 'is not defined' from another scope."
description: "A scoped script include must be marked accessible from all application scopes before a caller in another scope can instantiate it; the error is a bare 'X is not defined'."
kinds:
  - "insight"
name: "script-include__cross-scope-access-from-all-scopes"
tags:
  - "servicenow"
  - "script-include"
  - "scope"
---

Found while building {{PROJECT}} (scope {{SCOPE}}) on {{HOST}}, 14 Sep 2026.

Reproduce: from a background script in global run `new {{SCOPE}}.AccessHelper()`; it throws `{{SCOPE}}.AccessHelper is not defined` even though the record exists.

Fix: set Accessible from = All application scopes on the script include, then reinstall with
`cd {{HOME}}/{{PROJECT}}/app && npx now-sdk install --auth {{INSTANCE}}`.

To check the record over REST I used:
`curl -H "X-UserToken: {{TOKEN}}" -u admin:{{PASSWORD}} https://{{HOST}}/api/now/table/sys_script_include?sysparm_query=api_name={{SCOPE}}.AccessHelper`

Ask {{EMAIL}} if the vendor key step fails.
