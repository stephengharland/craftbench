---
applicability_contexts:
  - "Writing a Fluent ATF server-side script step that asserts XML or HTML escaping."
  - "An ATF step fails with 'Unterminated string constant' or \"Expected ',', got\" at a line that looks fine in source."
csp_spec: "0.19.0"
description: "now-sdk install carries ATF server step scripts to sys_atf_step through an XML payload that decodes entity sequences, so a literal &lt; &gt; &amp; &quot; or &apos; in the source reaches the instance as the raw character; &apos; and &quot; then end the string and the step fails with a TranspilationException at a misleading line."
id: "craft_5h0k923gtx8rsv2rhz37p995na"
kinds:
  - "insight"
name: "atf-step-script__xml-entities-decoded-on-install"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:22.540Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "atf"
  - "now-sdk"
  - "fluent"
  - "xml-escaping"
---

Build the entity at runtime so the sequence never appears in the file:

```js
var ent = function (name) { return '&' + name + ';'; };
assertEqual({ shouldbe: ent('apos'), value: esc(String.fromCharCode(39)) });
```

Raw `<`, `>`, `"` and a bare `&` are fine; only `&name;` sequences are decoded. Diagnose by diffing the stored script with the local file (the step's script lives in `sys_variable_value` with `document_key=<step sys_id>`), not by reading the error, whose line number wanders. Found Sep 2026.
