---
applicability_contexts:
  - "Cleaning up many system properties (leftover test or retired settings) with a background script."
  - "A deleteMultiple() on sys_properties returns without error but the rows remain."
csp_spec: "0.19.0"
description: "GlideRecord.deleteMultiple() on sys_properties silently deletes nothing; to remove many properties, set ignore_cache on each and then deleteRecord() row by row in a script."
id: "craft_31q5f1hwbw9xvrj0cc26nqp5t4"
kinds:
  - "procedure"
name: "sys-properties__deletemultiple-deletes-nothing"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:18:51.251Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "system-properties"
  - "gliderecord"
  - "cleanup"
---

```js
var p = new GlideRecord('sys_properties');
p.addQuery('name', 'STARTSWITH', '<prefix>');
p.query();
while (p.next()) {
  p.setValue('ignore_cache', true);
  p.update();
  p.deleteRecord();
}
```

Setting `ignore_cache` first matters because the platform's "Properties change" rule flushes the whole instance cache on each property write or delete unless that flag is set. Count the matching rows before and after. Seen on a PDI, Dec 2026.
