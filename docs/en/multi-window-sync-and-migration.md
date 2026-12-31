**English** · [简体中文](../zh-CN/multi-window-sync-and-migration.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Multi-Window Cross-DPI Sync & Profile Migration

> **Plan Availability:** Section 1 (**Multi-Window Cross-DPI Sync**) is unlocked on **`Solo`**, **`Pro`**, and the 7-day trial. Section 2 (**Read-Only Browser Migration**) is free across all plans (**`Free`**, **`Solo`**, and **`Pro`**).

When executing repetitive actions across multiple isolated accounts, DarkReef's **Window Sync** engine and **read-only browser migrator** remove manual repetition without sacrificing per-profile isolation.

---

## 1. Multi-Window Cross-Resolution & Mixed-DPI Sync

Open **Window Sync** in the left sidebar (or use the floating sync bar after launching profiles):

1. **Pick Master & Follower Windows:** Select the open profile windows you want to drive together and designate one **Master Window** (window ordering stays consistent across Profiles, Account Vault, and the floating bar).
2. **1-Click Grid Tiling:** Tile open windows neatly across your active monitor layout so every window remains visible at a glance.
3. **Start Synchronizing:** Actions in the Master Window mirror in real time across all followers:
   - **Proportional Mixed-DPI Mapping:** Clicks, drags, and scroll events normalize proportionally across monitors with different resolutions and Windows scaling factors (for example, a `150%` laptop display paired with a `100%` external monitor).
   - **Extension Popups, Passkeys & 2FA:** Interacting with extension popup windows, confirming [Per-Profile Passkeys](passkeys.md), or triggering [Viewport 2FA QR Scanning](built-in-assistant-and-2fa.md) coordinates cleanly across the sync group while each profile strictly uses its own isolated vault credentials.
   - **Sequential & Randomized Text Input:** When each window needs unique text rather than identical keystrokes, use sequential paste or randomized input from the sync toolbar to feed distinct values into each profile in order.

---

## 2. Read-Only Migration from Local Browsers

If you already maintain profiles in regular Chromium browsers (Chrome, Edge, Brave) or other local multi-account browsers, you can bring them into DarkReef without signing in to every site again:

1. Close the source browser windows first so session databases flush cleanly to disk, then open **Import / Browser Migration** in DarkReef.
2. DarkReef scans the local source profile directory in **100% read-only mode**, leaving your original browser untouched.
3. Select the profiles to import—DarkReef migrates session data directly into isolated local profile directories with coherent fingerprints and zero plaintext temp drops on your desktop.

---

## Related Guides

- [Built-in Titlebar Assistant & 2FA QR Scanner](built-in-assistant-and-2fa.md)
- [Per-Profile Isolated Passkeys (WebAuthn)](passkeys.md)
- [Local Account Vault & Excel Batch Workflow](account-vault.md)
- [Live Matrix, Silent Mode & BYOK AI Reply](live-matrix-and-ai-reply.md)
