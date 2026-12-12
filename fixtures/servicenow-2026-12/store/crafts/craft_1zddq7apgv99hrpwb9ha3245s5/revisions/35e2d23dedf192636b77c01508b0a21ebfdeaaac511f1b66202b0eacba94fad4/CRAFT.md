---
applicability_contexts:
  - "Server-side code turns an ISO 8601 timestamp from an external system or REST payload into a GlideDateTime."
  - "Dates from an integration land at midnight UTC, or expiries fire early, on a ServiceNow instance."
  - "Writing a node mock of GlideDateTime for tests of date parsing."
csp_spec: "0.19.0"
description: "new GlideDateTime('2031-02-03T04:05:06Z') keeps only the date (00:00:00 UTC) with no error, because the constructor expects 'yyyy-MM-dd HH:mm:ss' in UTC; an unparseable string does not throw either, it only marks the object invalid."
id: "craft_1zddq7apgv99hrpwb9ha3245s5"
kinds:
  - "insight"
name: "glidedatetime__constructor-drops-iso-8601-time"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:45.035Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "glide"
  - "glidedatetime"
  - "iso-8601"
  - "integration"
---

Convert to the platform form before constructing, then check validity (illustrative, for `Z` timestamps; convert other offsets to UTC first):

```js
var gdt = new GlideDateTime(iso.replace('T', ' ').replace(/(\.\d+)?Z$/, ''));
if (!gdt.isValid()) throw new Error('Unreadable date ' + iso + ': ' + gdt.getErrorMsg());
```

Keep one helper for inbound and one for outbound (`yyyy-MM-ddTHH:mm:ssZ`); never send `toString()` to a system that expects ISO. Proven on a PDI by an ATF test, Sep 2026; the isValid behaviour was found in review, Oct 2026.

A node mock built on `Date.parse` reads ISO correctly and hides the bug. Make the mock keep only the date for ISO input and mark garbage invalid, as the platform does.
