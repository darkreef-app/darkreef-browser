<div align="center">
  <img src="assets/logo.png" alt="DarkReef Browser" width="76" height="76" />
  <h1>DarkReef Browser</h1>
  <p><strong>免注册、纯本地加密的多账号独立浏览器</strong></p>
  <p>原生 C++ 定制 Chromium 内核 · 零厂商云端 · 环境独立 Passkey 与 2FA 密库 · 全景视窗与无扰后台 · 自有 S3 / R2 / NAS · 本地 API 与 MCP</p>
  <p>
    <a href="README.md">English</a> ·
    <strong>简体中文</strong> ·
    <a href="README.zh-TW.md">繁體中文</a>
  </p>
  <p>
    <a href="https://darkreef.app/zh/">官方网站</a> ·
    <a href="https://darkreef.app/zh/pricing">方案与定价</a> ·
    <a href="https://darkreef.app/zh/docs/">在线文档</a> ·
    <a href="https://darkreef.app/zh/docs/api-mcp">MCP 接入</a> ·
    <a href="https://github.com/darkreef-app/darkreef-browser/releases">版本下载</a> ·
    <a href="docs/zh-CN/README.md">本地教程</a> ·
    <a href="SECURITY.md">安全说明</a> ·
    <a href="CHANGELOG.md">更新记录</a>
  </p>
</div>

---

## 为什么做纯本地指纹浏览器

常规指纹浏览器强制绑定中心化云端账号，将每个环境的 Cookie、保存的密码与扩展数据上传到厂商服务器。一旦厂商服务故障、云端泄露或账号受限，手头所有环境都会跟着停摆。

**DarkReef Browser 把所有环境与密钥彻底留在你自己的硬盘上：**

- **免注册、零厂商云端：** 安装后直接启动，无需手机号或邮箱注册。浏览器环境、Cookie、扩展状态、2FA 密钥与 Passkey 通行密钥全部只保存在本机。
- **零行为遥测与可关闭官方公告：** 日常运行向 DarkReef 官方服务器发送 `0 字节` 行为遥测、使用分析、设备码或心跳数据。客户端默认每 24 小时最多单向读取 1 次公开签名公告（零设备或身份信息上报）；在 **个人设置 → 本地设置** 关闭 **接收官方重要公告** 后即可实现严格 `0 字节` 后台外联（[SECURITY.md](SECURITY.md)）。
- **C++ 源码级定制 Chromium 内核：** 从底层原生合成自洽的 WebGL/WebGPU、音频、字体度量、Client Hints 与 WebRTC 代理绑定，按代理出口自动对齐对应国家/地区的时区与语言，无 JS 注入层篡改痕迹。

| 对比维度 | 传统云端指纹浏览器 | DarkReef Browser |
| :--- | :--- | :--- |
| **账号门槛** | 强制注册登录手机号 / 邮箱 | **免注册**，安装即用（永久免费 5 环境） |
| **Cookie 与扩展存储位置** | 自动上传保存至厂商云服务器 | **100% 本机硬盘** |
| **厂商服务器故障影响** | 无法登录、开窗同步卡死 | **零影响**，本机随时正常开窗 |
| **Passkey 通行密钥支持** | 落回系统 Windows Hello（绑死主板且多号易混） | **按环境独立加密接管，支持备份与跨电脑迁移** |
| **快照回滚与单号移交** | 依赖厂商云端分享或手动拷目录 | **定时加密快照、`.drfull` 全量导出与 `.drcap` 单环境独立密码胶囊** |
| **跨电脑同步方案** | 走厂商中心化云端中转 | **直传你自己的 Cloudflare R2 / S3 / WebDAV / NAS** 或内置点对点直连 |
| **后台上报流量** | 持续心跳与使用遥测 | **`0 字节`**（可关闭默认 24h 单向签名公告实现严格零外联） |

---

## Claude Code / Claude Desktop / Cursor 浏览器自动化 MCP

与每次启动空白窗口、重启即掉登录态的普通无头 Playwright / Puppeteer MCP 不同，DarkReef 内置仅监听本机回环（`127.0.0.1`）的 **原生 MCP 服务**，让 AI 客户端直接安全操控你**已经登录好的多账号独立窗口**，每个环境自带独立代理、完整 MV3 扩展与独立 Passkey。

