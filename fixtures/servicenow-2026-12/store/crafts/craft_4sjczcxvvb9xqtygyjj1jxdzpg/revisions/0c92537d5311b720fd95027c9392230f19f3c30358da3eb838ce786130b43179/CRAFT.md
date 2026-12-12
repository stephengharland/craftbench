---
applicability_contexts:
  - "Server code stamps a catalog variable value onto a requested item after checkout."
  - "Setting a hidden or read-only catalog variable from a script, or ordering an item through sn_sc.CartJS with such variables."
  - "An ATF fixture inserts an sc_req_item directly and then writes its variables."
csp_spec: "0.19.0"
description: "ritm.variables.<name> = v; ritm.update() stores nothing and raises no error when the RITM has no sc_item_option row for that variable, as with hidden or read-only variables (CartJS drops them silently) or an sc_req_item built without ordering; write sc_item_option plus sc_item_option_mtom instead."
id: "craft_4sjczcxvvb9xqtygyjj1jxdzpg"
kinds:
  - "procedure"
name: "ritm-variables__write-lost-without-value-row"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:16:10.941Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "service-catalog"
  - "sc_req_item"
  - "variables"
  - "cartjs"
---

A missing value row means the variable is not in the RITM's pool, so the assignment sets a plain property on the proxy and `update()` succeeds with nothing saved. Write the rows directly:

1. Find the question in `item_option_new`: an item variable carries `cat_item`; a variable-set variable carries `variable_set` (reach the set through `io_set_item.sc_cat_item`). Searching by `cat_item` alone misses every set variable.
2. Update the existing `sc_item_option` (`item_option_new`, `value`) or insert one, plus an `sc_item_option_mtom` row (`request_item`, `sc_item_option`).
3. Read it back through the join, not through `ritm.variables`.

From a scoped app, declare cross-scope create and write on those tables; undeclared, the write is only recorded as a requested privilege and silently does nothing. A write straight after `checkoutCart()` does not race the catalog flow, which starts after the checkout transaction commits. Verified on a PDI, Sep 2026.
