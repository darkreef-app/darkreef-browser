<div align="center">
  <img src="assets/logo.png" alt="DarkReef Browser" width="76" height="76" />
  <h1>DarkReef Browser</h1>
  <p><strong>Local-First, Encrypted Antidetect &amp; Multi-Account Fingerprint Browser</strong></p>
  <p>Native Custom Chromium Engine · Zero Vendor Cloud · Per-Profile Passkeys &amp; 2FA Vault · Encrypted Snapshots &amp; Capsules · Self-Hosted S3 / R2 / NAS &amp; Direct Sync</p>
  <p>
    <strong>English</strong> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="README.zh-TW.md">繁體中文</a>
  </p>
  <p>
    <a href="https://darkreef.app">Website</a> ·
    <a href="https://darkreef.app/download.html">Download</a> ·
    <a href="docs/en/README.md">User Guides</a> ·
    <a href="SECURITY.md">Security</a> ·
    <a href="CHANGELOG.md">Changelog</a>
  </p>
</div>

---

## Why Local-First

Conventional antidetect browsers require a central vendor account and upload your profile cookies, saved credentials, and extension data to vendor-operated cloud servers. If a vendor suffers a service outage, cloud breach, or account suspension, every profile you operate goes offline with it.

**DarkReef Browser keeps all profile state on your own disk:**

- **No Registration, Zero Vendor Cloud:** Launch immediately after installation. Browser profiles, cookies, extensions, TOTP secrets, and Passkeys stay on your machine—never on DarkReef servers.
- **Zero Daily Background Telemetry:** `0 bytes` sent to DarkReef servers during normal daily operation. Outbound requests to DarkReef occur only when you explicitly trigger license activation, engine download, or an update check ([SECURITY.md](SECURITY.md)).
- **Native C++ Custom Chromium Engine:** Source-level hardware fingerprint synthesis across WebGL/WebGPU, AudioContext, font metrics, Client Hints, WebRTC proxy binding, and IP-matched timezone/locale—with zero JavaScript monkey-patching hooks.

| Dimension | Cloud-Based Antidetect Browsers | DarkReef Browser |
| :--- | :--- | :--- |
| **Account Sign-Up** | Mandatory email or phone registration | **None** — runs out of the box |
| **Cookies & Extension Data** | Uploaded to vendor cloud servers | **100% local disk** |
| **Vendor Outage Impact** | Profiles fail to open or save | **Unaffected** — opens locally anytime |
| **Passkey (WebAuthn) Support** | Falls back to host OS Windows Hello (non-portable) | **Isolated per profile & portable across PCs** |
| **Profile Backup & Handoff** | Vendor cloud export or manual folder copy | **Scheduled encrypted snapshots, `.drfull` full export & `.drcap` capsules** |
| **Cross-Device Sync** | Vendor cloud relay | **Your own S3 / Cloudflare R2 / WebDAV / NAS** or built-in P2P Tailscale |
| **Daily Background Telemetry** | Continuous session & usage heartbeats | **`0 bytes`** |

---

## Signature Capabilities

### 1. Built-in Titlebar Assistant & Viewport 2FA QR Scanner
Every profile window includes a native **Titlebar Assistant (robot icon)** built into the browser chrome—not a web extension, leaving zero injected DOM scripts on web pages. Fill bound credentials in one click, organize multi-platform fields into nested submenus, or scan any on-screen 2FA setup QR code directly from the window viewport and autofill offline 6-digit TOTP codes.  
→ Guide: [**Built-in Titlebar Assistant & 2FA QR Scanner**](docs/en/built-in-assistant-and-2fa.md)

### 2. Per-Profile Isolated Passkeys (WebAuthn)
Major platforms—Google, X, GitHub, Discord, Apple, Amazon, and leading exchanges—now prioritize Passkeys. Instead of invoking host OS Windows Hello (which ties credentials to one motherboard and mixes accounts), DarkReef intercepts website and extension Passkeys at the engine layer and seals each key inside that profile's own vault, with 3 confirmation modes (`Confirm Each Time`, `Prompt Save Only`, `Auto Silent`), multi-window sync confirmation, and encrypted cross-PC portability.  
→ Guide: [**Per-Profile Isolated Passkeys (WebAuthn)**](docs/en/passkeys.md)

### 3. Local Account Vault & Native Excel (`.xlsx`) Batch Workflow
Manage usernames, passwords, TOTP 2FA secrets, Passkeys, and custom columns in a local encrypted vault aligned 1:1 with your browser profiles. Export a native `.xlsx` spreadsheet template for bulk editing and re-importing, or export compact `.drmeta` passphrase-encrypted vault archives.  
→ Guide: [**Local Account Vault & Excel Batch Workflow**](docs/en/account-vault.md)

### 4. Encrypted Local Storage, Snapshots, Full Export (`.drfull`) & Encrypted Capsules (`.drcap`)
Run in **Standard Storage** for instant zero-passphrase launches, or set a master passphrase to enable **Encrypted Local Storage** (sealing profile changes on window close and overwriting local plaintext residue, with lossless revert anytime). Schedule **automatic point-in-time snapshots** with safe rollback, run a one-click **Full Export (`.drfull`)** for USB/PC migration, or pack any single profile into a standalone **Encrypted Capsule (`.drcap`)** protected by its own isolated password (bundling Account Vault & Passkeys while stripping paid proxy credentials by default for safe account handoff).  
→ Guide: [**Local Encryption, Snapshots, Full Export & Encrypted Capsules**](docs/en/local-encryption-and-offline-backup.md)

