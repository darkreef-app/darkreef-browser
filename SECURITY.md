# Security Policy

DarkReef Browser is a local-first desktop application. Browser profiles, cookies, extension storage, TOTP secrets, Passkeys, and proxy credentials reside on local disk and are never uploaded to DarkReef servers.

> **Important:** Never include activation codes, offline license files, emergency grace tokens, companion codes, master passphrases, proxy credentials, encrypted backup files, or recovery phrases in public GitHub Issues.

---

## 1. Architecture & Network Boundaries

- **Zero Official Cloud Storage:** DarkReef runs without user accounts and operates no central profile database. Optional off-site sync encrypts data locally with your master passphrase before connecting directly from your machine to **your own** S3-compatible bucket (such as Cloudflare R2, AWS S3, or MinIO) or WebDAV / NAS endpoint (such as Synology or QNAP).
- **Zero Behavioral Telemetry & Toggleable Official Notices:** DarkReef transmits `0 bytes` of behavioral telemetry, usage analytics, device identifiers, or background heartbeats. By default, the client performs at most one read-only request every 24 hours to fetch publicly signed official announcements (sending zero device, license, or identity data). Turning off **Official announcements** under **Settings → Local Settings** enforces strict `0-byte` background network traffic—outbound connections to `api.darkreef.app` or `dl.darkreef.app` then occur exclusively when you explicitly trigger license activation or unbinding, engine download, or a manual update check.
- **BYOK & Local AI Reply Isolation (Off by Default):** Built-in AI Reply (**Settings → AI Service**) is **disabled by default and makes `0` network calls** until you explicitly supply your own OpenAI-compatible API key (BYOK) or a local model endpoint (such as local Ollama) and turn it on. When enabled and triggered, requests connect directly to your configured model endpoint—never routing through per-profile outbound proxies (preventing cross-profile IP correlation) and never passing through DarkReef servers. Local guardrails automatically block page reads when focus is inside password fields or when sensitive credential or recovery fields are detected, and Account Vault secrets are never sent to AI endpoints.
- **Direct Cross-Device Connectivity (Optional):** Cross-device direct streaming uses an on-demand user-space Tailscale component compiled with telemetry disabled, installing no virtual network adapter and altering no OS routing or DNS rules. Encrypted payloads travel directly between devices under your own Tailscale account, with `0 bytes` routed through DarkReef servers.
- **Local API &amp; MCP Isolation:** The local REST API and MCP server bind exclusively to loopback (`127.0.0.1`) under 3-tier scoped tokens (`ReadOnly`, `Operator`, `Admin`) with real-time per-tool permission toggles and local audit logging—enforcing domain-bound credential autofill, upload directory confinement, sensitive field/popup redaction, and confirmation guardrails on high-risk actions.

---

## 2. Supported Versions

| Release Track | Platform | Supported |
| :--- | :--- | :--- |
| Latest stable release | Windows 10 / 11 (x64) | Yes |

> **Lifetime Buyout Security Patches:** Whenever DarkReef publishes a release designated as a security patch, Lifetime buyout installations whose 1-year update window has expired remain eligible to download and install that security patch at no extra charge via **DR Menu → Check Updates**.

---

## 3. Vulnerability Disclosure

Please report security vulnerabilities—such as fingerprint isolation leaks, local API privilege escalation, Passkey or Account Vault boundary violations, or installer integrity issues—privately via email rather than public GitHub Issues:

- **Contact:** `security@darkreef.app`
- **Details to include:** Affected version, Windows build, reproduction steps, and security impact.

Reports are acknowledged within 48 hours, with coordinated disclosure following a signed patch release.
