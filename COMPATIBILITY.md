# Compatibility

These packages use DSH bundle and client contracts that are still evolving. They are not a promise of compatibility with every future DSH release.

## Verified baseline

| Item | Value |
| --- | --- |
| DSH package inspected locally | `@deepseek-ai/dsh@0.2.1-rc.5` |
| Verification date | 2026-10-31 |
| Runtime used for local inspection | `Bun 1.4.4` |
| Package manager | `bun@1.4.2` |

The 2026-10-31 row re-inspected the installed `0.2.1-rc.5` package and its live Host/Client inspection providers; the install checks in this paragraph were made against earlier baselines and keep their own dates. The published `0.1.1` theme and console packages were installed into both local profiles through npm; the web/headless package manifests and locks contain exact versions, the composed rows resolve to `@wha7ever/*`, and the live `settings.section` slot reports `mcp-servers` active. A newly created Agent is required to observe the Host tool registry after a live profile reload.

The source-only retirement on 2026-11-08 does not establish a newer live DSH compatibility baseline or change an installed profile. The tool versions in the table are historical verification records, not the current development requirement: development now uses Bun 1.4.4, and CI/publishing follow the latest stable Bun. The active packages are listed in [the README](README.md#active-packages).

## Contracts used by active packages

- `dsh.bundle.patch` loads a package-owned Cordis patch.
- `dsh.client.platform: web` exposes a browser half through the DSH client module loader.
- The theme uses the documented `--dsw-alias-*` token aliases and `ctx.theme.overrideTokens()`.
- The MCP console uses `loader.entries()`, `loader.update()`, the `tools` registry, and the authenticated Connection `/api` fetch channel.
- The MCP settings panel contributes to the additive `settings.section` slot with id `mcp-servers`.
- Gotify reads volatile settings and observes `user-questions/request`, `approval/request`, `agent/status`, and `agent/error`. Its browser settings page uses the authenticated Connection `/api` route and the additive `settings.section` slot.
- The r4 usage dashboard resolves its key with `ctx.credentials.resolve()`, stores a new one with `ctx.credentials.set()`, reads the documented r4 `/v1/cli/key`, `/v1/cli/usage`, and `/v1/cli/meta` endpoints from the Host, and answers the browser on the authenticated Connection `/api` fetch route. It contributes a `r4-usage` entry to the additive `shell.overlay` slot; the live `desktop` profile reports that occupant at order `10` on 2026-10-31, and `conversation.composer.dock` no longer lists it.

## Upgrade policy

Before changing the DSH version, copy the active profile files to a temporary backup, test the new DSH version in a separate `$DSH_HOME`, then update this file only after the package rows load and the settings page renders. Use exact npm versions for the active npm packages rather than `@latest` or another floating dist-tag.

`@wha7ever/dsh-r4-usage` is distributed from Git and declares no `engines` and no peer dependencies, so there is no package-level DSH version gate. A changed contract can still surface as an error inside its card; installation without a version gate is not a guarantee of runtime compatibility.

## Retired compatibility records

`@wha7ever/dsh-web-search-anysearch` and `@wha7ever/dsh-plugin-updates` were retired on 2026-11-08 and are no longer part of the workspace, CI, or publishing workflow. Their former compatibility matrices, source protocols, and live profile observations remain available in the [pre-retirement compatibility record](https://github.com/wha7ev9r/dsh-kit/blob/2a40f8915b069909f64776c70fba0d7016effdb0/COMPATIBILITY.md).

For the historical source snapshots and the distinction between retiring source and uninstalling a profile bundle, see [retired packages](README.md#retired-packages). No new compatibility claims are made for those packages.