| 对比维度 | 无头 Playwright / Puppeteer MCP | DarkReef Browser MCP |
| :--- | :--- | :--- |
| **登录态与 Cookie** | 每次启动空白临时窗口，频繁掉线重登 | **直接操控本机加密持久化的已登录环境** |
| **多账号与代理隔离** | 共用本机网络与单一浏览器目录 | **每个环境独立目录、独立 MV3 扩展与独立代理** |
| **Passkey 与 2FA** | 需人工重登或受限宿主 Windows Hello | **环境独立 Passkey** 与域名绑定 2FA 自动填号 |
| **可视化接管与安全护栏** | 后台黑盒运行，缺乏分级权限边界 | **全景视窗随时接管**、无扰后台、三档密钥（只读 / 操作员 / 管理员）与密库防外发 |

**STDIO 快速配置示例** *(客户端内 **API & MCP → MCP 接入** 支持一键无损写入 Claude Code、Claude Desktop、Cursor、Antigravity、Codex CLI、DeepSeek、Hermes Agent，亦提供 HTTP MCP 对接 n8n)*：

```json
{
  "mcpServers": {
    "darkreef": {
      "command": "DarkReef.exe",
      "args": ["--mcp-stdio"],
      "env": {
        "DARKREEF_PORT": "51031",
        "DARKREEF_API_KEY": "<YOUR_OPERATOR_API_KEY>"
      }
    }
  }
}
```