### 5. Self-Hosted Cloud & NAS Encrypted Sync (Cloudflare R2 / S3 / WebDAV)
Enforces local master-passphrase encryption before any upload and connects straight from your machine to **your own** Cloudflare R2 (via `S3-Compatible Storage`), AWS S3, MinIO, Synology NAS, QNAP NAS, or WebDAV server—supporting one-click disaster recovery on a new PC and dual-snapshot conflict protection.  
→ Guide: [**Self-Hosted Cloud & NAS Encrypted Sync**](docs/en/self-hosted-cloud-and-nas-sync.md)

### 6. Desktop & Travel Laptop Dual-Channel Remote Access
Pair your licensed Host PC with a Companion laptop with `0 bytes` passing through DarkReef servers: stream directly via **built-in one-click browser login to Tailscale** (no external client download and no virtual network adapter), or pull from **your own Cloud / NAS** even while the Host PC is powered off. Choose **Keep Locally** or **Auto-Wipe After Use** for zero disk residue on travel laptops.  
→ Guide: [**Dual-Channel Remote Access (Host & Laptop)**](docs/en/dual-channel-remote-access.md)

### 7. Multi-Window Cross-DPI Sync & Local Browser Migration
Synchronize clicks, scrolling, keyboard input, sequential/random text paste, extension popups, Passkey confirmations, and batch 2FA QR scans across monitors with mixed resolutions and DPI scaling—plus read-only one-click profile import from local Chromium browsers.  
→ Guide: [**Multi-Window Sync & Profile Migration**](docs/en/multi-window-sync-and-migration.md)

---

## User Guides Directory

| Chapter | Topic |
| :--- | :--- |
| [**Getting Started**](docs/en/getting-started.md) | Zero-signup install, engine setup, proxy geo-alignment, and first isolated profile |
| [**Titlebar Assistant & 2FA Scanner**](docs/en/built-in-assistant-and-2fa.md) | Zero-DOM autofill, custom nested submenus, and viewport 2FA QR enrollment |
| [**Isolated Passkeys (WebAuthn)**](docs/en/passkeys.md) | Windows-Hello-free website & extension Passkeys, 3 prompt modes, sync & portability |
| [**Account Vault & Excel Batch**](docs/en/account-vault.md) | 1:1 profile vault, draggable custom columns, `.xlsx` templates, and `.drmeta` archives |
| [**Encryption, Snapshots, Full Export & Capsules**](docs/en/local-encryption-and-offline-backup.md) | Seal-on-close storage, auto snapshots, `.drfull` full export, `.drcap` single-profile capsules, `.drmeta` & `.drset` |
| [**Self-Hosted Cloud & NAS Sync**](docs/en/self-hosted-cloud-and-nas-sync.md) | Step-by-step Cloudflare R2 (`S3-Compatible Storage`), AWS S3, MinIO, Synology & QNAP WebDAV setup |
| [**Dual-Channel Remote Access**](docs/en/dual-channel-remote-access.md) | Built-in adapter-free Tailscale + S3/R2/NAS channels and ephemeral laptop wipe |
| [**Multi-Window Sync & Migration**](docs/en/multi-window-sync-and-migration.md) | Mixed-DPI window synchronizer and read-only local browser profile migration |

---

## Download & Integrity Verification

DarkReef Browser provides a **permanent free tier** (no account registration required) alongside paid Pro and Studio tiers.

- **Latest Signed Installer & Offline Engine Packages:** [https://darkreef.app/download.html](https://darkreef.app/download.html) or [GitHub Releases](https://github.com/darkreef-app/darkreef-browser/releases)
- **Release Notes & Official `SHA-256` Checksums:** Published with every release in [CHANGELOG.md](CHANGELOG.md) and on the corresponding GitHub Release page.

---

## Frequently Asked Questions

**Is DarkReef Browser free, and do I need to register an account?**  
DarkReef includes a permanent free tier that works immediately after installation with zero account registration. Current free and paid plan capacities are listed on [darkreef.app](https://darkreef.app).

**Where are my cookies, extensions, 2FA secrets, and Passkeys stored?**  
On your local disk. DarkReef runs no vendor profile cloud. If you enable remote backup or laptop sync, all data is encrypted locally with your master passphrase before being sent directly to your own S3 / R2 bucket, WebDAV / NAS, or Tailscale peer.

**Can Passkeys created in DarkReef move to a new computer or be handed off with a single profile?**  
Yes. Because Passkeys are sealed inside each profile's vault rather than locked to host OS Windows Hello, they migrate across machines via `.drcap` single-profile Encrypted Capsules, `.drmeta` / `.drfull` encrypted backups, your self-hosted Cloud / NAS, or Companion laptop sync.

**How do I connect Cloudflare R2 for cloud backup?**  
In **Sync Storage → Configure Cloud / NAS Sync**, choose **`S3-Compatible Storage`** in the protocol dropdown, paste your R2 S3 endpoint (`https://<Account_ID>.r2.cloudflarestorage.com`) with region `auto`, and enter your R2 API token keys ([step-by-step guide](docs/en/self-hosted-cloud-and-nas-sync.md)).

**Which operating systems and languages are supported?**  
DarkReef currently supports **Windows 10 and Windows 11 (x64)** and automatically adapts to English or Simplified Chinese based on your system language (switchable anytime in the UI).

---

## Repository Scope & Links

DarkReef Browser is a closed-source commercial desktop application with a permanent free tier. This repository serves as the official public hub for user guides ([docs/](docs/en/README.md)), release changelogs & `SHA-256` checksums ([CHANGELOG.md](CHANGELOG.md)), security boundaries ([SECURITY.md](SECURITY.md)), open-source attributions ([THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)), and community issue tracking.

- **Official Website:** [https://darkreef.app](https://darkreef.app)
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/darkreef-app/darkreef-browser/issues/new/choose)
- **Security Contact:** `security@darkreef.app`
