---
applicability_contexts:
  - "Removing hundreds of thousands or millions of seeded test records (CIs, users, task rows) from a ServiceNow PDI or sub-production instance."
  - "A delete script over a large table runs at a few rows a second."
csp_spec: "0.19.0"
description: "Bulk-deleting test rows with GlideRecord crawls because every row runs reference cleanup (25 CIs a second across four lanes); a Table Cleaner (sys_auto_flush) rule with cascade delete off and a condition matching only the test rows removed 5.6M CIs at about 710 a second."
id: "craft_7x0why4m3w874r31cv3aa1qhzf"
kinds:
  - "procedure"
name: "table-cleaner__bulk-delete-test-data"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:46.239Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "table-cleaner"
  - "sys_auto_flush"
  - "bulk-delete"
  - "cmdb"
  - "test-data"
---

1. Validate the condition first: `isValidEncodedQuery` true, and its count equals the test rows and is below the table total. An invalid term is dropped and the rule would match every row.
2. Insert the `sys_auto_flush` rule with cascade delete off.
3. Wait: the DMTableCleaner job has one consumer thread, started by the DMScheduler-Hourly trigger at :58 past each hour (the "Table Cleaner" sys_trigger is the disabled legacy one). A run keeps the thread until its chunks finish (5.6M CIs took 2 h 5 m), so rules run one after another.
4. Delete the rules once the rows are gone.

Edge cases: `sys_user` deletes iteratively (about one a second) and hogs the thread, so give users their own rule after the big table. Turning a rule off does not stop its run; set its `sys_dm_chunk` rows in state `ready` to `cancelled`. Measured on a PDI, Oct 2026 (cmdb_ci has 916 reference columns pointing at it, about 190 SQL a CI under GlideRecord).
