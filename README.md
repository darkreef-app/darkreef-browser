<div align="center">
  <img src="assets/logo.png" alt="DarkReef Browser" width="76" height="76" />
  <h1>DarkReef Browser</h1>
  <p><strong>Local-First Multi-Account Browser (5 Free Profiles) &amp; Browser Automation MCP for Claude &amp; Cursor</strong></p>
  <p>Windows 10/11 (x64) · Zero Sign-Up &amp; Zero Vendor Cloud · Per-Profile Passkeys &amp; 2FA Vault · Live Matrix &amp; Silent Mode · Self-Hosted R2 / S3 / NAS · Loopback MCP for Claude Code, Claude Desktop &amp; Cursor</p>
  <p>
    <strong>English</strong> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="README.zh-TW.md">繁體中文</a>
  </p>
  <p>
    <a href="https://darkreef.app">Website</a> ·
    <a href="https://darkreef.app/pricing">Pricing</a> ·
    <a href="https://darkreef.app/docs/">Online Docs</a> ·
    <a href="https://darkreef.app/docs/api-mcp">MCP Setup</a> ·
    <a href="https://github.com/darkreef-app/darkreef-browser/releases">Releases</a> ·
    <a href="docs/en/README.md">User Guides</a> ·
    <a href="SECURITY.md">Security</a> ·
    <a href="CHANGELOG.md">Changelog</a>
  </p>
</div>

---

## Why Local-First (vs. Cloud Multi-Account Browsers)

Conventional cloud multi-account browsers require a central vendor account and upload your profile cookies, saved credentials, and extension data to vendor-operated cloud servers. If a vendor suffers a service outage, cloud breach, or account suspension, every profile you operate goes offline with it.

**DarkReef Browser keeps all profile state on your own disk — starting free with 5 isolated profiles and zero registration:**

- **No Registration, Zero Vendor Cloud:** Launch immediately after installation. Browser profiles, cookies, extensions, TOTP secrets, and Passkeys stay on your machine—never on DarkReef servers.
- **Zero Behavioral Telemetry & Toggleable Official Notices:** `0 bytes` of analytics, usage logs, device IDs, or background heartbeats are ever sent to DarkReef servers. By default, the client performs at most one read-only check every 24 hours for publicly signed official announcements (sending zero device or identity data); turning off **Official announcements** under **Settings → Local Settings** enforces strict `0-byte` background outbound traffic ([SECURITY.md](SECURITY.md)).
- **Native C++ Custom Chromium Engine:** Source-level per-profile environment isolation across WebGL/WebGPU, AudioContext, font metrics, Client Hints, proxy-bound WebRTC, proxy disconnect protection, and IP-matched timezone/locale—with zero JavaScript monkey-patching hooks.

| Dimension | Cloud-Based Multi-Account Browsers | DarkReef Browser |
| :--- | :--- | :--- |
| **Account Sign-Up** | Mandatory email or phone registration | **None** — runs out of the box (5 free profiles) |
| **Cookies & Extension Data** | Uploaded to vendor cloud servers | **100% local disk** (optional AES-256-GCM encryption) |
| **Vendor Outage Impact** | Profiles fail to open or save | **Unaffected** — opens locally anytime |
| **Passkey (WebAuthn) Support** | Falls back to host OS Windows Hello (non-portable) | **Isolated per profile & portable across PCs** |
| **Profile Backup & Handoff** | Vendor cloud export or manual folder copy | **Scheduled encrypted snapshots, `.drfull` full export & `.drcap` capsules** |
| **Cross-Device Sync** | Vendor cloud relay | **Your own S3 / Cloudflare R2 / WebDAV / NAS** or built-in P2P Tailscale |
| **Background Telemetry** | Continuous session & usage heartbeats | **`0 bytes`** (optional 24h signed notice check can be turned off for strict `0 bytes`) |

---

## Browser Automation MCP for Claude Code, Claude Desktop & Cursor

Unlike headless Playwright or Puppeteer MCP servers that launch blank temporary browsers on every run, DarkReef exposes a **loopback-only (`127.0.0.1`) MCP server** so AI agents can operate your **persistent, already-logged-in isolated Windows profiles**—each with its own proxy, saved MV3 extensions, and isolated Passkeys.

