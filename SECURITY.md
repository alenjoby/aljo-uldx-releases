# Security Policy

## Local-First Architecture
**ALJO ULDX** operates **100% offline** using an embedded local SQLite database (`%APPDATA%\aljo-uldx\uld_manager.sqlite`).
- No operational cargo data, ULD records, spare part inventories, AWB numbers, or PDFs are transmitted to external servers.
- Network requests occur only for:
  1. Checking GitHub Releases (`alenjoby/aljo-uldx-releases`) for signed/published app updates via `electron-updater`.
  2. Voluntary in-app **Feedback / Feature Request** submissions triggered explicitly by the user.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.5.x` (Latest) | ✅ Active Updates |
| `< 1.5.0` | Upgrade recommended (automatic updater supported) |

## Reporting a Vulnerability
If you discover a security concern in the installer, updater manifest, or application runtime:
- Please open a private email report to **alenjoby955@gmail.com** with subject `[SECURITY] ALJO ULDX`.
- Do not open public issues with sensitive exploit details before triage.
