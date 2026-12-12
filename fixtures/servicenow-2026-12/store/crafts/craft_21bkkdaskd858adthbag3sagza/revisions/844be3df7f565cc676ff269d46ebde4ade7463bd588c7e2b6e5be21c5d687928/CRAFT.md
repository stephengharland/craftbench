---
applicability_contexts:
  - "Writing setup docs, product copy or a design that says who can grant a scoped app's admin role."
  - "Planning admin access for a scoped app that has Application administration enabled."
csp_spec: "0.19.0"
description: "With Application administration switched on for a scoped app, a security_admin cannot grant itself or anyone else that app's admin role; never write that a security_admin can always grant it."
id: "craft_21bkkdaskd858adthbag3sagza"
kinds:
  - "note"
name: "application-administration__security-admin-cannot-grant-admin"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:25.937Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "scoped-app"
  - "roles"
  - "application-administration"
  - "security_admin"
---

Source: an experienced ServiceNow practitioner's account (Oct 2026), also reported from an enterprise deployment. It was not re-checked against the docs or on a personal developer instance, so treat it as field experience. Name in the docs the role that can actually make the grant rather than relying on security_admin.
