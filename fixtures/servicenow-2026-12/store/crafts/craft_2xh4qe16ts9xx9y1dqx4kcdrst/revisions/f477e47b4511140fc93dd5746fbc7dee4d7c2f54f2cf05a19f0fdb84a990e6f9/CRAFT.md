---
applicability_contexts:
  - "Defining a new table in a ServiceNow Fluent (now-sdk) app and deciding how its ACLs are created."
  - "Checking ACL coverage of a scoped app before Store certification or a customer install."
  - "A scoped table has ACLs on the dev instance but none after a fresh install."
csp_spec: "0.19.0"
description: "Table({ createAccessControls: true }) only sets create_access_controls on sys_db_object; the platform writes the CRUD ACLs when that row is saved interactively, which an app install is not, so a clean install leaves the tables with no ACLs."
id: "craft_2xh4qe16ts9xx9y1dqx4kcdrst"
kinds:
  - "insight"
name: "fluent-table__createaccesscontrols-installs-no-acls"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:49.499Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "fluent"
  - "now-sdk"
  - "acl"
  - "security"
---

Declare every table's create, read, write and delete rules as `Acl()` records and leave `createAccessControls` off.

Check ACL coverage on the built package or on a clean install, never on a long-lived dev instance: there some unrelated tool or form save may already have triggered generation. Measured on a PDI, Sep 2026: two tables untouched since install had no ACL at all, and the rest had theirs only because a tool had rewritten their rows. ATF runs as an admin who passes the platform's `*` rules, so it cannot catch this.
