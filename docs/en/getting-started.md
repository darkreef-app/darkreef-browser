**English** · [简体中文](../zh-CN/getting-started.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Getting Started with DarkReef Browser

DarkReef Browser is built around a local-first, zero-registration model. You can install the desktop app and launch isolated browser profiles immediately without an email or phone sign-up. Non-Chinese Windows systems default to English automatically on first install and launch.

---

## 1. Install DarkReef & Mount the Browser Engine

1. Download the latest signed Windows installer from the official website or the repository Releases page and run it.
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

## 4. Free Tier, Full-Feature Trial & Paid Activation

- **Permanent Free Tier:** Use the permanent free baseline with the full anti-association browser engine immediately after installation—no account registration required (see the official website for current plan capacities).
- **On-Demand Trial:** Click the top-bar **Start Trial** pill whenever you want to evaluate multi-window sync, encrypted storage, self-hosted cloud/NAS sync, or batch workflows (the timer starts only when clicked).
- **License Activation & Rebinding:** Paste an official activation code into the License dialog for a single online verification; daily operation afterward runs offline with zero background telemetry. When switching computers, click **Unbind** on the old machine first to release the seat.

---

## Next Guides

- [Built-in Titlebar Assistant & 2FA QR Scanner](built-in-assistant-and-2fa.md)
- [Per-Profile Isolated Passkeys (WebAuthn)](passkeys.md)
- [Local Account Vault & Excel Batch Workflow](account-vault.md)
