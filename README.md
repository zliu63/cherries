# Cherries

Monorepo skeleton for a cross-platform React + WebView app targeting iOS, Android, and Web. The core React app lives in `packages/app` and is hosted by platform shells in `apps/*`.

## Structure
- `apps/` — platform shells (iOS/Android WebView hosts, Web SPA entry)
- `packages/` — shared React app, UI kit, utilities, API clients
- `platform-bridge/` — JS ↔ native bridge spec and implementations
- `infra/` — shared tooling configs and scripts
- `docs/` — architecture and process docs
- `tests/` — integration/e2e suites

## Getting Started
1) Install node (pnpm/yarn/npm as you prefer).
2) Add workspace tooling (e.g., pnpm + Turborepo/Nx) and fill in `package.json` + workspace config.
3) Implement the bridge spec in `platform-bridge` and wire the shells under `apps/*` to load the built React app.

## Next Steps
- Fill in `package.json`, workspace config (e.g., `pnpm-workspace.yaml`), and lint/test setup under `infra/config`.
- Define bridge messages in `platform-bridge/spec` and add mocks for web.
- Wire platform shells to serve the built assets from `packages/app`.
