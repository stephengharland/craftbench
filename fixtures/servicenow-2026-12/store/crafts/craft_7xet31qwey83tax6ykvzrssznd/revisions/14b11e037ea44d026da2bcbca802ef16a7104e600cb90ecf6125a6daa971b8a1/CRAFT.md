---
applicability_contexts:
  - "Writing CSS for a Service Portal widget that will be placed in Employee Center or another portal."
  - "A portal widget looks uniformly cramped on the real page but fine in an offline preview."
csp_spec: "0.19.0"
description: "Employee Center (/esc) sets html { font-size: 10px }, so every rem in a Service Portal widget's CSS renders at 62.5% of its design size (1.9rem gives 19px, not 30px) while body stays 16px; size widget CSS in px."
id: "craft_7xet31qwey83tax6ykvzrssznd"
kinds:
  - "insight"
name: "employee-center__root-font-10px-breaks-rem"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:17:24.122Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "service-portal"
  - "employee-center"
  - "css"
---

A widget cannot know the root font size of the portal it lands in, so px is the only unit that means the same everywhere. `em` is worse: spacing compounds against each element's own font size. Keep `1em` only for icon sizing inside a styled element, where compounding is wanted.

Check on the real page: `getComputedStyle(document.documentElement).fontSize` read `"10px"` on a PDI (Aug 2026), while a preview harness with a 16px root looked perfect.
