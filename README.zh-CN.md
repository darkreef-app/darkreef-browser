<div align="center">
  <img src="assets/logo.png" alt="DarkReef Browser" width="76" height="76" />
  <h1>DarkReef Browser</h1>
  <p><strong>免注册、纯本地加密的防关联多开指纹浏览器</strong></p>
  <p>原生 C++ 定制 Chromium 内核 · 零厂商云端 · 内置小机器人与环境独立 Passkey · 加密快照与单号胶囊 · 自有 S3 / R2 / NAS 与跨机直连</p>
  <p>
    <a href="README.md">English</a> ·
    <strong>简体中文</strong> ·
    <a href="README.zh-TW.md">繁體中文</a>
  </p>
  <p>
    <a href="https://darkreef.app">官方网站</a> ·
    <a href="https://darkreef.app/download.html">下载最新版</a> ·
    <a href="docs/zh-CN/README.md">使用教程</a> ·
    <a href="SECURITY.md">安全说明</a> ·
    <a href="CHANGELOG.md">版本更新记录</a>
  </p>
</div>

---

## 为什么做纯本地指纹浏览器

常规指纹浏览器强制绑定中心化云端账号，将每个环境的 Cookie、保存的密码与扩展数据上传到厂商服务器。一旦厂商服务故障、云端泄露或账号受限，手头所有环境都会跟着停摆。

**DarkReef Browser 把所有环境与密钥彻底留在你自己的硬盘上：**

- **免注册、零厂商云端：** 安装后直接启动，无需手机号或邮箱注册。浏览器环境、Cookie、扩展状态、2FA 密钥与 Passkey 通行密钥全部只保存在本机。
- **日常运行零后台遥测：** 日常使用期间向 DarkReef 官方服务器发送 `0 字节` 后台流量；仅在你主动点击授权激活、下载内核或检查更新时发起单次请求（[SECURITY.md](SECURITY.md)）。
- **C++ 源码级定制 Chromium 内核：** 从底层原生合成自洽的 WebGL/WebGPU、音频、字体度量、Client Hints 与 WebRTC 代理绑定，按代理出口自动对齐对应国家/地区的时区与语言，无 JS 注入层篡改痕迹。

| 对比维度 | 传统云端指纹浏览器 | DarkReef Browser |
| :--- | :--- | :--- |
| **账号门槛** | 强制注册登录手机号 / 邮箱 | **免注册**，安装即用 |
| **Cookie 与扩展存储位置** | 自动上传保存至厂商云服务器 | **100% 本机硬盘** |
| **厂商服务器故障影响** | 无法登录、开窗同步卡死 | **零影响**，本机随时正常开窗 |
| **Passkey 通行密钥支持** | 落回系统 Windows Hello（绑死主板且多号易混） | **按环境独立加密接管，支持备份与跨电脑迁移** |
| **快照回滚与单号移交** | 依赖厂商云端分享或手动拷目录 | **定时加密快照、`.drfull` 全量导出与 `.drcap` 单环境独立密码胶囊** |
| **跨电脑同步方案** | 走厂商中心化云端中转 | **直传你自己的 Cloudflare R2 / S3 / WebDAV / NAS** 或内置点对点直连 |
| **日常后台上报流量** | 持续心跳与使用遥测 | **`0 字节`** |

---

## 核心特色功能

### 1. 浏览器原生标题栏「小机器人」与无痕画面扫 2FA
每个浏览器窗口右上角自带原生**小机器人助手**（属于浏览器内核原生界面而非网页扩展，零网页 DOM 脚本注入）。一键填入当前环境绑定的账号密码、将多平台资料折叠进自定义二级菜单，或直接从窗口渲染画面扫描网页上的 2FA 二维码录入并自动填 6 位离线动态验证码（支持多窗同步批量扫 2FA）。  
→ 详细教程：[**浏览器内置「小机器人」与画面扫 2FA 教程**](docs/zh-CN/built-in-assistant-and-2fa.md)

### 2. 环境独立「Passkey 通行密钥」（免系统 Windows Hello）
如今 Google、X、GitHub、Discord、Apple 及主流交易平台均已全面推广 Passkey 通行密钥。DarkReef 在内核底层直接接管网页与浏览器扩展的 Passkey，**不调用宿主系统 Windows Hello**，将每把密钥按环境与站点域名严格隔离存入各自密库；提供「每次确认 / 仅保存弹窗 / 静默介入」三档模式、多窗同步一键联动确认，并支持随加密胶囊、全量备份与云盘/远程通道跨电脑带走。  
→ 详细教程：[**环境独立「Passkey 通行密钥」专题教程**](docs/zh-CN/passkeys.md)

