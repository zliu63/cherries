# Bridge Spec Skeleton

- Define message contracts in `platform-bridge/spec` (TypeScript types + docs).
- Implement handlers:
  - iOS: `platform-bridge/ios` (e.g., WKScriptMessageHandler, navigation decisions).
  - Android: `platform-bridge/android` (e.g., @JavascriptInterface methods).
  - Web/mock: `platform-bridge/mock` for local dev.
- Versioning: bump protocol versions in spec; keep backward compatibility shims where possible.
