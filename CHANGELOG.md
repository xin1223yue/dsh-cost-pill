# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] — 2026-12-27

### Changed

- Rename this independent original plugin and its GitHub repository to `dsh-spend-lens` and publish it to npm under `dsh-spend-lens`.
- Synchronize the Cordis bundle id/module name, browser ModuleLoader id, CSS tag, installer scripts, documentation, and tests with `dsh-spend-lens`.
- Keep the authenticated balance endpoint at `/api/cost-pill.balance` for compatibility with existing profiles.

## [1.3.3] — 2026-12-27

### Changed

- Prepare package metadata for standalone npm publication (`publishConfig`, `prepublishOnly` verification gate, and package rename prep prior to adopting `dsh-spend-lens`).
- The authenticated balance route remains `/api/cost-pill.balance` for compatibility with existing profiles.

## [1.3.2] — 2026-12-26

### Fixed

- Read optional `app.version` via `ctx.get('app')` instead of `ctx?.app` so
  `@deepseek-ai/cordis 4.2` strict context proxies no longer throw
  `cannot get property "app" without inject` and block `/api/cost-pill.balance`
  registration (HTTP 404).
- Wrap the Host test harness mock `ctx` in a strict Proxy to catch uninjected
  service reads offline.

## [1.3.1] — 2026-12-26

### Fixed

- Support the renamed `deepseekAccount` service in DeepSeek Harness `0.3.0-rc.5`
  (while keeping fallback compatibility for legacy `accountController` on `0.2.x`),
  fixing the sidebar balance showing `—` when signed in.
- Use root-relative `/api/cost-pill.balance` (honoring `<base href>` when present)
  so balance fetches succeed from nested conversation routes.
- Remove redundant outer `ctx.effect` wrapper around `ctx.connection.fetch.register`
  (which already scopes route disposal internally).
- Include `no-grant-no-key` in the single 2-second boot retry to survive account
  service initialization races on startup.

## [1.3.0] — 2026-12-26

### Added

- Support DeepSeek-V4.1-Flash pricing effective `2026-09-10 12:00` Beijing
  (`2 / 0.04 / 8` peak, `1 / 0.02 / 4` off-peak per 1M tokens) while keeping
  historical `2026-08-17`–`2026-09-10` V4-Flash rates and V4-Pro rates intact.
- Support weekend all-day off-peak billing effective `2026-08-23 00:00` Beijing
  (Saturday and Sunday are always off-peak after that date).
- Click-to-refresh on the sidebar balance row, backed by `?force=1` cache
  bypass on `/api/cost-pill.balance`.
- Show cache-hit percentage and active model name in the conversation bill
  popover, and flip popovers below the anchor when near the top of the window.

### Changed

- Adapt to DeepSeek Harness `0.3.0-rc.5`: declare `engines.dsh`, resolve
  `@deepseek-ai/dsh-client-ui-primitives/client` first (falling back to the
  bare specifier), resolve client version dynamically on the Host side, and
  register the balance route disposer via `ctx.effect` for clean HMR reloads.
- Accept nested `{ totals: { ... } }` usage projections defensively in `billOf`.

## [1.2.0] — 2026-11-11

### Added

- Display the DeepSeek balance in the sidebar footer. The expanded sidebar shows
  the amount, and the tooltip shows the recharge and granted balances.
- Read the signed-in DeepSeek account first. If its balance is unavailable, use
  the DeepSeek API key resolved by DSH’s credentials service.
- Cover the authenticated route, account and API-key paths, and transient
  failure recovery in the offline verification suite.

### Fixed

- Declare the Host dependencies so DSH activates the plugin and registers
  the balance endpoint on its authenticated connection.
- Retry a transient balance read after two seconds. Successful Host responses
  are cached for 30 seconds, and failed reads can be retried immediately.

## [1.1.0] — 2026-11-06

### Added

- Per-turn cost chip in the completed-turn footer (`conversation.chat.assistant-actions`),
  priced from that turn's own `tokenUsage` and `turn/start` instant.
- Shared popover shell for both dialogs (outside-click, Escape, viewport clamping).

### Fixed

- The bill dialog had no backdrop blur, so the composer text underneath bled
  through the translucent menu surface. It now wears the shipped stat-dialog
  material, with a fallback blur value.
- Unloaded history was priced at "now"; reopening a daytime conversation during
  the off-peak window re-billed it at the night rate. It now rides the blended
  rate the priced turns actually paid.

## [1.0.0] — 2026-11-06

### Added

- Composer stats-line cell (`conversation.composer.dock`) showing the live spend
  of the open conversation in CNY.
- Per-reply pricing with the official DeepSeek table, including the 2026-08-17
  peak/off-peak policy (peak 09:00–12:00 and 14:00–18:00 Beijing).
- Offline verification suite (`node verify.mjs`) with a minimal renderer, so the
  suite runs without any dependency install.
- Cross-platform installer (`install.mjs`, plus `.ps1` / `.cmd` / `.sh` wrappers)
  and a Windows restart helper.