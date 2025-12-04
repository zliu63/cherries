# Architecture Overview

- Cross-platform React app under `packages/app`, shared by iOS, Android, and Web.
- Platform shells in `apps/*` host the same built bundle; mobile uses WebView, web serves directly.
- Bridge layer in `platform-bridge` defines and implements JS ↔ native messaging.
- Shared UI/components, utils, and API clients live under `packages/ui`, `packages/utils`, `packages/api`.
- Infra configs and scripts centralized under `infra/`.
