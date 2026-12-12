---
applicability_contexts:
  - "Verifying that a ServiceNow CLI or integration refuses a write (read-only profile, missing flag, guard check)."
  - "Briefing a sub-agent or sub-session to test a change against a live instance."
  - "Copying a wrapper or shim script that selects which build of a tool runs."
csp_spec: "0.19.0"
description: "An agent proving that a CLI guard refuses a write ran the write command against a live shared instance through a copied wrapper that still pointed at the unguarded build, and created three real records; prove refusals on a loopback server with requests counted, and keep live checks to reads."
id: "craft_4e9rvhb7m890psypcvh3rn99cq"
kinds:
  - "failure"
name: "live-instance__prove-refusals-on-loopback"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:51.989Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "testing"
  - "agents"
  - "safety"
---

- What happened (Dec 2026): the copied wrapper's `sed` missed a literal path, so it ran the main build, which lacked the guard under test. Three create commands each made a record in global, captured in a shared update set, with no approval.
- Root cause: the command under test is by definition the one whose guard may be missing, so running it live is a write whenever the guard is absent.
- Detection signal: the wrapper's first command should print which checkout and version it runs; any record named like the probe on the instance means a refusal test reached it.
- Governance: every build brief for a sub-agent says in words that live checks are reads only.
- Corrective: point the CLI at a local HTTP server that records requests and assert the write count is zero.
