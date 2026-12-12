---
applicability_contexts:
  - "Resolving a merge conflict in a ServiceNow Fluent app's src/fluent/generated/keys.ts."
  - "Before installing or merging a branch whose keys.ts diff is thousands of lines."
  - "A catalog item shows duplicated variables or a scoped app has twice the expected Script Includes after an install."
csp_spec: "0.19.0"
description: "Regenerating a Fluent app's generated keys.ts against a local or merged tree re-mints nearly every sys_id, so installing the branch writes a second full copy of the app (duplicate includes, variables, tests) and the wrong copy can win name resolution; compare id overlap with main first."
id: "craft_53x956q9er97dbwzj8r1k48ry3"
kinds:
  - "procedure"
name: "fluent-keys-ts__regeneration-forks-installed-app"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:54.870Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "fluent"
  - "now-sdk"
  - "keys.ts"
  - "git"
---

Check the branch shares main's ids before it touches an instance:

```bash
git show origin/main:<app>/src/fluent/generated/keys.ts | grep -oE "id: '[0-9a-f]{32}'" | sort -u > main.txt
git show "origin/<branch>:<app>/src/fluent/generated/keys.ts" | grep -oE "id: '[0-9a-f]{32}'" | sort -u > branch.txt
comm -12 main.txt branch.txt | wc -l   # expect nearly all of main's ids
```

A near-empty intersection (observed Sep 2026: 66 shared of main's 3,008, giving 71 Script Includes where there should be 41) means rebase and let the build add only the branch's own keys. When two branches each add records, resolve keys.ts as the union of both id sets with main's ids untouched, never by regeneration and never with `git merge-file --union`, which can break brace balance silently. An install never deletes rows of another id space, so a fork already installed stays on the instance until removed by hand or by a reinstall.
