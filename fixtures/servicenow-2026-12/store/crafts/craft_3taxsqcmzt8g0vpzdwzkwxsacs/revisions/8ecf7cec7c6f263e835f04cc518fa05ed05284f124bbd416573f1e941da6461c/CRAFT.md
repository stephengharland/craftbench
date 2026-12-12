---
applicability_contexts:
  - "Adding a form button to a record in a configurable workspace (Service Operations Workspace or an app's own workspace)."
  - "A UI action marked for workspace does not appear on the workspace form."
  - "A workspace button should open a UI Page or another URL."
csp_spec: "0.19.0"
description: "A configurable workspace draws a UI action's button only from a sys_ux_form_action (action_type ui_action) plus its sys_ux_form_action_layout_item (item_type action); isConfigurableWorkspace and showFormButtonV2 on the UI action alone show nothing."
id: "craft_3taxsqcmzt8g0vpzdwzkwxsacs"
kinds:
  - "procedure"
name: "workspace-ui-action__needs-form-action-pair"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:14.482Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "workspace"
  - "ui-action"
  - "fluent"
---

For each workspace UI action, ship both records: `sys_ux_form_action` pointing at the UI action and a `sys_ux_form_action_layout_item` placing it. Proven on a PDI, Oct 2026.

The workspace runs a server action's script but drops `action.setRedirectURL` to a UI Page. A button that opens a page is a client action whose `clientScriptV2` calls `open(url, '_blank')`.

Worth a source check: fail the build for a workspace UI action without its pair, or a workspace server action that redirects anywhere but `current`.
