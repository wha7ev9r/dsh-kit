# dsh-kit

`dsh-kit` is the public source repository for wha7ev9r's DeepSeek Harness (DSH) plugins and themes. It is intentionally separate from personal DSH configuration.

## Active packages

| Package | Plane | Purpose |
| --- | --- | --- |
| [`@wha7ever/dsh-firefly-theme`](packages/dsh-firefly-theme) | Client | Firefly-inspired light/dark token theme for the DSH Web UI. |
| [`@wha7ever/dsh-mcp-console`](packages/dsh-mcp-console) | Host + Client | A settings panel for inspecting and enabling/disabling MCP rows, plus the `mcp_status` and `mcp_toggle` model tools. |
| [`@wha7ever/dsh-gotify-notify`](packages/dsh-gotify-notify) | Host + Client | Gotify push alerts when the harness asks a question, waits for an approval, finishes a turn, or fails, with a settings page for the server, credential, priority, and triggers. |
| [`@wha7ever/dsh-r4-usage`](packages/dsh-r4-usage) | Host + Client | An r4 plan, spend-window, and key-limit dashboard as a collapsible right-edge drawer: progress bars, a seven-day charge chart, and the per-model split. |

All active packages are ordinary DSH bundles. Install the npm-distributed packages at an exact version that matches the [compatibility baseline](COMPATIBILITY.md):

```powershell
dsh plugin --profile web add @wha7ever/dsh-firefly-theme@0.1.2
dsh plugin --profile web add @wha7ever/dsh-mcp-console@0.1.1
dsh plugin --profile web add @wha7ever/dsh-gotify-notify@0.1.3

# The Host tools are useful in a headless profile too; the browser panel is not mounted there.
dsh plugin --profile headless add @wha7ever/dsh-mcp-console@0.1.1
```

The r4 usage dashboard is distributed from Git only (it is not published to npm), so install its subdirectory:

```powershell
dsh plugin --profile desktop add "github:wha7ev9r/dsh-kit#path:packages/dsh-r4-usage"
```

Re-run that command to move to a newer commit. The package declares no `engines` and no peer dependencies, so it has no package-level DSH version gate; runtime contracts still need verification after a host upgrade.

`dsh plugin` writes the selected bundles to the target profile's own manifest and manages its local dependencies; no copy or synchronization step is required. Each bundle owns its plugin row, so no duplicate row is needed in the personal patch.

## Retired packages

The following plugins were retired from this repository's active workspace on **2026-11-08**, because the maintainer now uses alternatives. Their source directories and their CI/publishing entries are removed from the local workspace. GitHub changes only when this cleanup is committed and pushed. No further releases or compatibility checks are planned here; [the lockfile](bun.lock) only carries the four active workspaces and their dependencies.

| Package | Last repository version | Historical source |
| --- | --- | --- |
| `@wha7ever/dsh-web-search-anysearch` | `0.2.0` | [AnySearch fork snapshot](https://github.com/wha7ev9r/dsh-kit/tree/2a40f8915b069909f64776c70fba0d7016effdb0/packages/dsh-web-search-anysearch) |
| `@wha7ever/dsh-plugin-updates` | `0.1.0` | [Update checker snapshot](https://github.com/wha7ev9r/dsh-kit/tree/2a40f8915b069909f64776c70fba0d7016effdb0/packages/dsh-plugin-updates) |

This is a **source-repository retirement only**. It does not uninstall or disable bundles in any DSH profile, modify replacement plugins, or deprecate/unpublish npm packages. Any npm versions already published are left untouched. The last repository version is not a claim that the same version was published to npm.

After this retirement is committed and pushed, old Git installation specs that follow the default branch will no longer resolve the retired package directories. For unsupported historical use, pin the pre-retirement commit rather than following `main`, for example:

```powershell
dsh plugin --profile web add "github:wha7ev9r/dsh-kit#2a40f8915b069909f64776c70fba0d7016effdb0&path:packages/dsh-plugin-updates"
```

A lockfile already pinned to that older commit retains its historical source. If you later migrate an installed AnySearch fork, first select a working replacement provider and remove any profile overrides selecting the old `anysearch` search/fetch provider. Merely disabling the old bundle can leave its provider selection dangling; see the [historical limitations](https://github.com/wha7ev9r/dsh-kit/blob/2a40f8915b069909f64776c70fba0d7016effdb0/packages/dsh-web-search-anysearch/README.md#compatibility-and-limitations).

## Configuration boundary

Keep all personal state in the active DSH home, not in this repository:

```text
$DSH_HOME/
├─ .env
├─ .credentials.yaml
├─ AGENTS.md
└─ profiles/
   ├─ web/
   │  ├─ package.json
   │  ├─ pnpm-lock.yaml
   │  └─ cordis.patch.yml
   └─ headless/
      ├─ package.json
      └─ cordis.patch.yml
```

Profile Cordis patches remain the live source for model routes, default model, UI preferences, and MCP server rows. The public packages contain only code, bundle metadata, icons, translations, and documentation. There is no `dsh-config` mirror and no two-folder sync.

## Local development

Install the workspace dependencies only when you intend to run the checks. Development uses the latest stable [Bun](https://bun.com), currently **1.4.4** as verified on 2026-11-08. The root manifest records that baseline; CI and publishing request `bun-version: latest` so they follow stable releases rather than canary builds.

```powershell
bun install --ignore-scripts
bun run check
bun run test:r4-usage
bun run --filter @wha7ever/dsh-gotify-notify test
bun run audit
```

`bun run audit` pins the official npm registry, so a mirror configured in `~/.npmrc` cannot hide advisories. The root dev dependency `@deepseek-ai/schemastery@3.18.4` exists only so the Gotify offline tests can resolve the configuration schema; it is not shipped in any package.

To try an active package locally, pack it into a tarball and install that tarball through DSH:

```powershell
# Start at the dsh-kit repository root; choose an active package.
Set-Location packages/dsh-firefly-theme
bun pm pack

# Replace <tarball-name> with the filename printed by Bun.
dsh plugin --profile web add "file:./<tarball-name>.tgz"
```

Do not use `link:`: a linked package can fail to resolve harness-provided peers. Re-pack and re-add the tarball after local changes. Generated tarballs stay untracked; after publication, switch the profile to an exact npm version when appropriate.

## Release checklist

1. Run `bun run check` and `bun run audit`.
2. Inspect the packed file list and verify that no environment file, credential file, profile configuration, or local absolute path is present.
3. Publish only the active npm packages (theme, console, and Gotify) with public access. The r4 dashboard remains Git-only; retired packages are excluded.
4. Tag the Git commit and update [the changelog](CHANGELOG.md) and [compatibility records](COMPATIBILITY.md) when the verified DSH baseline changes.

The repository includes a manual GitHub Actions publish workflow. After the one-time first release, configure each npm package's Trusted Publisher to allow `wha7ev9r/dsh-kit` and workflow `publish.yml`; the workflow then uses GitHub OIDC and no npm token. Trigger it from the Actions tab or with:

```powershell
# `both` publishes theme + console; theme, console, or gotify publishes one package.
gh workflow run publish.yml --repo wha7ev9r/dsh-kit -f package=both
gh workflow run publish.yml --repo wha7ev9r/dsh-kit -f package=gotify
```

The workflow installs and validates the workspace with Bun, then publishes the selected public packages with the npm CLI to retain Trusted Publishing and provenance. Everything else uses Bun. Do not put a token in a workflow file or commit.

## License

[MIT](LICENSE)
