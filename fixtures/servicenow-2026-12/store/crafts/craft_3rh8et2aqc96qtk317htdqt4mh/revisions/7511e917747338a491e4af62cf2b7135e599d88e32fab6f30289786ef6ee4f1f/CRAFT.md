---
applicability_contexts:
  - "Reinstalling a scoped app on a PDI (uninstall then install) with now-sdk or Studio."
  - "now-sdk install fails with 'Unable to install third party application' after an uninstall, or after a reinstall that previously worked."
csp_spec: "0.19.0"
description: "A fresh install (after an uninstall, or on a new PDI) of a scoped app whose vendor prefix is not the instance's company code fails 'Unable to install third party application' unless the prefix is in sn_appauthor.all_company_keys; ServiceNow's daily vendor sync resets that property, so re-add it right before any uninstall-then-install."
id: "craft_3rh8et2aqc96qtk317htdqt4mh"
kinds:
  - "procedure"
name: "scoped-app-install__fresh-install-needs-vendor-key"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:23.263Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "now-sdk"
  - "install"
  - "pdi"
  - "vendor-prefix"
---

1. Read `sn_appauthor.all_company_keys` immediately before the uninstall.
2. If the app's vendor code is missing, append it to the list (a global background script is enough). Leave `glide.appcreator.company.code` alone.
3. Then uninstall and install.

An upsert over an already installed app does not need the key; only a fresh install checks it. The sync runs as user `system` and put the property back to the instance's own code alone on several days in Oct 2026 (around 05:30 and 17:50 UTC). A reinstall's own first install can succeed and every later install then fail, so check again after a reinstall.
