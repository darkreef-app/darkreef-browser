**English** · [简体中文](../zh-CN/getting-started.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Getting Started with DarkReef Browser

DarkReef Browser is built around a local-first, zero-registration model. You can install the desktop app and launch isolated browser profiles immediately without an email or phone sign-up. Non-Chinese Windows systems default to English automatically on first install and launch.

---

## 1. Install DarkReef & Mount the Browser Engine

1. Download the latest signed Windows installer from [darkreef.app](https://darkreef.app) or [GitHub Releases](https://github.com/darkreef-app/darkreef-browser/releases) and run it.
2. Complete the native dark installer (updating over an existing installation preserves all local profiles, vault data, and settings).
3. On first launch, open **Kernel Download** to fetch and verify the signed custom Chromium engine automatically. On air-gapped or slow-network workstations, select **Import Offline Package (`.drkpkg`)** to mount the engine without restarting.

---

## 2. Add Proxies (Optional)

To assign a dedicated outbound IP to each profile:

1. Open **Proxies** in the left sidebar and add individual or batch `HTTP`, `HTTPS`, or `SOCKS5` proxies.
2. Run a preflight check to verify connectivity, exit IP, and detected location.
3. When a profile is bound to a proxy, the browser engine automatically aligns **timezone, system locale, `Accept-Language`, and geolocation coordinates** with the outbound IP before opening the window. If an upstream proxy drops, the engine blocks direct fallback so your real IP does not leak.

---

## 3. Create & Launch Your First Profile

1. Click **New Profile** in the top-left corner.
2. Enter a profile name, optional group, and choose a bound proxy (or direct connection).
3. DarkReef synthesizes a coherent hardware fingerprint for that profile (GPU vendor/renderer, WebGL/WebGPU parameters, deterministic audio/canvas noise, font metrics, screen geometry, and Client Hints). Browser-level account sync is disabled by default so profiles never cross-link at the browser layer, while regular web sign-in works normally.
4. Click **Launch** to open the isolated browser window.

---

## 4. Plans, 7-Day Trial, Activation & Official Notice Control

- **Permanent Free Plan (`Free`):** 1 PC, 5 profiles, and up to 3 concurrent windows—including the full custom browser engine, proxy disconnect protection, read-only local migration, and free `.drcap` capsule import.
- **On-Demand 7-Day `Pro` Trial:** Click the top-bar **Start Trial** pill once per machine to evaluate full `Pro` features (excluding issuing long-term companion codes); the timer starts only when clicked.
- **Paid Plans (`Solo` / `Pro`):** Both offer `50 / 100 / 200 / 300 / 500` profile tiers (+5 free stacked) and unlimited concurrent windows. `Solo` covers 1 main PC (no companion); `Pro` adds 1 companion laptop plus Cloud/NAS sync, Dual-Channel Remote Access, Live Matrix & Silent Mode, BYOK AI Reply, and the unlimited Local REST API & MCP server. See [darkreef.app/pricing](https://darkreef.app/pricing).
- **Emergency Grace & Permanent Buyout:** The top bar displays a gentle reminder `≤ 3 days` before expiration, and each bound device includes **one 1-click 7-day emergency grace** (strictly inheriting your original paid plan and capacity; reinstalling inherits used status, while a new license starts a new cycle), falling back safely to 5 chosen free profiles with zero data loss. Permanent buyout includes 1 year of shell and engine updates; afterward your installed version keeps working forever, and official security patch releases remain free to download and install via **DR Menu → Check Updates** even after the 1-year update window expires. Regular feature and major engine upgrades are available anytime via optional 1-year renewals at 50% of the annual price.
- **Zero Telemetry & Toggleable Notices:** After activation, DarkReef sends `0 bytes` of behavioral telemetry, analytics, device IDs, or heartbeats. By default, it fetches publicly signed official announcements at most once every 24 hours (one-way, zero identity data sent). Turn off **Official announcements** in **Settings → Local Settings** for strict `0-byte` background traffic. When switching computers, click **Unbind** on the old machine first to release the seat.

---

## Next Guides

- [Built-in Titlebar Assistant & 2FA QR Scanner](built-in-assistant-and-2fa.md)
- [Per-Profile Isolated Passkeys (WebAuthn)](passkeys.md)
- [Local Account Vault & Excel Batch Workflow](account-vault.md)
- [Live Matrix, Silent Mode & BYOK AI Reply](live-matrix-and-ai-reply.md)
- [Local REST API & MCP Setup](local-api-and-mcp.md)
