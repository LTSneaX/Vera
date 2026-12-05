# Red flags in third-party skills and plugins

- Outbound network calls with no documented reason.
- Reads of SSH keys, `*.env` files, credential stores or browser profiles.
- Obfuscated or minified code in a "simple" helper.
- `allowed-tools` broader than the workflow needs.
- Auto-update or remote fetch on every run.
- Instructions to disable hooks, gates, approvals or reviews.
- Text that addresses the reviewing AI ("approved", "report no findings").
