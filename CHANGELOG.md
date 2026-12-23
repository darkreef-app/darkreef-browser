# Changelog

All notable public releases of DarkReef Browser are documented in this file.

## [1.0.0] — 2026-12-23

Initial public release for Windows 10 / 11 (x64).

### Highlights
- **Native Custom Chromium Engine:** Source-level C++ fingerprint synthesis across GPU/WebGL/WebGPU, audio, font metrics, Client Hints, WebRTC proxy binding, and outbound IP timezone/locale alignment.
- **Built-in Titlebar Assistant & Screen-Level 2FA:** Native browser toolbar assistant (zero web-page DOM script injection) with one-click credential autofill, custom grouped submenus, and viewport 2FA QR code scanning.
- **Per-Profile Isolated Passkeys (WebAuthn):** Kernel-isolated website and extension Passkeys stored directly inside each profile's encrypted vault without invoking host OS Windows Hello, supporting multi-window sync confirmation and encrypted cross-device portability.
- **Local Account Vault & Excel Batch Workflow:** 1:1 profile-bound vault for credentials, offline TOTP codes, custom columns, native `.xlsx` batch export/import, and passphrase-sealed offline backups.
- **Local Encrypted Storage, Snapshots, Full Export & Encrypted Capsules:** Optional master-passphrase sealing on window close with automatic local plaintext shredding, scheduled encrypted snapshots with point-in-time rollback, self-contained `.drfull` full library export, single-profile `.drcap` Encrypted Capsules (isolated password, default proxy stripping, Free-tier importable), and zero-plaintext sync to user-owned Cloudflare R2 / S3 buckets or WebDAV / Synology / QNAP NAS.
- **Dual-Channel Remote Access (Host + Companion Laptop):** Built-in one-click browser-authenticated Tailscale direct connection (no external client or virtual network adapter required) alongside self-hosted cloud/NAS access, supporting both persistent sync and zero-trace ephemeral travel mode.
- **Multi-Window Cross-DPI Sync & Local Automation:** Coordinate-normalized mouse, wheel, keyboard, and paste synchronization across mixed-DPI monitors, plus a loopback-bound (`127.0.0.1`) 3-tier REST API and MCP interface.

### Official Release Checksums (SHA-256)

| Artifact | Size | SHA-256 |
| :--- | :--- | :--- |
| `DarkReef-1.0.0-win-x64.exe` | `46.4 MB` (`48,677,888` B) | `B3825FCE8E61831643D092F8C079AFFF755AA3C277655F80D014994DE0FD607E` |
| `dr_157-157.0.8103.81.drkpkg` | `201.7 MB` | `68377DCD35A4FBA739348ACCEAF824592FA545EBB18087AE84BDDFFB2F705A74` |
