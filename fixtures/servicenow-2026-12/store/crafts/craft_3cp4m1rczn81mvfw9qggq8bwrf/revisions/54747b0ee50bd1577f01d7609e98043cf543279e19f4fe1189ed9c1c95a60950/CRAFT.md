---
applicability_contexts:
  - "Writing a javascript: reference qualifier on a catalog variable that calls a Script Include in a scoped app."
  - "A catalog picker in Employee Center or Service Portal lists every record instead of the filtered set."
csp_spec: "0.19.0"
description: "A catalog variable reference qualifier that calls a scoped Script Include accessible from 'this application scope only' throws 'Illegal access to package_private script include ... caller not in scope', and Employee Center then shows the unfiltered reference list with no message."
id: "craft_3cp4m1rczn81mvfw9qggq8bwrf"
kinds:
  - "insight"
name: "catalog-reference-qualifier__needs-public-script-include"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:10.233Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "service-catalog"
  - "reference-qualifier"
  - "script-include"
  - "scoped-app"
---

The platform evaluates catalog variable qualifiers outside the app scope. Make the include accessible from all application scopes (Fluent: `accessibleFrom: 'public'`) and have its qualifier methods return only encoded-query strings.

When a picker shows too much, first search syslog for `Illegal access to package_private` (source `com.glide.ui.ServletErrorListener`). It is not that the portal ignores qualifiers on that variable type: a RequestedFor variable honoured its qualifier once the include was reachable (verified on a PDI, Sep 2026).
