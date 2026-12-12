---
applicability_contexts:
  - "Restricting a UI Page in a scoped ServiceNow app to a role."
  - "Preparing a scoped app for Store certification or a security review of its UI Pages."
csp_spec: "0.19.0"
description: "The platform looks up a ui_page ACL by the page's endpoint minus .do, so a scoped page's ACL must be named <scope>_<page>; an ACL with any other name matches nothing and the global '*' ui_page read ACL lets every internal user open the page."
id: "craft_1ndvgh9ndn8w0v0tnren7krnn9"
kinds:
  - "insight"
name: "ui-page-acl__name-must-match-endpoint"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:12.360Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "ui-page"
  - "acl"
  - "security"
  - "store-certification"
---

Every ServiceNow-shipped scoped page follows it: page `guided_setup` in `sn_studio_commons` has ACL `sn_studio_commons_guided_setup`. ServiceNow's own certification guidance says to "add ACLs with roles on the endpoint URI (without .do)", and lists it among the checks apps most often fail. Found by comparing all 38 scoped ui_page ACLs on a PDI with their pages (Sep 2026).

Prove one by opening the page as a user without the role. ATF runs as an admin and cannot see a refusal.
