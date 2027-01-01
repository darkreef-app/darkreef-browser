# Changelog

All notable public releases of DarkReef Browser are documented in this file.

## [1.0.6] — 2027-01-02

### Highlights
- **Fixed Save to Vault Window Closure:** Clicking **Save to Vault** on newly registered websites now keeps the browser window open and saves credentials reliably. Apply the accompanying Chromium 157 browser engine update via **Check Updates**.
- **Cleaner Per-Profile Robot Menu:** Each browser window's titlebar robot menu now shows only the accounts and groups saved for that profile, updates live when edited or cleared in Account Vault, and combines available fields across synced windows in multi-window sync mode.

### Official Release Checksums (SHA-256)

| Artifact | Size | SHA-256 |
| :--- | :--- | :--- |
| `DarkReef-Setup-1.0.6.exe` | `54.93 MB` (`57,593,344` B) | `40AA1B583981D7456DFC212B0913CFA0F738B79ACF75E87B321F9BD31ABDE01E` |
| `DarkReef-1.0.6-win-x64.exe` | `54.93 MB` (`57,593,344` B) | `40AA1B583981D7456DFC212B0913CFA0F738B79ACF75E87B321F9BD31ABDE01E` |
| `dr_157-157.0.8103.81.drkpkg` *(auto-downloaded by client or [offline mirror](https://dl.darkreef.app/kernels.html))* | `202.13 MB` (`211,943,809` B) | `8E5712B27A44E14F24B8F2CE1B8CC97B4FD1D7597A0B0CD6E3E190F86D1DE18C` |

## [1.0.5] — 2027-01-01

### Highlights
- **Cleaner Default Screen Resolutions:** Retired uncommon `1600×900` and `1366×768` options from automatic preset pools and aligned desktop and laptop resolution lists across Windows display scaling levels. Custom manual dimensions remain fully supported.
- **Consistent Setup on Create & Import:** Creating a single profile (including right after launch) and importing profiles from other browsers now match your computer's display scaling and graphics profile automatically.
- **Better Cross-DPI Sync Launches:** Preset Windows profiles synced between computers with different display scaling now adapt cleanly to a fitting resolution for the current screen on launch, staying consistent on every reopen. Custom and explicitly pinned settings remain untouched.

### Official Release Checksums (SHA-256)

| Artifact | Size | SHA-256 |
| :--- | :--- | :--- |
| `DarkReef-Setup-1.0.5.exe` | `54.92 MB` (`57,582,592` B) | `14B7E68122B13F8BA3B5ADC2310848328D53EFC2D8983A67C3E357EE687F80A9` |
| `DarkReef-1.0.5-win-x64.exe` | `54.92 MB` (`57,582,592` B) | `14B7E68122B13F8BA3B5ADC2310848328D53EFC2D8983A67C3E357EE687F80A9` |
| `dr_157-157.0.8103.81.drkpkg` *(auto-downloaded by client or [offline mirror](https://dl.darkreef.app/kernels.html))* | `202.13 MB` (`211,945,804` B) | `F86B0467AAEF14395FB244D43FED5E86D25AC60C38EBAB920B92A9AC4C992570` |

## [1.0.4] — 2026-12-31

### Highlights
- **Cleaner Cloud / NAS Deletion & Recovery:** Permanently deleting profiles or emptying Trash now removes their encrypted cloud backups by default when Cloud / NAS sync is enabled (uncheck the option to keep a cloud archive). **Pull from Cloud** now lists all encrypted backups in your bucket — including backups archived after local deletion — allowing one-click restore or cloud cleanup with automatic unused shard reclamation.
- **Free-Tier Companion Access Unlocked:** Unactivated Free installations can now open **Remote Access** directly on the **My Travel Laptop** tab to view their Machine ID, sign in to built-in Tailscale, and paste a pairing code issued by a Pro host. The topbar quick-disconnect action now works in any license state.
- **Instant Official Announcements & Update Sync:** Verified official announcements now light up the topbar bell immediately, stay visible across restarts until dismissed or expired, and refresh automatically whenever you run **DR Menu → Check Updates**. Turning off announcements or using ephemeral travel mode continues to enforce strict zero background outbound traffic and zero disk writes.

### Official Release Checksums (SHA-256)

| Artifact | Size | SHA-256 |
| :--- | :--- | :--- |
| `DarkReef-Setup-1.0.4.exe` | `54.90 MB` (`57,568,768` B) | `EB8B30293C5E81074CC08AEB6440408BFE517C179CB0240821F4DECB9AC2BF91` |
| `DarkReef-1.0.4-win-x64.exe` | `54.90 MB` (`57,568,768` B) | `EB8B30293C5E81074CC08AEB6440408BFE517C179CB0240821F4DECB9AC2BF91` |
| `dr_157-157.0.8103.81.drkpkg` *(auto-downloaded by client or [offline mirror](https://dl.darkreef.app/kernels.html))* | `202.13 MB` (`211,945,804` B) | `F86B0467AAEF14395FB244D43FED5E86D25AC60C38EBAB920B92A9AC4C992570` |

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
