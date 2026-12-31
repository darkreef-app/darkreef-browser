**English** · [简体中文](../zh-CN/account-vault.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Local Account Vault & Excel Batch Workflow

> **Plan Availability:** Editing vault entries, custom columns, and `.xlsx` batch import/export are unlocked on **`Solo`**, **`Pro`**, and the 7-day trial. On **`Free`**, existing records remain safely accessible in read-only mode (view, copy, 2FA, Passkey sign-in, and `.drmeta` export).

Keeping account passwords and 2FA seeds in plaintext spreadsheets makes daily logins tedious and exposes everything if a file is misplaced. DarkReef includes a local **Account Vault** aligned **1:1 with your browser profiles**, encrypting sensitive fields on disk and masking them on screen by default.

---

## 1. 1:1 Profile-Bound Credential Management

Open **Account Vault** in the left sidebar:

- Every browser profile automatically corresponds to one row in the vault, matching the exact serial order of your profile list.
- Built-in columns cover platform handle, email, password, offline 6-digit 2FA code, Passkey status, and notes. Passwords and TOTP secrets remain masked until revealed or copied via **Secure Copy**.
- Any credential or custom field saved in the vault becomes immediately available in that profile window's [Titlebar Assistant](built-in-assistant-and-2fa.md) for one-click autofill.

---

## 2. Custom Columns & Submenu Grouping

Different workflows require different metadata (sub-accounts, recovery emails, recovery codes, operational tags):

1. Click **`+ Column`** at the top of the Account Vault and press Enter to add custom columns rapidly.
2. Drag column handles to reorder your table layout.
3. Group related columns under a group name (e.g., `X`, `Discord`, `Email`). Grouped columns tidy up wide tables and automatically appear as nested submenus inside the in-browser Titlebar Assistant.

---

## 3. Native Excel (`.xlsx`) Batch Export, Edit & Import

For bulk onboarding or mass updates across many profiles:

1. Export a native **`.xlsx` template** from Account Vault or Profiles. Rows map 1:1 to your existing profiles.
2. Batch-edit credentials, rename profiles, or add new custom columns in Excel (enable **Auto-create Columns** during import to register new headers automatically).
3. Import the `.xlsx` file back (or paste spreadsheet cells directly). DarkReef matches rows by profile serial/ID and seals the updated secrets locally. Remember to delete temporary plaintext spreadsheets afterward.

---

## 4. `.drmeta` Encrypted Vault Backups

To back up or migrate all account credentials, TOTP 2FA secrets, custom columns, and bound Passkeys without copying large browser cache directories:

- **Export Encrypted:** Click **Export Encrypted** in Account Vault and set a strong backup passphrase (12–64 characters with uppercase, lowercase, digits, and symbols) to generate a headerless encrypted **`.drmeta`** archive.
- **Encrypted Restore:** On another machine or fresh install, click **Encrypted Restore**, enter the backup passphrase, and select the `.drmeta` file to restore all credentials and Passkeys intact.

---

## Related Guides

- [Built-in Titlebar Assistant & 2FA QR Scanner](built-in-assistant-and-2fa.md)
- [Per-Profile Isolated Passkeys (WebAuthn)](passkeys.md)
- [Local Encrypted Storage, Snapshots, Full Export & Encrypted Capsules](local-encryption-and-offline-backup.md)
