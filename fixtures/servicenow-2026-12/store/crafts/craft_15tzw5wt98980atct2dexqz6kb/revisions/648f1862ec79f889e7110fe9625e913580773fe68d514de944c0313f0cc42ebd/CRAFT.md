---
applicability_contexts:
  - "Editing the body of a ServiceNow email notification, or adding content to an existing platform notification such as Approval Request."
  - "A sent email does not contain text that the notification record visibly holds."
csp_spec: "0.19.0"
description: "When a notification (sysevent_email_action) names a sysevent_email_template that has any body, in message_html or message, the template's body is what goes out and the notification's own message_html is never read; only an empty template leaves the notification's body in play."
id: "craft_15tzw5wt98980atct2dexqz6kb"
kinds:
  - "insight"
name: "email-notification__template-body-overrides-own-body"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:11.651Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "notifications"
  - "email"
  - "template"
---

Resolve which record wins before writing either one. The platform's branded notifications all name one empty template ("Employee notification template"), which is why their own bodies send. It is not per field: a template whose body was only in `message` still overrode a notification with a non-empty `message_html`. Proven both ways on a PDI, Sep 2026.

To find which notification composed a sent email, read `sys_email.headers` for `X-ServiceNow-Source:Notification-<sys_id>`; `target_table` and `instance` name the record it was about. A check that reads both fields as one string will report wiring no recipient ever sees.
