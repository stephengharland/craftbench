---
applicability_contexts:
  - "Scoped server code adds a work note or comment to an sc_req_item, task or other platform record."
  - "A work note written from a scoped script or ATF step never appears on the record."
  - "Reading journal entries from a scoped app."
csp_spec: "0.19.0"
description: "From a scoped app, gr.setValue('work_notes', text); gr.update() on a platform record updates it and returns truthy but writes no journal entry; assigning the element (gr.work_notes = text) journals. sys_journal_field also returns zero rows to a scoped query."
id: "craft_1zyqtmzqf688zs1m6yxq8abecp"
kinds:
  - "insight"
name: "scoped-journal__setvalue-writes-no-journal-entry"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:20.379Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "scoped-app"
  - "journal"
  - "work-notes"
  - "gliderecord"
---

```js
gr.work_notes = text;               // journals
gr.update();
var last = gr.work_notes.getJournalEntry(1);   // read through the element, not sys_journal_field
```

Seen on `sc_req_item` from a scoped script on a PDI, Aug 2026. Silent at failure time: no error, `update()` truthy, the rest of the record saved.
