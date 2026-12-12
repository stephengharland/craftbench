---
applicability_contexts:
  - "Writing a date or datetime comparison in a ServiceNow encoded query, list filter or Table API sysparm_query."
  - "A date-bounded count is short by a day, or a 'due now' filter is off by the user's UTC offset."
csp_spec: "0.19.0"
description: "In an encoded query a zone-less date or datetime literal is compared as UTC, so sys_created_on<=2026-12-05 means UTC midnight and leaves out the whole 5th, and javascript:gs.nowDateTime() is the user's display time read as UTC; use an explicit end-of-day bound and javascript:gs.nowNoTZ() for now."
id: "craft_1xmxyrd9m68rwsszx3kcrjj7dh"
kinds:
  - "insight"
name: "encoded-query__date-literals-compare-as-utc"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:48.377Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "encoded-query"
  - "dates"
  - "timezone"
---

Proven on a PDI, Dec 2026:
- `sys_created_on<=2026-12-05` counted 35,999 rows against 36,677 for `<=2026-12-05 23:59:59`.
- `state=ready^process_on<=javascript:gs.nowDateTime()` gave 0 rows and `javascript:gs.nowNoTZ()` gave 24, for a user on US Pacific time (8 hours off).
- The `ON` operator and `gs.dateGenerate` do use the user's zone, so do not mix them with raw literals in one comparison without converting.
