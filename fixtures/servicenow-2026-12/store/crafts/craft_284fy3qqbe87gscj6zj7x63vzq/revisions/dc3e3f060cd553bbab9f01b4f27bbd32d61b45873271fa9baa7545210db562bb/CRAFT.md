---
applicability_contexts:
  - "Building user-facing text with gs.getMessage where a numbered slot takes a count, duration or other computed number."
  - "A ServiceNow message or label shows a number with a trailing .0, such as 5.0 days."
  - "Reviewing server-side copy that passes a numeric variable to gs.getMessage."
csp_spec: "0.19.0"
description: "A JavaScript number in the slot array crosses into Java as a Double, so '{0} business days' prints '5.0 business days' (parseInt does not help); pass String(n) for every computed number."
id: "craft_284fy3qqbe87gscj6zj7x63vzq"
kinds:
  - "insight"
name: "gs-getmessage__number-slot-renders-as-float"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:40.395Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "glide"
  - "i18n"
  - "gs.getMessage"
---

```js
gs.getMessage('{0} business days', [String(days)]);   // not [days]
```

No build, lint or string check sees it: the call is a correct single `getMessage` with a slot. Only running it on an instance shows the decimal (found on a PDI, Sep 2026, in copy shown on a request form).

Find candidates, then check whether each identifier holds a number:

```bash
grep -rnE "getMessage\('[^']*\{0\}[^']*', \[[a-z_][A-Za-z0-9_.]*\]\)" <source dir>
```
