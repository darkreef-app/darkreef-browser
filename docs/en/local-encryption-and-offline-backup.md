**English** · [简体中文](../zh-CN/local-encryption-and-offline-backup.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Local Encrypted Storage, Snapshots, Full Export & Encrypted Capsules

> **Plan Availability:** Enabling master-passphrase disk encryption, scheduled snapshots, `.drfull` full export, and **exporting** `.drcap` capsules are unlocked on **`Solo`**, **`Pro`**, and the 7-day trial. **Importing** `.drcap` capsules is permanently free on **`Free`**.

DarkReef provides a layered local protection workflow covering daily seal-on-close disk encryption, scheduled point-in-time snapshots, self-contained library exports (`.drfull`), and single-profile handoff capsules (`.drcap`)—all encrypted locally with zero vendor cloud involvement.

---

## 1. Standard Storage vs. Master-Passphrase Encrypted Storage

Click the **Local Storage / Sync Storage** card at the bottom-left of the main window to check or switch your disk mode:

| Mode | How It Operates | Best For |
| :--- | :--- | :--- |
| **Standard Storage (Default)** | Profile directories remain on local disk for instant window startup without entering a passphrase | Dedicated personal workstations prioritizing zero-friction launches |
| **Encrypted Local Storage** | Closing a profile window automatically seals modified chunks into an encrypted archive and overwrites local plaintext files on disk; opening the profile unseals it automatically on launch | Machines holding high-value sessions or core extensions, shared workspaces, and any workstation enabling Cloud / NAS sync |

- **Enable Encryption & Quick Screen Lock:** Open **Sync Storage → Set Encryption Passphrase** and keep your master passphrase safe (DarkReef runs no vendor account server and cannot recover a forgotten passphrase). Double-click the top-right **Screen Lock** icon anytime to lock the UI before stepping away.
- **Lossless Revert to Standard Storage:** Verify your current master passphrase and select **Revert to Standard Storage** to restore all local profiles back to regular folders while keeping your Account Vault and any existing remote cloud backups intact.

---

## 2. Encrypted Snapshots: Scheduled Retention & Safe Rollback

Once a master passphrase is set, you can create point-in-time restore points under **Sync Storage → Encrypted Snapshots** or per profile via **Snapshots & Rollback**:

- **Scheduled Auto-Snapshots & Retention:** Automatically snapshot closed profiles **daily, every 3 days, every 7 days, every 14 days, or on a custom day interval**, keeping your chosen retention count (`1`, `2`, `3`, `5`, or `10` snapshots) and pruning older snapshots automatically.
- **Manual Labeled Snapshots:** Click **New Snapshot** and attach an optional note (for example, `Before rotating proxies`) so you can search snapshots later by note, date, or profile—or snapshot a single profile independently.
- **Whole-Library or Single-Profile Rollback:** Click **Restore from Snapshot** to roll back your entire library or cherry-pick individual profiles. **Before overwriting target profiles, DarkReef automatically creates a protective snapshot of the current state** so you can always revert if needed (temporary web cache is excluded to keep snapshots compact and regenerates automatically on launch).

---

## 3. Full Export, Encrypted Capsules & All Four Archive Formats

DarkReef provides four purpose-built encrypted archive formats tailored to full workstation migration, single-account handoff, and rapid credential backup:

| Archive Type | What It Packs & Isolation Boundary | Where to Find It & Best Use Case |
| :--- | :--- | :--- |
| **Full Export (`.drfull`)** | Self-contained full library snapshot of all sealed profiles—fingerprints, login cookies, Manifest V3 extension state, plus optional Account Vault & Passkeys | Click **Export Full Snapshot** on any encrypted snapshot row; restore on a new PC via **Import Backups** (`.drfull` file picker)—ideal for **PC migration, OS reinstalls, or USB cold backups** |
| **Encrypted Capsule (`.drcap`)** | **A single profile's** fingerprint, session cookies, and extension data, including its **Account Vault & Passkeys by default** while **stripping paid proxy credentials & original exit IP by default**; sealed with a **standalone capsule password** (8+ chars, completely isolated from your workstation master passphrase) | Select **Export Encrypted Capsule** on any profile's menu; import via **Import Encrypted Capsule** in the top toolbar (**works even on the Free tier and on machines without local encryption enabled**, assigning a fresh serial and profile ID without overwriting existing profiles)—ideal for **secure single-account handoff to teammates/clients or moving one profile across PCs** |
| **Account Vault Archive (`.drmeta`)** | All profile usernames, passwords, offline TOTP 2FA secrets, custom columns, and bound **Passkeys** (excludes browser directories) | Click **Export Encrypted** in Account Vault (12–64 character strong passphrase)—compact archive for **frequent credential & Passkey backups** |
| **Settings & Proxy Archive (`.drset`)** | Global preferences, profile groups, and your proxy pool | Export from Settings—ideal for **replicating groups and proxies on another workstation** |

---

## 4. Tips for Single-Profile Encrypted Capsules (`.drcap`)

1. **Close the profile window before exporting** so cookies and extension databases flush cleanly to disk.
2. **Zero Master-Passphrase Exposure:** The capsule password protects only that `.drcap` file—you never share your workstation's master passphrase with the recipient.
3. **Proxy Stripping by Default:** **Include Proxy Configuration** is unchecked by default so handing an account to another person never leaks your paid proxy credentials; check it only when moving the profile between your own machines.

---

## Related Guides

- [Self-Hosted Cloud & NAS Encrypted Sync (including Cloudflare R2 setup)](self-hosted-cloud-and-nas-sync.md)
- [Dual-Channel Remote Access (Host & Laptop)](dual-channel-remote-access.md)
- [Local Account Vault & Excel Batch Workflow](account-vault.md)
