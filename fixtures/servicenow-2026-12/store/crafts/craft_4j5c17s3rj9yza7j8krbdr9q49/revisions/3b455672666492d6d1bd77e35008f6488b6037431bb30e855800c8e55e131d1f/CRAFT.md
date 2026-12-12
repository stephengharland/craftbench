---
applicability_contexts:
  - "Designing a ServiceNow Store app with its own task-extended table and deciding whether that drives customer licensing."
  - "A review recommends moving a scoped table off task to avoid fulfiller licence cost."
csp_spec: "0.19.0"
description: "A scoped table a Store app ships, even one that extends task, worked by users holding a role the same app ships, is covered by the app's own subscription and does not consume the customer's fulfiller licences; re-parenting it off task for licensing is unnecessary."
id: "craft_4j5c17s3rj9yza7j8krbdr9q49"
kinds:
  - "insight"
name: "store-app-licensing__own-task-table-not-fulfiller"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:26.922Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "store-app"
  - "licensing"
  - "task"
  - "roles"
---

The licensing risks that remain:
- Roleless users working the app's tables: ship a scoped role and require it.
- Writes to the customer's licensed platform tables (incident, HR or CSM cases).
- Approvers on platform approvals: that licensing is the customer's; disclose it rather than gate on it.

Source: practitioner experience with several Store apps (Oct 2026), not a ServiceNow licensing document.
