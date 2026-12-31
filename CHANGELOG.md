# Changelog

All notable public releases of DarkReef Browser are documented in this file.

## [1.0.3] — 2026-12-31

Initial public release for Windows 10 / 11 (x64).

### Highlights
- **Local-First & Zero Registration:** Runs directly on your disk with no vendor account or cloud profile storage. Profiles, cookies, extensions, 2FA secrets, and Passkeys stay strictly local.
- **Native Custom Chromium 157 Engine:** Source-level browser fingerprint isolation across WebGL/WebGPU, audio, fonts, Client Hints, WebRTC proxy binding, and IP-matched timezone and locale.
- **Titlebar Assistant, 2FA QR Scanner & Per-Profile Passkeys:** Built-in browser toolbar autofill (no webpage script injection), viewport 2FA QR scanning, and isolated per-profile Passkeys (WebAuthn) without tying credentials to host Windows Hello.
- **Local Encrypted Vault, Snapshots & Portable Backups:** Optional master-password encryption on window close, scheduled snapshots, `.drfull` full library backup, `.drcap` single-profile encrypted capsules, and self-hosted sync via your own S3, Cloudflare R2, WebDAV, NAS, or built-in P2P remote access.
- **Multi-Window Sync, Live Matrix & Background Silent Mode:** Cross-DPI multi-window synchronization, live multi-window preview, silent background window control with global hotkeys (`Ctrl+Alt+W` / `Ctrl+Alt+Q`), and optional BYOK AI replies.
- **Local REST API & 7 AI Clients (MCP):** One-click setup for Antigravity, Cursor, Claude Desktop, Claude Code, OpenAI Codex, DeepSeek, and Hermes, plus portable bilingual skill-pack export, web media download, and redacted API capture.
- **Clear Plans & Zero Behavioral Telemetry:** Free (5 profiles), Solo, and Pro tiers with optional 7-day full-feature trial; zero behavioral telemetry, with optional signed official announcements that can be turned off anytime in Local Settings for strict zero-byte background traffic.

### Official Release Checksums (SHA-256)

| Artifact | Size | SHA-256 |
| :--- | :--- | :--- |
| `DarkReef-Setup-1.0.3.exe` | `54.83 MB` (`57,497,088` B) | `944D5A9127393C8F951CAB8FB5DCE5E338994CCC97AA50E07AD49CF58E1DC545` |
| `DarkReef-1.0.3-win-x64.exe` | `54.83 MB` (`57,497,088` B) | `944D5A9127393C8F951CAB8FB5DCE5E338994CCC97AA50E07AD49CF58E1DC545` |
| `dr_157-157.0.8103.81.drkpkg` *(auto-downloaded by client or [offline mirror](https://dl.darkreef.app/kernels.html))* | `202.13 MB` (`211,945,804` B) | `F86B0467AAEF14395FB244D43FED5E86D25AC60C38EBAB920B92A9AC4C992570` |
