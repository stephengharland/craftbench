---
applicability_contexts:
  - "A ServiceNow Fluent app ships data rows with Record() on a table that does not extend sys_metadata, such as sys_ui_related_list_entry or the app's own data tables."
  - "A change to a shipped row installs cleanly but the instance keeps the old values."
  - "Retiring a shipped data row from source and expecting the install to remove it."
csp_spec: "0.19.0"
description: "A plain now-sdk install never updates or deletes an existing row on a table that does not extend sys_metadata: sys_upgrade_history_log records disposition 9 'Skipping because coalesced record already exists with a different scope' and the install still reports success."
id: "craft_5fzvnwkhhe8kz928tx05t8e00j"
kinds:
  - "insight"
name: "now-sdk-install__non-metadata-rows-never-update"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:52.406Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "now-sdk"
  - "install"
  - "sys_metadata"
---

The installer compares the existing row's scope with the package's, and these tables have no `sys_scope` column, so nothing matches. New rows insert (disposition 1); a reinstall inserts them all, and the next plain install skips them again. Evidence from one full install on a PDI (Oct 2026): all 96 tables that extend sys_metadata inserted or updated; all 6 that do not were skipped.

After any install that changes such rows, list what was skipped:

```
sys_upgrade_history_log: upgrade_history=<install sys_id>^disposition=9   (fields: file_name)
```

then apply those files by hand, or carry the row through a `sys_metadata_link` record (it extends sys_metadata). A trial on a PDI showed links carry inserts and changes on an SDK install; Store upgrades and retiring a row through a link were not tested. `List()` writes `sys_ui_list` as one composite record, which does update.
