---
applicability_contexts:
  - "An ATF test should clear leftover fixture records from a previous failed run before it starts."
  - "Fixture records from ATF tests accumulate on an instance despite rollback."
csp_spec: "0.19.0"
description: "ATF rolls back every insert, update and delete a test makes, so a sweep at the start of a test that deletes leftovers from earlier runs puts them all back when the test ends; leftovers come from writes on other threads (events, queue jobs, flows), which are outside the test's rollback."
id: "craft_0z5g12y09g9vht3kcrdv5g8m9c"
kinds:
  - "procedure"
name: "atf__rollback-restores-in-test-cleanup"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:21.821Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "atf"
  - "test-fixtures"
  - "rollback"
---

Clean up from a background script or another step run outside ATF, never inside the test. Inside the test, fail fast and name any leftover (for example by a fixture name prefix) so someone runs the cleanup.

Only the tables on ServiceNow's "Tables excluded from rollback after running an automated test" page keep a test's writes. Found in Oct 2026 when a platform review caught that an in-test purge was rolled back.
