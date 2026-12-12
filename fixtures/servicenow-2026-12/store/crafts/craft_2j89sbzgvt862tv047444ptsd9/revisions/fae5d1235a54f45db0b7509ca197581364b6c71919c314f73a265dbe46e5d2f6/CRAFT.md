---
applicability_contexts:
  - "Creating a business rule through the Table API, a script or a CLI rather than the form."
  - "A business rule written with the onBefore(current, previous) or onAfter template does nothing."
  - "Auditing business rules for scripts that never execute."
csp_spec: "0.19.0"
description: "A business rule script that only declares a function (onBefore, onAfter, executeRule or any name) never runs it unless sys_script.execute_function is true, which defaults to false; with the flag on, only the function matching the rule's when runs."
id: "craft_2j89sbzgvt862tv047444ptsd9"
kinds:
  - "insight"
name: "business-rule__execute-function-flag-gates-functions"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:46.937Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "business-rule"
  - "sys_script"
---

Set `execute_function=true` when the script is a function declaration, or write the script as top-level statements. Proven on a PDI, Dec 2026: 207 of 218 shipped rules with such a function have the flag on.

Also seen when writing rules by API: `advanced=false` sent together with a script is stored as true.
