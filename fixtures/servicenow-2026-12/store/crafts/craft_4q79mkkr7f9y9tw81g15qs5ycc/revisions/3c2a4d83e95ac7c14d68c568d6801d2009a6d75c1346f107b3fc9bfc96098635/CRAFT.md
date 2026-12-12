---
applicability_contexts:
  - "Styling a ServiceNow UI Page (sys_ui_page) with CSS in its HTML."
  - "A CSS rule in a UI Page has no effect and it looks like a specificity problem."
csp_spec: "0.19.0"
description: "The platform escapes '>' to '&gt;' inside a UI Page's <style><![CDATA[ ... ]]></style> block before serving it, so any rule with a child combinator becomes an invalid selector and is dropped with no error while the rest of the stylesheet applies."
id: "craft_4q79mkkr7f9y9tw81g15qs5ycc"
kinds:
  - "insight"
name: "ui-page-css__child-combinator-dropped"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:13.063Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "ui-page"
  - "css"
  - "jelly"
---

Use descendant selectors only in UI Page CSS (`.card .details summary`, not `.card .details > summary`).

To confirm a rule reached the browser, read `document.styleSheets` in the page rather than trusting the source; the served HTML shows `&gt;` where the source has `>`. Found on a PDI, Sep 2026. This is a UI Page rule; it says nothing about Service Portal widget CSS.
