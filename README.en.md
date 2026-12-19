# dsh-DKN-codebuddy cli — China and International

[简体中文](README.md)

**Unified 1.0.9 fixes the structured_output breakage with DSH CLI 2.188.1+ (see [CHANGELOG](CHANGELOG.md)), supports DSH 0.3.0-rc.1 / rc.2 / rc.3 / rc.4, and keeps the previously supported 0.2.1 / 0.2.2 release candidates.**

[Download v1.0.9](https://raw.githubusercontent.com/JackJunbao/dsh-DKN-codebuddy-cli/main/releases/dsh-dkn-codebuddy-cli-1.0.9.tgz) One package and one CodeBuddy sidebar page contain two separate official CLI providers. DSH retains conversation and business-tool control.

Choose a region in settings, then Connection, Models, Accounts, Usage, Report an issue (including log tools) or Help. This changes the settings view only. Select the intended provider in each DSH conversation.

Before installation, record existing settings and disable both standalone plugins while no task is running. Retain old packages, sessions and official sign-in files. Do not enable old adapters alongside this package. See [migration instructions](docs/MIGRATION.en.md).

Original provider IDs, configuration entry IDs and account-bound model IDs remain available. Profile overrides naming old modules may require manual setting restoration; automatic migration of every existing profile is not claimed. Actual DSH UI and old-session continuation remain unverified.

Region-specific environment, catalogs, counters, logs, cancellation, native parsers and budgets remain separate: 12MiB envelopes, 20MiB China final input and 24MiB International image-stream input. No automatic region/account fallback is added. Shared invocation, lexical-envelope and usage helpers are pure common modules; region-sensitive processing remains separate.

Default CLI mode preserves official sign-in storage; separate config directories alone do not establish credential isolation. Use isolated-account environments where needed (Windows official npm/Node CLI 2.174.0 / 2.177.0 only). Real multi-account refresh and billing attribution still need acceptance testing.

## Compatibility notes

- DSH CLI 2.188.1 and newer require plugin 1.0.6 or later; older plugin releases fail structured_output entirely on these CLIs (the call reports no native structured_output).
- Do not overwrite this patch with the upstream npm package until the upstream CLI fixes envelope unwrapping.

237 automated checks and synthetic headless UI checks passed. No real official model call, actual DSH business tool or private-session replay was performed. Merging does not resolve unknown incidents, improve connectivity or grant model/credit permissions. This independent adapter provides no relay server, shared accounts or credit resale.

Release 1.0.6 was additionally accepted on a real desktop: DSH 0.2.2-rc.5 + CLI 2.190.0 + hy4-flash (free), with structured_output restored (see the [CHANGELOG](CHANGELOG.md)).

Settings now includes **Report an issue**: provide reproduction steps and context screenshots, review the evidence and download a ZIP. Join QQ group **1095591284** and contact the group owner privately. Nothing is uploaded automatically. See the [reporting guide](docs/ISSUE_REPORT.en.md). User descriptions, automatic facts and evidence gaps are separated; the bundle does not guarantee a root cause.
