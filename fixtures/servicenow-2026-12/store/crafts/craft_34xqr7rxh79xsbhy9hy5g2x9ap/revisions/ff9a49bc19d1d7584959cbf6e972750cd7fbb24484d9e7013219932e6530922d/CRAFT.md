---
applicability_contexts:
  - "Several scripts, agents or test runs use the same ServiceNow user (often admin) at the same time and one of them switches update set or application."
  - "Updates appear in an update set nobody working in it wrote."
csp_spec: "0.19.0"
description: "A user's current update set and application are persisted preferences shared by every session signed in as that user, so one script or agent switching them captures concurrent sessions' writes into its set and breaks their update-set checks."
id: "craft_34xqr7rxh79xsbhy9hy5g2x9ap"
kinds:
  - "procedure"
name: "update-set-selection__shared-by-sessions-of-one-user"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:50.510Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "update-sets"
  - "concurrency"
  - "testing"
---

Before changing a shared user's selection, check no other session is working as that user; restore the selection straight after; then count `sys_update_xml` rows in your throwaway sets that you did not write. Seen Nov 2026: a set left current for nine minutes captured 107 updates from other runs. Giving each concurrent runner its own user and update set avoids it.

Related capture behaviour seen on the same PDI:
- Table API inserts of `sys_update_set` always land in global.
- A global background script that writes a Store app's file is captured in the user's selected update set, not the app's.
- Selecting a Store app's scope inside one session left the persisted current application at global, so guards that read the persisted value still saw global.
