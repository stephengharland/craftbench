---
applicability_contexts:
  - "Writing an encoded query or Table API filter on syslog level, flow execution state or another choice field."
  - "A filter on a ServiceNow choice field returns zero rows when matching rows clearly exist."
csp_spec: "0.19.0"
description: "Several platform fields store values unlike their labels, so a filter written from the docs' labels matches nothing: syslog.level is numeric (level=error finds no rows) and sys_flow_context.state has no RUNNING; read sys_choice for the stored values first."
id: "craft_5erz9bnd4c8cybyjw3ws2zp6zn"
kinds:
  - "insight"
name: "encoded-query__filter-on-stored-choice-values"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:47.661Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "encoded-query"
  - "sys_choice"
  - "syslog"
  - "flow-designer"
---

Stored values proven by read on a PDI (Nov to Dec 2026):

- `syslog.level`: -2 Trace, -1 Debug, 0 Information, 1 Warning, 2 Error, 3 Fatal.
- `sys_flow_context.state`: ERROR, CONTINUE_SYNC, CANCELLED, PRESUMED_INTERRUPTED, WAITING, IN_PROGRESS, PAUSED, COMPLETE, QUEUED, PAUSED_IN_DEBUG (label "Debugging").
- `sys_flow_context.run_time` is an integer of milliseconds (the docs never name the unit); its display value has thousands separators.

Check: query `sys_choice` with `name=<table>^element=<field>` and filter on `value`, not `label`.