### 3. 本地「账号密库」与原生 Excel（`.xlsx`）批量管理
主界面内置与浏览器环境 1:1 自动对齐的本地加密账号密库，集中管理账密、离线 2FA 动态码、Passkey 与备注；支持自由增删拖拽自定义列（实时同步至小机器人菜单）、导出原生 `.xlsx` 表格批量编辑再导入，以及导出小巧的 `.drmeta` 加密密库备份包。  
→ 详细教程：[**本地「账号密库」与 Excel 批量管理教程**](docs/zh-CN/account-vault.md)

### 4. 本地加密存储、加密快照、全量导出（`.drfull`）与加密胶囊（`.drcap`）
日常可使用**普通存储**零输入打开窗口；设置加密主口令后即开启**本地加密存储**（每次关窗自动加密封存变更并清除磁盘明文残留，随时可无损退回普通存储）。支持**定时自动快照与防反悔精准回滚**、一键**全量导出（`.drfull`）**拷入 U 盘整机搬家，以及将任意单个环境独立密码封装为**加密胶囊（`.drcap`）**（默认连带该环境账号密库与 Passkey、默认自动剥离付费代理，免费版接收方也可直接导入且绝不覆盖现有环境）。  
→ 详细教程：[**本地加密、加密快照、全量导出与加密胶囊教程**](docs/zh-CN/local-encryption-and-offline-backup.md)

### 5. 自有云盘与 NAS 远端加密保存（Cloudflare R2 / S3 / 群晖 / 威联通）
系统强制先设置本机加密主口令方可开启远端同步，数据在本机加密为 `.vault.dat` 密文后直传**你自己掌控的** Cloudflare R2（下拉选「通用 S3 兼容存储」）、AWS S3、阿里云 OSS、MinIO 或群晖（Synology）、威联通（QNAP）等 WebDAV NAS，支持换机重装一键拉回与多机冲突双快照保护。  
→ 详细教程：[**自有云盘与 NAS 远端加密保存教程（含 R2 填法）**](docs/zh-CN/self-hosted-cloud-and-nas-sync.md)

### 6. 主力机 + 随身本「远程双通道」协同
出差用笔记本远程调取家里主力机环境，全程 `0 字节` 经过 DarkReef 服务器：既可使用**软件内置一键网页登录 Tailscale 实时直连**（免下载外部客户端、不安装虚拟网卡），也可走**自有云盘 / NAS 通道**（家里主力机关机同样可用）；随身本支持「保留到本地」与「用完自动清空（无痕出行归零粉碎）」双模式及随时踢线吊销。  
→ 详细教程：[**主力机 + 随身本「远程双通道」协同教程**](docs/zh-CN/dual-channel-remote-access.md)

### 7. 多窗口跨屏同步与本机浏览器迁移
支持在不同分辨率与缩放比例（混合 DPI）的多显示器间进行坐标归一化鼠键同步、顺序/随机文本粘贴、扩展弹窗与 Passkey 联动确认，并支持以只读方式从本机主流浏览器一键迁入既有环境。  
→ 详细教程：[**多窗口跨屏同步与本机浏览器迁移教程**](docs/zh-CN/multi-window-sync-and-migration.md)

---

## 官方使用教程总览

