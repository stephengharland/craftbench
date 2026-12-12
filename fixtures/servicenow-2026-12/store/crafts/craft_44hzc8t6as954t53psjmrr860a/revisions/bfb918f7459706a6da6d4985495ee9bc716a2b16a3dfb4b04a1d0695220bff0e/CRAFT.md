---
applicability_contexts:
  - "Writing a ServiceNow filter, report, dashboard data source or encoded query with RELATIVEGT, RELATIVELT, RELATIVEGE or RELATIVELE."
  - "A dashboard trend or filtered list shows 'No data available' while other widgets count the same rows."
csp_spec: "0.19.0"
description: "An encoded query RELATIVE operator reads only minute, hour, dayofweek, month and year; @week@, @day@ and @quarter@ match no rows with no error and the filter is not dropped. Count days with @dayofweek@ (12 weeks = RELATIVEGT@dayofweek@ago@84)."
id: "craft_44hzc8t6as954t53psjmrr860a"
kinds:
  - "insight"
name: "encoded-query__relative-week-day-quarter-match-nothing"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:55.859Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "encoded-query"
  - "dashboard"
  - "dates"
---

Proven on a PDI with queries on a scoped table (Nov 2026): `@dayofweek@ago@84`, `@hour@`, `@minute@`, `@month@` and `@year@` match rows; `@ahead@` and `@ago@0` work.

The build and any offline data-model test cannot see it; only the instance can. Add a static check that refuses `@week@`, `@day@` and `@quarter@` in shipped filters and dashboard sources.
