**English** · [简体中文](../zh-CN/local-api-and-mcp.md) · [← Guides Index](README.md) · [← Repository Home](../../README.md)

# Local REST API & MCP Setup

> **Plan Availability:** The unlimited local REST API and MCP server are exclusive to **`Pro`** (fully available during the one-time 7-day `Pro` trial; not included in `Solo` or `Free`).

DarkReef exposes an unlimited **local REST API and MCP server** bound exclusively to loopback (`127.0.0.1`), allowing scripts and AI desktop/CLI assistants to operate isolated browser profiles safely on your own machine.

---

## 1. Loopback Isolation & 3-Tier Scoped Tokens

Open **API & MCP** in the main window:

- **Loopback-Only Binding:** Listens strictly on `127.0.0.1`—never exposed to your LAN or the public internet.
- **3-Tier Scoped Tokens:** Issue separate least-privilege tokens for each workflow:
  - **`ReadOnly`:** Inspect profile lists, status, and non-sensitive metadata;
  - **`Operator`:** Launch/stop profiles and perform controlled browser actions without high-risk administrative changes;
  - **`Admin`:** Full local management scope for trusted local scripts.
- **Per-Tool Toggles & Local Audit Log:** Toggle individual MCP tools on or off in real time, revoke tokens anytime, and review every request in the local audit log.

---

## 2. One-Click MCP Setup for 7 AI Clients

Under **API & MCP → MCP Setup**, DarkReef writes ready-to-use local configurations without overwriting your existing MCP servers (and automatically syncs updated tokens when keys rotate) for:

1. **Antigravity** *(including the companion `/darkreef` skill)*
2. **Cursor**
3. **Claude Desktop**
4. **Claude Code**
5. **Codex CLI**
6. **DeepSeek**
7. **Hermes Agent**

Standard **HTTP MCP** is also available for **n8n** MCP Client nodes and custom local automation workflows.

---

## 3. Built-In Safety Guardrails

To keep AI agents and scripts from accidentally exposing credentials or performing unintended actions:

- **Domain-Bound Credential Autofill:** Credentials from the Account Vault can only be filled on matching domains without returning plaintext secrets to the caller.
- **Sensitive Field & Popup Redaction:** Password inputs, sensitive credential surfaces, and high-risk confirmation popups are redacted and guarded by confirmation rules.
- **Upload Directory Confinement:** File uploads are confined to approved directories to prevent arbitrary local file reads.
- **Silent Mode Oversight:** Pair API/MCP launches with [Live Matrix & Silent Mode](live-matrix-and-ai-reply.md) so automated windows run quietly while remaining observable and stoppable in one click.

---

## Related Guides

- [Live Matrix, Silent Mode & BYOK AI Reply](live-matrix-and-ai-reply.md)
- [Security Policy](../../SECURITY.md)
- [Getting Started](getting-started.md)
