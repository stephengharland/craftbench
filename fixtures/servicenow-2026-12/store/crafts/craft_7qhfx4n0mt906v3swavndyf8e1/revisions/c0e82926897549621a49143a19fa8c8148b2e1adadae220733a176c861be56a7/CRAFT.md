---
applicability_contexts:
  - "Reading ServiceNow records with now-sdk query or another encoded-query reader and drawing a conclusion from the row count."
  - "A filtered query returns exactly 100 rows, or a requested column comes back empty for every row."
csp_spec: "0.19.0"
description: "now-sdk query -q with a field the table does not have drops the condition silently and returns the first 100 rows of the whole table, which reads as 100 matches; unknown -f fields are dropped silently too, so an empty column may not exist."
id: "craft_7qhfx4n0mt906v3swavndyf8e1"
kinds:
  - "insight"
name: "now-sdk-query__unknown-field-filter-is-dropped"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:51.056Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "now-sdk"
  - "encoded-query"
  - "debugging"
---

When a filtered query returns exactly the page limit (100, `hasMore` true), suspect the filter before the data. Dump one record with no `-f` to list the real column names, then re-query.

Examples hit while triaging ATF results (Sep 2026): `sys_atf_test_result` has no `test_suite_result` column (the suite run is `parent`), and `sys_atf_step.inputs` is not searchable with LIKE. Both returned a full, plausible page.

Server side behaves the same: `addEncodedQuery` drops an unknown-field term and matches every row, while `new GlideRecord(t).isValidEncodedQuery(q)` answers false for it, so validate a built query before trusting it.