| Dimension | Headless Playwright / Puppeteer MCP | DarkReef Browser MCP |
| :--- | :--- | :--- |
| **Login Sessions & Cookies** | Blank ephemeral browser per run; frequent re-logins | **Persistent logged-in profiles** encrypted on local disk |
| **Multi-Account & Proxy Isolation** | Shared host IP and single browser context | **Isolated directory, MV3 extensions & separate proxy per profile** |
| **Passkeys & 2FA** | Manual login or host Windows Hello prompts | **Per-profile Passkeys** & domain-bound 2FA autofill |
| **Oversight & Safety Guardrails** | Headless background process; unrestricted actions | **Live Matrix visual takeover**, Silent Mode, 3-tier keys (`ReadOnly` / `Operator` / `Admin`) & blocked vault secrets |

**Quick STDIO MCP Config** *(auto-written in one click inside **API & MCP → MCP Setup** for Claude Code, Claude Desktop, Cursor, Antigravity, Codex CLI, DeepSeek, and Hermes Agent; HTTP MCP also supported for n8n)*:

```json
{
  "mcpServers": {
    "darkreef": {
      "command": "DarkReef.exe",
      "args": ["--mcp-stdio"],
      "env": {
        "DARKREEF_PORT": "51031",
        "DARKREEF_API_KEY": "<YOUR_OPERATOR_API_KEY>"
      }
    }
  }
}
```

