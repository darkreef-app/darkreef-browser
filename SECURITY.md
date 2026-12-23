# Security Policy

DarkReef Browser is a local-first desktop application. Browser profiles, cookies, extension storage, TOTP secrets, Passkeys, and proxy credentials reside on local disk and are never uploaded to DarkReef servers.

> **Important:** Never include activation codes, master passphrases, proxy credentials, encrypted backup files, or recovery phrases in public GitHub Issues.

---

## 1. Architecture & Network Boundaries

- **Zero Official Cloud Storage:** DarkReef runs without user accounts and operates no central profile database. Optional off-site sync encrypts data locally with your master passphrase before connecting directly from your machine to **your own** S3-compatible bucket (such as Cloudflare R2, AWS S3, or MinIO) or WebDAV / NAS endpoint (such as Synology or QNAP).
- **Zero Daily Background Telemetry:** During normal daily operation, DarkReef transmits `0 bytes` of analytics, usage logs, or heartbeats to DarkReef servers. Outbound connections to `api.darkreef.app` or `dl.darkreef.app` occur strictly on explicit user actions (license activation or unbinding, engine download, or manual update checks).
- **Direct Cross-Device Connectivity (Optional):** Cross-device direct streaming uses an on-demand user-space Tailscale component compiled with telemetry disabled, installing no virtual network adapter and altering no OS routing or DNS rules. Encrypted payloads travel between devices under your own Tailscale account, with `0 bytes` routed through DarkReef servers.
- **Local Automation Isolation:** The local REST API and MCP interface bind exclusively to `127.0.0.1` under 3-tier scoped tokens (`ReadOnly`, `Operator`, `Admin`), enforcing domain-bound credential autofill, upload directory confinement, and sensitive popup redaction.

---

## 2. Supported Versions

| Release Track | Platform | Supported |
| :--- | :--- | :--- |
| Latest stable release | Windows 10 / 11 (x64) | Yes |

---

## 3. Vulnerability Disclosure

Please report security vulnerabilities—such as fingerprint isolation leaks, local API privilege escalation, Passkey or Account Vault boundary bypasses, or installer integrity issues—privately via email rather than public GitHub Issues:

- **Contact:** `security@darkreef.app`
- **Details to include:** Affected version, Windows build, reproduction steps, and security impact.

Reports are acknowledged within 48 hours, with coordinated disclosure following a signed patch release.
