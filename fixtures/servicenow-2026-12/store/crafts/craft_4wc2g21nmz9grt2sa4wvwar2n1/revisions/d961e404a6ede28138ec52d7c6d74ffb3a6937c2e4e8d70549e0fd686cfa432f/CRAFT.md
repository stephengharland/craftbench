---
applicability_contexts:
  - "A client reads ServiceNow records by a long sys_idIN list or another long encoded query in a Table API GET."
  - "A Table API call fails with 414 Request-URI Too Large, or with 'Pagination not supported'."
csp_spec: "0.19.0"
description: "Table API GETs fail with '414 Request-URI Too Large' from ServiceNow's load balancer (server snow_adc) once the URL passes about 8 KB, which is about 229 sys_ids in a sys_idIN list; the docs give no URL limit and no POST form of the Table API."
id: "craft_4wc2g21nmz9grt2sa4wvwar2n1"
kinds:
  - "procedure"
name: "table-api__get-url-414-past-8kb"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:27.763Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "table-api"
  - "rest"
  - "batch-api"
  - "limits"
---

Measured on a PDI (Brazil family), Nov 2026: 229 ids worked (query 8,020 characters with commas as `%2C`), 230 failed (8,055).

Split the ids at about 200 a call. To keep one round trip, send the chunked GETs inside one Batch API POST (`/api/now/v1/batch`; 5 MB an item, 30 s a request, bodies come back base64, leftovers in `unserviced_requests`). Other POST routes from the docs, untested: GraphQL (`POST /api/now/graphql`), or your own Scripted REST POST that checks `isValidEncodedQuery` then calls `addUserEncodedQuery` (GlideRecordSecure does not enforce query ACLs by default).

A long query can also fail with "Pagination not supported"; the platform's own error says to set `sysparm_suppress_pagination_header=true`.