| 教程章节 | 内容简介 |
| :--- | :--- |
| [**快速上手指南**](docs/zh-CN/getting-started.md) | 免注册安装启动、内核下载与离线导入、代理时区自动对齐、新建第一个独立环境 |
| [**内置「小机器人」与画面扫 2FA**](docs/zh-CN/built-in-assistant-and-2fa.md) | 零网页注入一键填表、自定义二级分组菜单、屏幕直接扫 2FA 二维码与多窗批量扫码 |
| [**环境独立「Passkey 通行密钥」**](docs/zh-CN/passkeys.md) | 免 Windows Hello 接管网页与扩展通行密钥、三档介入模式、多窗联动与跨机加密迁移 |
| [**本地「账号密库」与 Excel 批量**](docs/zh-CN/account-vault.md) | 环境 1:1 密库、自定义拖拽列、原生 `.xlsx` 模板导入导出与 `.drmeta` 加密包 |
| [**本地加密、快照、全量导出与胶囊**](docs/zh-CN/local-encryption-and-offline-backup.md) | 关窗加密清残留、定时快照与精准回滚、`.drfull` 全量导出、`.drcap` 单环境加密胶囊、`.drmeta` / `.drset` |
| [**自有云盘与 NAS 远端加密保存**](docs/zh-CN/self-hosted-cloud-and-nas-sync.md) | Cloudflare R2（通用 S3 兼容存储）/ S3 / MinIO 与群晖 / 威联通 WebDAV 对照配置与冲突保护 |
| [**主力机 + 随身本「远程双通道」**](docs/zh-CN/dual-channel-remote-access.md) | 内置免网卡 Tailscale 直连 + 自有云盘双通道、随身码配对吊销、无痕出行自动清空 |
| [**多窗口跨屏同步与环境迁移**](docs/zh-CN/multi-window-sync-and-migration.md) | 混合 DPI 多显示器窗口同步器与本机主流浏览器只读一键迁移 |

---

## 获取软件与校验说明

DarkReef Browser 提供免注册即可长期使用的**永久免费档**，以及面向高频批量与跨机协同的专业版和工作室版。

- **最新正式版下载：** 请前往 [官方网站下载页 (darkreef.app)](https://darkreef.app/download.html) 或本仓库 [GitHub Releases](https://github.com/darkreef-app/darkreef-browser/releases) 获取最新签名安装包与离线内核包。
- **版本记录与 `SHA-256` 校验值：** 每个正式版本的完整更新说明与官方文件校验指纹均随版本公示于 [CHANGELOG.md](CHANGELOG.md) 及对应 Release 页面。

---

## 常见问题

**DarkReef Browser 免费吗？需要注册账号吗？**  
无需手机号或邮箱注册，安装后即可永久免费使用基础独立环境与完整防关联内核。各版本具体配额与付费方案详见 [官方网站 (darkreef.app)](https://darkreef.app)。

**我的环境、Cookie、2FA 密钥和 Passkey 存在哪里？**  
全部保存在你自己的本机磁盘，DarkReef 不设任何厂商用户云端。如果你启用远端保存或跨机协同，所有数据均先在本机用你的加密主口令封存后，直传你自己的 S3 / R2 存储桶、WebDAV / NAS 或同账号直连节点。

**在 DarkReef 里创建的 Passkey 通行密钥，换电脑或单独移交一个环境时能带走吗？**  
可以。因为通行密钥加密保存在每个环境自己的密库内而非绑死当前电脑 Windows Hello 主板，无论是导出单个环境的 `.drcap` 加密胶囊、导出 `.drmeta` / `.drfull` 备份包，还是通过自有云盘/NAS 与随身本远程同步恢复到新电脑，均可直接继续用 Passkey 登录。

**怎么接入 Cloudflare R2 存储桶做远端备份？**  
在「同步盘管理 ➔ 配置云盘 / NAS 远端同步」的「同步协议」下拉框选择 **`通用 S3 兼容存储`**，填入你的 R2 S3 地址（`https://<账户ID>.r2.cloudflarestorage.com`）、区域填 `auto`，并粘贴 R2 API 读写令牌即可（详见 [Cloudflare R2 配置教程](docs/zh-CN/self-hosted-cloud-and-nas-sync.md)）。

**支持哪些操作系统与语言？**  
当前支持 **Windows 10 与 Windows 11（64 位 x64）**；首次安装启动会自动根据系统语言适配中文或英文界面，也可随时在软件内切换。

---

## 仓库说明与链接

DarkReef Browser 是提供永久免费档的闭源商业桌面软件。本仓库为官方公开文档与问题反馈仓库，用于提供官方使用教程（[docs/](docs/zh-CN/README.md)）、版本更新记录与 `SHA-256` 校验值（[CHANGELOG.md](CHANGELOG.md)）、安全架构边界与漏洞私密通报说明（[SECURITY.md](SECURITY.md)）、第三方开源组件声明（[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)）及用户问题反馈。

- **官方网站：** [https://darkreef.app](https://darkreef.app)
- **问题反馈与建议：** [提交 Issue](https://github.com/darkreef-app/darkreef-browser/issues/new/choose)
- **安全联系：** `security@darkreef.app`
