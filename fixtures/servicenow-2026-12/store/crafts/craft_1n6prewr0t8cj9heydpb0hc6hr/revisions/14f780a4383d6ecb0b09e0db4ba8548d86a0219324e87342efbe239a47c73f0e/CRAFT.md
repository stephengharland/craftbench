---
applicability_contexts:
  - "Defining system properties for a scoped app (Fluent Property ignoreCache)."
  - "An ATF test, setup wizard or script that writes several system properties runs far slower than expected."
  - "A ServiceNow instance becomes slow for everyone while some job writes system properties."
csp_spec: "0.19.0"
description: "Every sys_properties insert, update or delete fires the 'Properties change' business rule, which runs gs.cacheFlush() on the whole instance unless the property's ignore_cache is true (1 to 11 s a write on a PDI, caches left cold); set ignore_cache on an app's properties."
id: "craft_1n6prewr0t8cj9heydpb0hc6hr"
kinds:
  - "insight"
name: "sys-properties__write-flushes-instance-cache"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:21.103Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "system-properties"
  - "cache"
  - "performance"
  - "atf"
---

Detection: count `Slow business rule 'Properties change'` lines in `sys_atf_test_result_step.output` before looking anywhere else. Measured Sep 2026: 116 property writes in 14 ATF tests spent 406 s in that rule; with `ignore_cache` set, one test went from 2 min 22 s to 35 s.

- A write is still visible to `gs.getProperty` at once: `GlidePropertiesDB.invalidate()` runs either way. The SDK guide's claim that ignoreCache forces a database read on every call did not match the evidence (the cache load reads every row; 400+ platform properties set the flag).
- Unchanged writes do not fire the rule, so restoring an unmoved value is free.
- Keep the flush only for a property that feeds something cached above `gs.getProperty` (user criteria, for example).
