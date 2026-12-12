---
applicability_contexts:
  - "Server code makes a decision from a system property that an admin, wizard or test may have just changed."
  - "An ATF test writes a property and then exercises code that reads it, and fails intermittently as if the old value were in force."
csp_spec: "0.19.0"
description: "gs.getProperty answered a setting's pre-write value about a minute after another thread wrote the sys_properties record, while the record already held the new value; a setting that a decision depends on is read from its sys_properties record."
id: "craft_4y0e5wa5eh8b9acteyaqtqqz2y"
kinds:
  - "insight"
name: "gs-getproperty__stale-value-after-property-write"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:08.103Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "system-properties"
  - "cache"
  - "atf"
  - "flaky-test"
---

```js
function setting(name, fallback) {
  var p = new GlideRecord('sys_properties');
  return p.get('name', name) ? p.getValue('value') : fallback;
}
```

Memoise per unit of work if it is read often. Usually a write is visible to `gs.getProperty` at once; this was seen twice in eight runs of one ATF chain test on a PDI (Oct 2026). The mechanism was not proven (a racing cache reload is the guess).

How it was proven without an install: the deleted rows' last state from `sys_audit_delete` payloads, and `sys_audit` on sys_properties showing the record never went back. ATF rollback restores sys_properties rows wholesale, so the record's own dates say nothing.
