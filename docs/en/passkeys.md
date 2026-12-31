**English** · [简体中文](../zh-CN/passkeys.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Per-Profile Isolated Passkeys (WebAuthn)

> **Plan Availability:** Creating and managing isolated Passkeys is unlocked on **`Solo`**, **`Pro`**, and the 7-day trial. Existing Passkeys (including those imported via `.drcap` capsules on **`Free`**) continue signing in and remain exportable via `.drmeta` without lock-in.

Major platforms—including Google, X (Twitter), GitHub, Discord, Apple, Amazon, PayPal, and mainstream SaaS platforms—now actively promote **Passkeys (WebAuthn)** over traditional passwords and SMS/TOTP codes, often granting Passkey sign-ins higher trust scores and fewer security friction prompts.

In standard browsers, however, creating a Passkey triggers the host operating system's **Windows Hello / TPM prompt**:
1. Every browser profile shares the same host OS credential store, creating management chaos and cross-profile correlation risk across multiple accounts.
2. Hardware-bound OS Passkeys cannot move with your profiles—if you reinstall Windows or switch to another computer, every bound Passkey is lost.

DarkReef solves both problems by intercepting WebAuthn at the **browser engine layer** and storing Passkeys directly inside each profile's isolated encrypted vault.

---

## 1. Host OS Windows Hello vs. DarkReef Isolated Passkeys

| Dimension | Standard Browser (Windows Hello) | DarkReef Per-Profile Passkeys |
| :--- | :--- | :--- |
| **Isolation Boundary** | Shared across the host Windows user account | **Strictly isolated per `(profile, relying-party domain)`** inside each profile's vault; zero Windows Hello calls |
| **Supported Targets** | Regular websites subject to OS prompts | Both **websites** and Passkey-enabled **browser extensions** |
| **Cross-PC Portability** | Locked to a single motherboard / TPM | **Encrypted portability** via `.drcap` profile capsules, `.drmeta` / `.drfull` backups, self-hosted S3/R2/NAS sync, or companion laptop access |
| **Multi-Window Sync** | Concurrent OS prompts collide or block | **One-click linked confirmation** across synced windows; queued prompts for unsynced windows |
| **Confirmation Friction** | Mandatory OS PIN / biometric prompt every time | 3 selectable modes: **Confirm Each Time**, **Prompt Save Only**, or **Auto Silent** |

---

## 2. Create & Sign In with a Passkey

1. Inside any DarkReef profile window, open a site's security settings (e.g., Google, GitHub, X, or a SaaS platform) and click **Create a passkey / Add passkey** (or trigger Passkey creation from a supported browser extension).
2. Instead of Windows Hello, DarkReef displays a dedicated **Save Passkey** confirmation card showing the **browser profile badge, target website or extension origin, and associated account**.
3. Optionally type a short note (for example, `Primary login key`, press Enter to save) and click **Save Passkey**. The Passkey credential is encrypted directly into that profile's Account Vault.
4. On subsequent visits, click **Sign in with a passkey**. DarkReef signs the WebAuthn challenge using only the Passkey bound to that specific profile and domain. Other profiles have zero visibility into it.

---

## 3. Choose Your Global Passkey Mode

Open **Account Vault** in the left sidebar of the DarkReef main window to switch **Global Passkey Mode** at any time:

- **Confirm Each Time (Default):** Shows a desktop confirmation card whenever a profile creates a new Passkey or signs in with an existing one.
- **Prompt Save Only:** Prompts for confirmation and an optional note when registering a new Passkey, then signs subsequent logins automatically without interruption.
- **Auto Silent:** Handles both Passkey registration and sign-in automatically inside each profile's isolated boundary with zero popup prompts—ideal for high-frequency batch workflows.

---

## 4. Linked Confirmation Across Synced Windows

When operating a group of profiles together in [Multi-Window Sync](multi-window-sync-and-migration.md):

- The DarkReef Passkey card detects the active sync group and displays **Linked across synced windows**.
- Clicking confirm (or cancel) once applies the action across all synced windows simultaneously—while each profile generates or signs with **its own unique Passkey credential pair**, never sharing a single key across accounts.

---

## 5. Backup, Portability & Per-Site Unbinding

- **Move or Hand Off Passkeys Across Machines:** Passkeys travel encrypted inside single-profile `.drcap` [Encrypted Capsules](local-encryption-and-offline-backup.md), `.drmeta` (Account Vault backup), `.drfull` (Full Export), [Self-Hosted Cloud / NAS Sync](self-hosted-cloud-and-nas-sync.md), and [Dual-Channel Remote Access](dual-channel-remote-access.md). Restoring on a new PC preserves direct Passkey sign-in.
- **Search & Unbind by Domain:** Filter Passkey-bound profiles directly from the Account Vault search bar. To remove an old credential for a specific site without touching other Passkeys in the same profile, select **Unbind Passkey by Site** and enter the domain (such as `github.com` or `x.com`).

---

## Related Guides

- [Local Account Vault & Excel Batch Workflow](account-vault.md)
- [Built-in Titlebar Assistant & 2FA QR Scanner](built-in-assistant-and-2fa.md)
- [Self-Hosted Cloud & NAS Encrypted Sync](self-hosted-cloud-and-nas-sync.md)