→ Full MCP & Local REST API Guide: [**Browser Automation MCP & Local API**](https://darkreef.app/docs/api-mcp) · [**Local Guide**](docs/en/local-api-and-mcp.md)

---

## Signature Capabilities

### 1. Built-in Titlebar Assistant & Viewport 2FA QR Scanner *(Free read-only / Full edit in Solo & Pro)*
Every profile window includes a native **Titlebar Assistant (robot icon)** built into the browser chrome—not a web extension, leaving zero injected DOM scripts on web pages. Fill bound credentials in one click, organize multi-platform fields into nested submenus, or scan any on-screen 2FA setup QR code directly from the window viewport and autofill offline 6-digit TOTP codes.  
→ Guide: [**Built-in Titlebar Assistant & 2FA QR Scanner**](docs/en/built-in-assistant-and-2fa.md)

### 2. Per-Profile Isolated Passkeys (WebAuthn) *(Free read-only / Full management in Solo & Pro)*
Major platforms—Google, X, GitHub, Discord, Apple, Amazon, and mainstream SaaS platforms—now prioritize Passkeys. Instead of invoking host OS Windows Hello (which ties credentials to one motherboard and mixes accounts), DarkReef intercepts website and extension Passkeys at the engine layer and seals each key inside that profile's own vault, with 3 confirmation modes (`Confirm Each Time`, `Prompt Save Only`, `Auto Silent`), multi-window sync confirmation, and encrypted cross-PC portability.  
→ Guide: [**Per-Profile Isolated Passkeys (WebAuthn)**](docs/en/passkeys.md)

### 3. Local Account Vault & Native Excel (`.xlsx`) Batch Workflow *(Solo & Pro)*
Manage usernames, passwords, TOTP 2FA secrets, Passkeys, and custom columns in a local encrypted vault aligned 1:1 with your browser profiles. Export a native `.xlsx` spreadsheet template for bulk editing and re-importing, or export compact `.drmeta` passphrase-encrypted vault archives. Existing vault records remain readable and usable if a plan returns to Free.  
→ Guide: [**Local Account Vault & Excel Batch Workflow**](docs/en/account-vault.md)

### 4. Encrypted Local Storage, Snapshots, Full Export (`.drfull`) & Encrypted Capsules (`.drcap`) *(Solo & Pro; `.drcap` import free)*
Run in **Standard Storage** for instant zero-passphrase launches, or set a master passphrase to enable **Encrypted Local Storage** (sealing profile changes on window close and overwriting local plaintext residue, with lossless revert anytime). Schedule **automatic point-in-time snapshots** with safe rollback, run a one-click **Full Export (`.drfull`)** for USB/PC migration, or pack any single profile into a standalone **Encrypted Capsule (`.drcap`)** protected by its own isolated password (bundling Account Vault & Passkeys while stripping paid proxy credentials by default; importing `.drcap` is permanently free).  
→ Guide: [**Local Encryption, Snapshots, Full Export & Encrypted Capsules**](docs/en/local-encryption-and-offline-backup.md)

### 5. Self-Hosted Cloud & NAS Encrypted Sync (Cloudflare R2 / S3 / WebDAV) *(Pro)*
Enforces local master-passphrase encryption before any upload and connects straight from your machine to **your own** Cloudflare R2 (via `S3-Compatible Storage`), AWS S3, MinIO, Synology NAS, QNAP NAS, or WebDAV server—supporting one-click disaster recovery on a new PC and dual-snapshot conflict protection.  
→ Guide: [**Self-Hosted Cloud & NAS Encrypted Sync**](docs/en/self-hosted-cloud-and-nas-sync.md)

### 6. Desktop & Travel Laptop Dual-Channel Remote Access *(Pro — 1 Host + 1 Companion)*
Pair your licensed **Pro** Host PC with a Companion laptop with `0 bytes` passing through DarkReef servers: stream directly via **built-in one-click browser login to Tailscale** (no external client download and no virtual network adapter), or pull from **your own Cloud / NAS** even while the Host PC is powered off. Choose **Keep Locally** or **Auto-Wipe After Use** for zero disk residue on travel laptops.  
→ Guide: [**Dual-Channel Remote Access (Host & Laptop)**](docs/en/dual-channel-remote-access.md)

### 7. Multi-Window Cross-DPI Sync & Local Browser Migration *(Sync in Solo & Pro; Migration free)*
Synchronize clicks, scrolling, keyboard input, sequential/random text paste, extension popups, Passkey confirmations, and batch 2FA QR scans across monitors with mixed resolutions and DPI scaling—plus read-only one-click profile import from local Chromium browsers across all plans.  
→ Guide: [**Multi-Window Sync & Profile Migration**](docs/en/multi-window-sync-and-migration.md)

### 8. Live Matrix, Silent Mode & BYOK AI Reply *(Pro)*
Monitor multiple active browser windows in one real-time grid (**Live Matrix**) and move automated or background tasks into **Silent Mode** to keep your desktop uncluttered—with instant takeover or emergency stop anytime. Built-in **AI Reply** (**Settings → AI Service**) is **disabled by default with `0` network calls** until you configure your own OpenAI-compatible API key (BYOK) or local model endpoint (such as local Ollama); requests never travel through profile proxies or DarkReef servers, and local guardrails block password fields, sensitive credential or recovery fields, and Account Vault secrets from leaving your machine.  
→ Guide: [**Live Matrix, Silent Mode & BYOK AI Reply**](docs/en/live-matrix-and-ai-reply.md)

### 9. Unlimited Local REST API & 7-Client MCP One-Click Setup *(Pro)*
Automate profiles over an unlimited local REST API and MCP server bound strictly to loopback (`127.0.0.1`). Write ready-to-use MCP configs in one click for **Antigravity**, **Cursor**, **Claude Desktop**, **Claude Code**, **Codex CLI**, **DeepSeek**, and **Hermes Agent** (plus HTTP MCP / n8n), backed by 3-tier scoped tokens (`ReadOnly`, `Operator`, `Admin`), real-time per-tool toggles, domain-bound credential autofill, sensitive popup confirmation guardrails, and local audit logs.  
→ Guide: [**Local REST API & MCP Setup**](docs/en/local-api-and-mcp.md)

---

## User Guides Directory

| Chapter | Topic |
| :--- | :--- |
| [**Getting Started**](docs/en/getting-started.md) | Zero-signup install, engine setup, proxy geo-alignment, plans & notice controls |
| [**Titlebar Assistant & 2FA Scanner**](docs/en/built-in-assistant-and-2fa.md) | Zero-DOM autofill, custom nested submenus, and viewport 2FA QR enrollment |
| [**Isolated Passkeys (WebAuthn)**](docs/en/passkeys.md) | Windows-Hello-free website & extension Passkeys, 3 prompt modes, sync & portability |
| [**Account Vault & Excel Batch**](docs/en/account-vault.md) | 1:1 profile vault, draggable custom columns, `.xlsx` templates, and `.drmeta` archives |
| [**Encryption, Snapshots, Full Export & Capsules**](docs/en/local-encryption-and-offline-backup.md) | Seal-on-close storage, auto snapshots, `.drfull` full export, `.drcap` capsules, `.drmeta` & `.drset` |
| [**Self-Hosted Cloud & NAS Sync**](docs/en/self-hosted-cloud-and-nas-sync.md) | Step-by-step Cloudflare R2 (`S3-Compatible Storage`), AWS S3, MinIO, Synology & QNAP WebDAV setup |
| [**Dual-Channel Remote Access**](docs/en/dual-channel-remote-access.md) | Built-in adapter-free Tailscale + S3/R2/NAS channels and ephemeral laptop wipe |
| [**Multi-Window Sync & Migration**](docs/en/multi-window-sync-and-migration.md) | Mixed-DPI window synchronizer and read-only local browser profile migration |
| [**Live Matrix, Silent Mode & AI Reply**](docs/en/live-matrix-and-ai-reply.md) | Real-time grid monitoring, quiet background windows, and off-by-default BYOK / local AI Reply |
| [**Local REST API & MCP Setup**](docs/en/local-api-and-mcp.md) | Loopback REST API, 7-client one-click MCP setup, 3-tier tokens, and safety guardrails |

---

## Plans & Capabilities

DarkReef Browser offers three clear plans with no account registration required. Current pricing and purchase options are listed on [darkreef.app/pricing](https://darkreef.app/pricing).

| Capability | Free | Solo | Pro *(Recommended)* |
| :--- | :---: | :---: | :---: |
| **Devices & Capacity** | 1 PC · 5 profiles | 1 main PC (no companion) · `50 / 100 / 200 / 300 / 500` *(+5 free stacked)* | 1 main PC + 1 companion laptop · `50 / 100 / 200 / 300 / 500` *(+5 free stacked)* |
| **Concurrent Windows** | Up to 3 | Unlimited | Unlimited |
| **On-Demand 7-Day Trial** | 1× per PC (`Pro` features, excluding long-term companion code issuance) | — | — |
| **Custom Chromium Engine, Proxy Disconnect Protection & Read-Only Migration** | ✓ | ✓ | ✓ |
| **Import `.drcap` Encrypted Capsules** | ✓ *(free)* | ✓ | ✓ |
| **Multi-Window Cross-DPI Sync** | — | ✓ | ✓ |
| **Local Passphrase Encryption, Auto Snapshots, `.drfull` & Export `.drcap`** | — | ✓ | ✓ |
| **Full Account Vault, Assistant, 2FA, Passkeys, `.xlsx` & MV3 Persistence** | Read-only for existing data | ✓ | ✓ |
| **Self-Hosted Cloud / NAS Sync (R2 / S3 / WebDAV)** | — | — | ✓ |
| **Dual-Channel Remote Access (Host + Companion Laptop)** | — | — | ✓ |
| **Live Matrix & Silent Mode** | — | — | ✓ |
| **BYOK / Local AI Reply** *(off by default)* | — | — | ✓ |
| **Unlimited Local REST API & 7-Client MCP** | — | — | ✓ |

- **No Lock-In & 7-Day Emergency Grace:** The top bar displays a gentle reminder `≤ 3 days` before a time-limited plan expires, and each bound device includes **one 1-click 7-day emergency grace** (strictly inheriting your original paid plan and capacity; reinstalling inherits used status, while activating a new license starts a new cycle). After expiry, choose **5 permanent free profiles** while remaining profiles stay safely hibernated locally—never locked or deleted.
- **Permanent Buyout & Free Security Patches:** Permanent buyout plans include **1 year** of shell and engine updates. If you choose not to renew after Year 1, your installed version and all purchased features continue working permanently with no nagging or lock-in, and **official security patch releases remain free to install**. Optional 1-year update renewals for regular feature and major engine upgrades are available anytime at **50% of the annual price**.

---

## Download & Integrity Verification

- **Latest Signed Installer & Offline Engine Packages:** [darkreef.app](https://darkreef.app) or [GitHub Releases](https://github.com/darkreef-app/darkreef-browser/releases)
- **Plans & Pricing:** [darkreef.app/pricing](https://darkreef.app/pricing)
- **Release Notes & Official `SHA-256` Checksums:** Published with every release in [CHANGELOG.md](CHANGELOG.md) and on the corresponding GitHub Release page.

---

## Frequently Asked Questions

**Is DarkReef Browser free, and do I need to register an account?**  
DarkReef includes a permanent Free plan (1 PC, 5 profiles, up to 3 concurrent windows) with zero account registration and one 7-day `Pro` trial per machine. Paid `Solo` and `Pro` plans are available in `50 / 100 / 200 / 300 / 500` tiers (+5 free profiles stacked). See [darkreef.app/pricing](https://darkreef.app/pricing).

**What if a critical security vulnerability is fixed after my 1-year Lifetime update window ends?**  
**Older Lifetime versions still receive official security patch releases for free.** Optional renewals only apply to regular feature releases and major engine upgrades; whenever DarkReef publishes a release designated as a security patch, expired Lifetime licenses can still download and install it directly via **DR Menu → Check Updates** at no extra cost. If **Official announcements** remains enabled under **Settings → Local Settings** (on by default, zero identity data sent), you will also see a quiet top-bar notice when an important security patch is published.

**Where are my cookies, extensions, 2FA secrets, and Passkeys stored?**  
On your local disk. DarkReef runs no vendor profile cloud. If you enable remote backup or laptop sync, all data is encrypted locally with your master passphrase before being sent directly to your own S3 / R2 bucket, WebDAV / NAS, or Tailscale peer.

**Does DarkReef send any background traffic?**  
`0 bytes` of behavioral telemetry, analytics, device identifiers, or heartbeats. By default, the client checks publicly signed official announcements at most once every 24 hours (one-way, zero device or identity data sent). Turn off **Official announcements** in **Settings → Local Settings** for strict `0-byte` background traffic.

**Can Passkeys created in DarkReef move to a new computer or be handed off with a single profile?**  
Yes. Because Passkeys are sealed inside each profile's vault rather than locked to host OS Windows Hello, they migrate across machines via `.drcap` single-profile Encrypted Capsules, `.drmeta` / `.drfull` encrypted backups, your self-hosted Cloud / NAS, or Companion laptop sync.

**How do I connect Cloudflare R2 for cloud backup?**  
On a **Pro** plan, open **Sync Storage → Configure Cloud / NAS Sync**, choose **`S3-Compatible Storage`** in the protocol dropdown, paste your R2 S3 endpoint (`https://<Account_ID>.r2.cloudflarestorage.com`) with region `auto`, and enter your R2 API token keys ([step-by-step guide](docs/en/self-hosted-cloud-and-nas-sync.md)).

**Which operating systems and languages are supported?**  
DarkReef currently supports **Windows 10 and Windows 11 (x64)** and automatically adapts to English or Simplified Chinese based on your system language (switchable anytime in the UI).

---

## Repository Scope & Links

DarkReef Browser is a closed-source commercial desktop application with a permanent free tier. This repository serves as the official public hub for user guides ([docs/](docs/en/README.md)), release changelogs & `SHA-256` checksums ([CHANGELOG.md](CHANGELOG.md)), security boundaries ([SECURITY.md](SECURITY.md)), open-source attributions ([THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)), and community issue tracking.

- **Official Website:** [https://darkreef.app](https://darkreef.app)
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/darkreef-app/darkreef-browser/issues/new/choose)
- **Legal:** [Terms of Service](https://darkreef.app/terms) · [Privacy Policy](https://darkreef.app/privacy) · [14-Day Refund Policy](https://darkreef.app/refund)
- **Security Contact:** `security@darkreef.app`
