**English** · [简体中文](../zh-CN/dual-channel-remote-access.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Desktop & Travel Laptop Dual-Channel Remote Access

> **Plan Availability:** Dual-Channel Remote Access is exclusive to **`Pro`** (includes 1 Host PC + 1 Companion laptop seat; no second license code is needed on the laptop). **`Solo`** does not include a companion seat, and **`Free`**, the 7-day trial, and the 7-day emergency grace cannot issue long-term companion codes.

When working away from your main desk on a laptop, you shouldn't have to upload sensitive browser profiles to a vendor cloud—or wrestle with router port forwarding and conflicting virtual network adapters.

DarkReef includes a built-in **Remote Access** workspace in the top bar (pairing your licensed Host PC with your travel Companion laptop) with **`0 bytes` routed through DarkReef servers**.

---

## 1. Two Parallel Encrypted Channels

Open **Remote Access** in the top bar. Under **My Main PC (Host)**, two channels work side by side—use either one alone or enable both together for automatic fallback:

| Channel | How It Connects | Key Advantage |
| :--- | :--- | :--- |
| **Channel A · Direct Streaming (Web Sign-In to Tailscale)** | Embedded user-space networking signs in directly to your own free Tailscale account via browser | **No external Tailscale client download, no virtual network adapter, and no OS routing/DNS changes**—coexists cleanly alongside regular proxies or VPNs while your Host PC is online |
| **Channel B · Self-Hosted Cloud / NAS** | Reuses your configured S3 / Cloudflare R2 / WebDAV / home NAS ([Cloud & NAS Guide](self-hosted-cloud-and-nas-sync.md)) | **Available even when your Host PC is powered off**—pull encrypted profiles on the road and push changes back anytime |

---

## 2. Step 1 — Issue a Companion Pass on Your Main PC

1. Confirm your Host PC has an active paid **`Pro`** license (not `Solo`, 7-day trial, or 7-day emergency grace) and a configured **encryption master passphrase**.
2. Click **Remote Access** in the top bar and select **My Main PC**.
3. Ready at least one channel:
   - For Direct Streaming: click **Web Login to Tailscale** and authorize in your browser (when direct mode is stopped or unused, zero background helper processes run).
   - For Cloud / NAS: confirm your S3 or WebDAV status pill shows ready.
4. Click **Generate Companion Code** and send the encrypted token to your laptop (it remains sealed under your master passphrase).

---

## 3. Step 2 — Connect Your Travel Laptop (Persistent vs. Ephemeral Wipe)

Install DarkReef on your laptop (the companion laptop shares your Host PC's companion seat without requiring a second license code):

1. Click **Remote Access** and switch to **My Laptop (Companion)**.
2. If using the Direct channel, sign in to the same Tailscale account in one click, then paste the **Companion Code** and enter your **master passphrase**.
3. Pick the storage lifecycle that fits your laptop:

| Laptop Mode | Local Data Lifecycle | Recommended Scenario |
| :--- | :--- | :--- |
| **Auto-Wipe After Use (Ephemeral Travel)** | Unseals profiles temporarily during your session; closing the window or disconnecting performs a streaming zero-overwrite shred and verifies removal | Borrowed laptops, hotel/travel sessions, or any device where **zero disk residue** should remain after work |
| **Keep Locally (Persistent Companion)** | Keeps encrypted local copies on your laptop so future opens sync only incremental deltas | Your own dedicated personal travel laptop |

4. Pull and launch any remote profile; updated session state encrypts and syncs back on window close so your main desktop picks up right where you left off.

---

## 4. Disconnect, Instant Revocation & Upgrading to a Standalone Host

- **1-Click Host Revocation:** If a laptop is lost or retired, revoke or regenerate the Companion Code on your Host PC to invalidate remote access immediately. The laptop UI also provides a passphrase-verified **Emergency Wipe**.
- **True Zero Idle Processes:** Clicking **Stop Direct** on the Host or **Disconnect** on the Companion closes all forwarding listeners and exits the helper process immediately.
- **Promote a Companion Laptop to a Main PC Later:** Click **Disconnect** on the laptop to exit companion mode, then activate a paid license code to turn it into a standalone Host PC with zero identity conflict (if running two standalone Host PCs simultaneously, assign separate cloud buckets or folder prefixes so independent libraries don't overwrite each other).

---

## Related Guides

- [Self-Hosted Cloud & NAS Encrypted Sync](self-hosted-cloud-and-nas-sync.md)
- [Local Encrypted Storage, Snapshots, Full Export & Encrypted Capsules](local-encryption-and-offline-backup.md)
