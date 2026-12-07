# VoidAuth for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/voidauth/voidauth
- Image: `voidauth/voidauth:1.19.3`
- Container port: 3000
- Real NAS evidence: `publish/extra100-voidauth-runtime-20261203.json`
- ARM64 runtime evidence: `publish/extra100-voidauth-runtime-arm64-20261204-fixed6.json`
- ARM64 screenshot: `precheck-screenshots/extra100/voidauth/arm64/runtime-csp-stripped-post-proxy-20261204.png`
- ARM64 was verified with the documented SQLite adapter and runtime-only `APP_URL`, `STORAGE_KEY`, and `DB_PASSWORD`; no credentials are committed.
- Submission status: offline_only_not_submitted
- The screenshot was captured through `publish/voidauth_evidence_proxy.py`, which removes only the app's HTTPS-upgrade CSP/HSTS headers for the HTTP-only test endpoint; the container itself remains unmodified.
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- App IDs: `voidauth-extra-tnas`, `voidauth-extra-tnas-arm64`
- Package version: `1.0.0`
