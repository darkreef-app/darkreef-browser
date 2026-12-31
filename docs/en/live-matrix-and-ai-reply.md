**English** · [简体中文](../zh-CN/live-matrix-and-ai-reply.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Live Matrix, Silent Mode & BYOK AI Reply

> **Plan Availability:** Live Matrix, Silent Mode, and AI Reply are exclusive to **`Pro`** (fully available during the one-time 7-day `Pro` trial; not included in `Solo` or `Free`).

Operating dozens of isolated browser windows quickly clutters your desktop, and drafting distinct responses across multiple accounts becomes repetitive. DarkReef combines **Live Matrix + Silent Mode** for clean multi-window oversight with an off-by-default **BYOK / local-model AI Reply** engine.

---

## 1. Live Matrix: Real-Time Grid Monitoring

Open **Live Matrix** from the client to monitor every running browser profile inside a single real-time grid:

- **At-a-Glance Visibility:** Inspect page states, logins, and prompts across all active windows without cycling through taskbar icons.
- **Instant Takeover:** Click any tile to bring that profile window forward immediately when manual interaction is needed.
- **Emergency Stop & Safe Handback:** Trigger an **Emergency Stop** or hand silent windows back to the visible desktop at any time.

---

## 2. Silent Mode: Keep Your Desktop Uncluttered

For profiles performing background work or waiting on tasks that do not need foreground focus:

1. Switch individual or batched windows into **Silent Mode** from launch options, API/MCP settings, or inside **Live Matrix** (return all windows to visible tiling anytime).
2. Windows keep running in isolation and remain observable inside **Live Matrix** without stealing foreground focus or crowding your taskbar.
3. Bring any window back to your desktop in one click whenever you need to step in.

---

## 3. BYOK & Local AI Reply (Disabled by Default, Zero Vendor Relay)

Built-in **AI Reply** connects strictly to the model endpoint you choose—**never through DarkReef servers**:

1. Open **Settings → AI Service**.
2. The feature is **disabled by default (`0` network calls)**. Enable it only after supplying one of the following:
   - **OpenAI-Compatible API (BYOK):** Your own API key and endpoint URL;
   - **Local Model (e.g., Ollama):** An endpoint running locally on your own machine so text never leaves your PC.
3. **Privacy & Anti-Association Guardrails:**
   - **Never Uses Profile Proxies:** AI requests never route through per-profile outbound proxies (preventing cross-profile correlation) and optionally use your local system proxy instead.
   - **Automatic Sensitive-Field Blocking:** Page reads are automatically blocked when focus is inside password fields or when sensitive credential or recovery fields are detected.
   - **Vault Secrets Stay Local:** Account Vault passwords, TOTP 2FA secrets, and Passkeys are never transmitted to AI endpoints.

---

## Related Guides

- [Multi-Window Cross-DPI Sync & Profile Migration](multi-window-sync-and-migration.md)
- [Local REST API & MCP Setup](local-api-and-mcp.md)
- [Getting Started](getting-started.md)
