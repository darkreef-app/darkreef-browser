**English** · [简体中文](../zh-CN/built-in-assistant-and-2fa.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Built-in Titlebar Assistant & Zero-DOM 2FA QR Scanner

> **Plan Availability:** Creating and editing credentials or 2FA secrets in the Account Vault is unlocked on **`Solo`**, **`Pro`**, and the 7-day trial. If a plan returns to **`Free`**, existing saved credentials and offline 2FA codes remain readable and autofillable.

Switching back and forth between spreadsheets, password managers, and phone authenticator apps across dozens of browser windows wastes time and invites copy-paste mistakes. DarkReef embeds a native **Titlebar Assistant (the robot icon)** directly into the browser frame of every profile window.

Because the assistant lives inside the native browser chrome rather than as a web extension, it injects **zero third-party scripts or floating DOM elements** into target web pages.

---

## 1. Key Capabilities

| Capability | How It Works |
| :--- | :--- |
| **One-Click Autofill** | Fills the active input or login form using the email, username, password, or custom fields bound to that specific profile in the Account Vault |
| **Custom Grouped Submenus** | Organizes multi-platform credentials (e.g., primary email, X, Discord, exchange sub-accounts) into clean nested submenus |
| **Offline 6-Digit 2FA Codes** | Computes TOTP verification codes locally offline and fills or copies the current 6-digit code in one click |
| **Viewport 2FA QR Scanner** | Captures 2FA setup QR codes directly from the rendered window frame—no phone camera and zero page DOM injection |

---

## 2. Enroll & Autofill 2FA QR Codes from the Screen

Whenever a website displays a TOTP 2FA setup QR code (Google, X, GitHub, exchanges, SaaS dashboards):

1. Keep the QR code visible inside the browser window.
2. Click the **robot icon** in the browser titlebar and select **Scan 2FA QR Code**.
3. DarkReef reads the QR image directly at the OS window viewport layer without touching page scripts and shows a confirmation dialog with the parsed issuer and account.
4. Confirm to seal the TOTP secret directly into that profile's **Account Vault**.
5. On future logins, open the titlebar assistant and click **2FA Code** to fill the live 6-digit code into the focused verification field.

> **Batch 2FA Enrollment Across Synced Windows:** While using [Multi-Window Sync](multi-window-sync-and-migration.md), triggering **Scan 2FA QR Code** captures each synced window's own viewport independently and stores each unique TOTP secret into its matching profile vault—never mixing secrets across profiles.

---

## 3. Organize Custom Fields into Nested Submenus

When managing multiple platform logins per profile inside the [Account Vault](account-vault.md):

1. Open **Account Vault** in the main window and click **Columns / Custom Columns**.
2. Select related custom columns and assign a **Robot Menu Group** name (such as `X`, `Discord`, or `Email`), or drag handles to reorder columns.
3. Save changes—every profile window's titlebar assistant updates immediately, placing ungrouped primary fields at the top level and nesting grouped fields into clean submenus.

---

## Common Questions

**Why does autofill say "Account Vault is locked"?**  
If you configured a master passphrase and locked the workstation, unlock the Account Vault in the main window first. While unlocked, the titlebar assistant can fill credentials immediately.

**Can websites detect the Titlebar Assistant as a browser extension?**  
No. Unlike `chrome-extension://` password managers that inject content scripts and shadow-DOM overlays into every page, DarkReef's assistant runs in native browser UI outside the web page context.

---

## Related Guides

- [Per-Profile Isolated Passkeys (WebAuthn)](passkeys.md)
- [Local Account Vault & Excel Batch Workflow](account-vault.md)
- [Multi-Window Sync & Profile Migration](multi-window-sync-and-migration.md)
