---
applicability_contexts:
  - "Installing a ServiceNow Fluent app with now-sdk install when the install takes more than about five minutes."
  - "now-sdk install prints a timeout and exits 1, or flows and custom actions sit in draft after an install."
csp_spec: "0.19.0"
description: "now-sdk install waits on a fixed 300 s timeout with no CLI or env override; past it the command prints 'The deployment request timed out waiting for a response' and exits 1 while the install carries on, and flow activation never runs, leaving flows draft. The hidden --async flag polls with no deadline."
id: "craft_7b5g658x0s9n5btr0xmxrgg2p6"
kinds:
  - "procedure"
name: "now-sdk-install__async-flag-avoids-300s-timeout"
provenance:
  -
    action: "created"
    at: "2026-12-11T23:14:53.684Z"
    by: "local/a5aba9e21c46"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "now-sdk"
  - "install"
  - "flow-designer"
---

```bash
now-sdk install --async    # hidden: absent from --help
```

It sends `sysparm_async_fluent_install=true`, gets the execution tracker back at once, polls it every second and prints `App install pending...`; post-install flow activation then runs. Proven Sep 2026: exit 0 and every flow active after a 373 s install. The timeout is `AbortSignal.timeout(options.timeoutMs ?? 300000)` in `@servicenow/sdk-api/dist/connector.js`.

Verify the outcome on the tracker, never the exit code or timestamps: `sys_execution_tracker` named `Zip Installation for <scope>`, state 0 pending, 1 running, 2 successful, 3 failed, 4 cancelled.

Edge cases:
- If the timeout prints with no `pending` line, the upload itself outran 300 s (seen Nov 2026 with an 11.7 MB package). Check `sys_upgrade_history` before retrying, then run with a `NODE_OPTIONS="--require <file>"` preload that wraps `AbortSignal.timeout` to raise 300000.
- To publish flows left draft by an interrupted install: `POST /api/now/wfa_fluent/activate_flows?sysparm_transaction_scope=<sys_app sys_id>` with `{flows: [...], actions: [...]}` of `{sys_id, active: "", state: ""}` objects (bare sys_ids are refused), actions published before flows.
