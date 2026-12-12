---
applicability_contexts:
  - "Adding a call such as current.operation() or current.update() to a business rule on a table with custom columns."
  - "A ServiceNow business rule that should refuse a record lets it through, or throws 'Cannot call property X in object [object GlideRecord]. It is not a function'."
  - "Naming a new column on a ServiceNow table."
csp_spec: "0.19.0"
description: "A column named like a GlideRecord method (operation, update, insert, query, next, canRead) makes current.<name> a GlideElement, so current.operation() throws 'is not a function'; in a before rule's abort helper the throw skipped setAbortAction and the record saved."
id: "craft_5f790akgyp931bnz86d5z4x6xh"
kinds:
  - "insight"
name: "gliderecord__column-name-shadows-method"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:46.425Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "gliderecord"
  - "business-rule"
---

Before calling a method on `current`, check the table's own columns for that name. Prefer what a column cannot shadow:

- `previous ? 'update' : 'insert'` in a before insert/update rule, instead of `current.operation()`.
- `current.getValue(f)`, `current.isNewRecord()`.

Quick scan of one rule against its table's columns:

```bash
grep -oE 'current\.[a-z_]+\(\)' <rule script>
grep -E '^\s+<name>: ' <table definition>
```

The build cannot see it, and the failure is silent in the wrong direction: a guard that throws does not refuse. Found by ATF on a PDI, Sep 2026.