→ 完整接口与 MCP 指南：[**Claude / Cursor 浏览器自动化 MCP 与本地 API**](https://darkreef.app/zh/docs/api-mcp) · [**本地教程**](docs/zh-CN/local-api-and-mcp.md)

---

## 核心特色功能

### 1. 浏览器原生标题栏「小机器人」与无痕画面扫 2FA（Free 只读 / Solo 与 Pro 完整解锁）
每个浏览器窗口右上角自带原生**小机器人助手**（属于浏览器内核原生界面而非网页扩展，零网页 DOM 脚本注入）。一键填入当前环境绑定的账号密码、将多平台资料折叠进自定义二级菜单，或直接从窗口渲染画面扫描网页上的 2FA 二维码录入并自动填 6 位离线动态验证码（支持多窗同步批量扫 2FA）。  
→ 详细教程：[**浏览器内置「小机器人」与画面扫 2FA 教程**](docs/zh-CN/built-in-assistant-and-2fa.md)

### 2. 环境独立「Passkey 通行密钥」（免系统 Windows Hello）（Free 只读 / Solo 与 Pro 完整解锁）
如今 Google、X、GitHub、Discord、Apple 及主流交易平台均已全面推广 Passkey 通行密钥。DarkReef 在内核底层直接接管网页与浏览器扩展的 Passkey，**不调用宿主系统 Windows Hello**，将每把密钥按环境与站点域名严格隔离存入各自密库；提供「每次确认 / 仅保存弹窗 / 静默介入」三档模式、多窗同步一键联动确认，并支持随加密胶囊、全量备份与云盘/远程通道跨电脑带走。  
→ 详细教程：[**环境独立「Passkey 通行密钥」专题教程**](docs/zh-CN/passkeys.md)

### 3. 本地「账号密库」与原生 Excel（`.xlsx`）批量管理（Solo 与 Pro）
主界面内置与浏览器环境 1:1 自动对齐的本地加密账号密库，集中管理账密、离线 2FA 动态码、Passkey 与备注；支持自由增删拖拽自定义列（实时同步至小机器人菜单）、导出原生 `.xlsx` 表格批量编辑再导入，以及导出小巧的 `.drmeta` 加密密库备份包。回落至 Free 后，已有密库记录仍保持只读可用，绝不锁死。  
→ 详细教程：[**本地「账号密库」与 Excel 批量管理教程**](docs/zh-CN/account-vault.md)

### 4. 本地加密存储、加密快照、全量导出（`.drfull`）与加密胶囊（`.drcap`）（Solo 与 Pro；导入胶囊永久免费）
日常可使用**普通存储**零输入打开窗口；设置加密主口令后即开启**本地加密存储**（每次关窗自动加密封存变更并清除磁盘明文残留，随时可无损退回普通存储）。支持**定时自动快照与安全回滚**、一键**全量导出（`.drfull`）**拷入 U 盘整机搬家，以及将任意单个环境独立密码封装为**加密胶囊（`.drcap`）**（默认连带该环境账号密库与 Passkey、默认自动剥离付费代理，免费版接收方也可直接导入且绝不覆盖现有环境）。  
→ 详细教程：[**本地加密、加密快照、全量导出与加密胶囊教程**](docs/zh-CN/local-encryption-and-offline-backup.md)

### 5. 自有云盘与 NAS 远端加密保存（Cloudflare R2 / S3 / 群晖 / 威联通）（Pro 专属）
系统强制先设置本机加密主口令方可开启远端同步，数据在本机加密为 `.vault.dat` 密文后直传**你自己掌控的** Cloudflare R2（下拉选「通用 S3 兼容存储」）、AWS S3、阿里云 OSS、MinIO 或群晖（Synology）、威联通（QNAP）等 WebDAV NAS，支持换机重装一键拉回与多机冲突双快照保护。  
→ 详细教程：[**自有云盘与 NAS 远端加密保存教程（含 R2 填法）**](docs/zh-CN/self-hosted-cloud-and-nas-sync.md)

### 6. 主力机 + 随身本「远程双通道」协同（Pro 专属 · 1 主 + 1 副）
出差用笔记本远程调取家里 **Pro** 正式授权主力机环境，全程 `0 字节` 经过 DarkReef 服务器：既可使用**软件内置一键网页登录 Tailscale 实时直连**（免下载外部客户端、不安装虚拟网卡），也可走**自有云盘 / NAS 通道**（家里主力机关机同样可用）；随身本支持「保留到本地」与「用完自动清空（退出自动清空本机数据）」双模式及随时踢线吊销。  
→ 详细教程：[**主力机 + 随身本「远程双通道」协同教程**](docs/zh-CN/dual-channel-remote-access.md)

### 7. 多窗口跨屏同步与本机浏览器迁移（同步属 Solo 与 Pro；迁移全档免费）
支持在不同分辨率与缩放比例（混合 DPI）的多显示器间进行坐标归一化鼠键同步、顺序/随机文本粘贴、扩展弹窗与 Passkey 联动确认，并支持在全档位以只读方式从本机主流浏览器一键迁入既有环境。  
→ 详细教程：[**多窗口跨屏同步与本机浏览器迁移教程**](docs/zh-CN/multi-window-sync-and-migration.md)

### 8. 全景视窗、无扰后台与 BYOK AI 智能回复（Pro 专属）
一屏网格实时巡检全部运行中窗口（**全景视窗**），一键将窗口转入**无扰后台**释放桌面与任务栏干扰，随时一键接管或紧急全停。内置 **AI 智能回复**（**个人设置 → AI 服务**）**默认关闭且 `0` 联网**，仅在你填入自有 OpenAI 兼容 API Key（BYOK）或本机 Ollama 模型地址并主动开启后直连目标端点；绝不走环境代理防 IP 关联，密码框及敏感凭证或恢复密钥字段自动阻断读取，账号密库字段绝不外发。  
→ 详细教程：[**全景视窗、无扰后台与 BYOK AI 智能回复教程**](docs/zh-CN/live-matrix-and-ai-reply.md)

### 9. 不限速本地 REST API 与 7 大 AI 客户端 MCP 一键接入（Pro 专属）
严格仅绑定本机回环地址（`127.0.0.1`）的不限速本地接口，支持一键无损写入 **Antigravity、Cursor、Claude Desktop、Claude Code、Codex CLI、DeepSeek、Hermes Agent** 七大 AI 客户端 MCP 配置（换钥匙自动同步）及 HTTP MCP / n8n 接入；配备 `ReadOnly` / `Operator` / `Admin` 三档分级密钥、逐工具权限开关、域名绑定填表、高危弹窗确认护栏与本地调用审计。  
→ 详细教程：[**本地 REST API 与 MCP 接入教程**](docs/zh-CN/local-api-and-mcp.md)

---

## 官方使用教程总览

| 教程章节 | 内容简介 |
| :--- | :--- |
| [**快速上手指南**](docs/zh-CN/getting-started.md) | 免注册安装启动、内核下载与离线导入、代理时区自动对齐、版本方案与公告开关说明 |
| [**内置「小机器人」与画面扫 2FA**](docs/zh-CN/built-in-assistant-and-2fa.md) | 零网页注入一键填表、自定义二级分组菜单、屏幕直接扫 2FA 二维码与多窗批量扫码 |
| [**环境独立「Passkey 通行密钥」**](docs/zh-CN/passkeys.md) | 免 Windows Hello 接管网页与扩展通行密钥、三档介入模式、多窗联动与跨机加密迁移 |
| [**本地「账号密库」与 Excel 批量**](docs/zh-CN/account-vault.md) | 环境 1:1 密库、自定义拖拽列、原生 `.xlsx` 模板导入导出与 `.drmeta` 加密包 |
| [**本地加密、快照、全量导出与胶囊**](docs/zh-CN/local-encryption-and-offline-backup.md) | 关窗加密清残留、定时快照与精准回滚、`.drfull` 全量导出、`.drcap` 单环境加密胶囊、`.drmeta` / `.drset` |
| [**自有云盘与 NAS 远端加密保存**](docs/zh-CN/self-hosted-cloud-and-nas-sync.md) | Cloudflare R2（通用 S3 兼容存储）/ S3 / MinIO 与群晖 / 威联通 WebDAV 对照配置与冲突保护 |
| [**主力机 + 随身本「远程双通道」**](docs/zh-CN/dual-channel-remote-access.md) | 内置免网卡 Tailscale 直连 + 自有云盘双通道、随身码配对吊销、退出自动清空本机数据 |
| [**多窗口跨屏同步与环境迁移**](docs/zh-CN/multi-window-sync-and-migration.md) | 混合 DPI 多显示器窗口同步器与本机主流浏览器只读一键迁移 |
| [**全景视窗、无扰后台与 AI 智能回复**](docs/zh-CN/live-matrix-and-ai-reply.md) | 实时多窗缩略巡检、后台无扰运行、默认关闭的 BYOK / 本地模型 AI 智能回复 |
| [**本地 REST API 与 MCP 接入**](docs/zh-CN/local-api-and-mcp.md) | 回环接口、7 大 AI 客户端一键接入 MCP、三档分级密钥与安全护栏 |

---

## 版本方案与权益对比

DarkReef Browser 提供 **Free / Solo / Pro** 三档清晰方案，无需注册账号。具体标价与订阅周期请查看 [官网方案与定价页 (darkreef.app/zh/pricing)](https://darkreef.app/zh/pricing)。

| 功能与配额 | Free 免费版 | Solo 个人版 | Pro 专业版（推荐） |
| :--- | :---: | :---: | :---: |
| **设备席位与环境容量** | 1 台 · 5 个常驻环境 | 纯 1 台主力机（无副机）· `50 / 100 / 200 / 300 / 500`（+5 免费叠加） | 1 台主力机 + 1 台随身副机 · `50 / 100 / 200 / 300 / 500`（+5 免费叠加） |
| **同时打开窗口数** | 限 3 窗 | 不限 | 不限 |
| **按需 7 天全功能体验** | 每机 1 次（`Pro` 权益，禁签发长期随身码） | — | — |
| **原生独立隔离内核 / 代理防泄露 / 浏览器只读迁移** | ✓ | ✓ | ✓ |
| **导入他人 `.drcap` 单环境加密胶囊** | ✓（永久免费） | ✓ | ✓ |
| **跨分辨率 / 混合 DPI 多窗口同步** | — | ✓ | ✓ |
| **本地主口令关窗加密 / 定时快照 / `.drfull` / 导出 `.drcap`** | — | ✓ | ✓ |
| **账号密库完整读写 / 小机器人 / 2FA / 独立 Passkey / `.xlsx` / MV3 持久化** | 已有数据只读可用 | ✓ | ✓ |
| **自有云盘与 NAS 远端加密保存（R2 / S3 / WebDAV）** | — | — | ✓ |
| **主力机 + 随身本远程双通道（1 主 + 1 副）** | — | — | ✓ |
| **全景视窗与无扰后台** | — | — | ✓ |
| **BYOK / 本地模型 AI 智能回复（默认关闭 0 联网）** | — | — | ✓ |
| **不限速本地 REST API 与 7 大 AI 客户端 MCP** | — | — | ✓ |

- **到期不锁数据与 7 天紧急宽限：** 付费到期前 `≤ 3 天` 顶栏温和提醒；每台已绑定设备各享 **1 次 7 天紧急宽限**（严格继承原付费档位与容量，重装继承已用状态，停用购新卡进入新周期可再享 1 次）。到期后自选保留 **5 个常驻免费环境**，其余环境本地休眠保护、绝不锁死或删毁，随时可解密导出。
- **永久买断与免费安全补丁：** 永久买断含 **1 年**主程序与内核更新；满 1 年不续更，已装版本与全部已购功能**永久照常可用、不催不锁**；**官方发布的严重安全补丁版本，老版本仍可免费升级**。常规新功能与大版本内核可自次年起按年付半价自愿续购 1 年更新权。

---

## 获取软件与校验说明

- **最新正式版下载：** 请前往 [官方网站 (darkreef.app/zh/)](https://darkreef.app/zh/) 或本仓库 [GitHub Releases](https://github.com/darkreef-app/darkreef-browser/releases) 获取最新签名安装包与离线内核包。
- **方案与定价：** [darkreef.app/zh/pricing](https://darkreef.app/zh/pricing)
- **版本记录与 `SHA-256` 校验值：** 每个正式版本的完整更新说明与官方文件校验指纹均随版本公示于 [CHANGELOG.md](CHANGELOG.md) 及对应 Release 页面。

---

## 常见问题

**DarkReef Browser 免费吗？需要注册账号吗？**  
无需手机号或邮箱注册，安装后即可永久免费使用 **Free** 档（1 台 / 5 个环境 / 限同开 3 窗）并享每机 1 次 7 天 `Pro` 级体验。付费 **Solo** 与 **Pro** 均提供 `50 / 100 / 200 / 300 / 500` 档位（自动叠加 5 个免费环境），详见 [darkreef.app/zh/pricing](https://darkreef.app/zh/pricing)。

**永久买断满一年不续更，遇到严重安全漏洞怎么办？**  
**老版本同样可免费升级官方安全补丁。** 常规新功能与大版本内核升级按需自愿续更；但如果官方发布了标注为「安全补丁」的修复版本，即便您的 1 年更新期已过，仍可在客户端 **DR 菜单 → 检查更新** 中直接免费下载升级，无需额外续费。若保持开启 **个人设置 → 本地设置 → 接收官方重要公告**（默认开启、零身份数据上报），发布重要安全补丁时也会第一时间在顶栏收到温和提示。

**我的环境、Cookie、2FA 密钥和 Passkey 存在哪里？**  
全部保存在你自己的本机磁盘，DarkReef 不设任何厂商用户云端。如果你启用远端保存或跨机协同，所有数据均先在本机用你的加密主口令封存后，直传你自己的 S3 / R2 存储桶、WebDAV / NAS 或同账号直连节点。

**软件日常会偷偷后台联网吗？**  
日常 `0 字节` 行为遥测、使用分析、设备码或心跳上报。客户端默认每 24 小时最多单向读取 1 次公开签名官方公告（零设备或身份信息上报）；在 **个人设置 → 本地设置** 关闭 **接收官方重要公告** 后实现严格 `0 字节` 后台外联。

**在 DarkReef 里创建的 Passkey 通行密钥，换电脑或单独移交一个环境时能带走吗？**  
可以。因为通行密钥加密保存在每个环境自己的密库内而非绑死当前电脑 Windows Hello 主板，无论是导出单个环境的 `.drcap` 加密胶囊、导出 `.drmeta` / `.drfull` 备份包，还是通过自有云盘/NAS 与随身本远程同步恢复到新电脑，均可直接继续用 Passkey 登录。

**怎么接入 Cloudflare R2 存储桶做远端备份？**  
在 **Pro** 方案下，于「同步盘管理 ➔ 配置云盘 / NAS 远端同步」的「同步协议」下拉框选择 **`通用 S3 兼容存储`**，填入你的 R2 S3 地址（`https://<账户ID>.r2.cloudflarestorage.com`）、区域填 `auto`，并粘贴 R2 API 读写令牌即可（详见 [Cloudflare R2 配置教程](docs/zh-CN/self-hosted-cloud-and-nas-sync.md)）。

**支持哪些操作系统与语言？**  
当前支持 **Windows 10 与 Windows 11（64 位 x64）**；首次安装启动会自动根据系统语言适配中文或英文界面，也可随时在软件内切换。

---

## 仓库说明与链接

DarkReef Browser 是提供永久免费档的闭源商业桌面软件。本仓库为官方公开文档与问题反馈仓库，用于提供官方使用教程（[docs/](docs/zh-CN/README.md)）、版本更新记录与 `SHA-256` 校验值（[CHANGELOG.md](CHANGELOG.md)）、安全架构边界与漏洞私密通报说明（[SECURITY.md](SECURITY.md)）、第三方开源组件声明（[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)）及用户问题反馈。

- **官方网站：** [https://darkreef.app/zh/](https://darkreef.app/zh/)
- **问题反馈与建议：** [提交 Issue](https://github.com/darkreef-app/darkreef-browser/issues/new/choose)
- **法律条款：** [服务条款](https://darkreef.app/zh/terms) · [隐私政策](https://darkreef.app/zh/privacy) · [14 天退款政策](https://darkreef.app/zh/refund)
- **安全联系：** `security@darkreef.app`
