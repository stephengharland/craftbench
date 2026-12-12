---
applicability_contexts:
  - "Writing a business rule condition (Fluent filterCondition or the condition builder string) that should fire when a field changes."
  - "A ServiceNow business rule never fires and syslog shows 'Invalid query' with 'Unknown field null'."
csp_spec: "0.19.0"
description: "'<field>CHANGES' is not an encoded-query operator: a business rule filterCondition of 'stateCHANGES' logs 'Invalid query ... Unknown field null', evaluates closed and the rule never fires; the change operators are VALCHANGES, CHANGESFROM and CHANGESTO."
id: "craft_313dn576x4900s6aq9h0bwch5c"
kinds:
  - "insight"
name: "business-rule-filter__changes-is-not-an-operator"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:48.047Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "business-rule"
  - "encoded-query"
  - "fluent"
---

Write `<field>VALCHANGES^EQ` in the filter, or compare against `previous` in the script. Never `<field>CHANGES`.

ServiceNow's docs list the change operators only under "Operators available for email notifications" (operators reference page), which is why the bad form looks plausible. The dead `stateCHANGES` filter was caught by ATF finding expected audit rows missing (Aug 2026). That VALCHANGES evaluates inside a business rule filter was built but not yet confirmed on an instance when recorded, so prove it with a test that asserts the rule fired.
