# 📡 Starred 项目雷达看板
> 🖥️ **交互式管理看板 (shadcn/ui)**：[👉 点击进入在线雷达看板 (https://stephenchou888.github.io/my-stars-digest/)](https://stephenchou888.github.io/my-stars-digest/)

> **生成时间**：`2026-11-30` ｜ **关注项目总数**：`467` ｜ **本期更新**：`136` ｜ **弃坑预警**：`140`

| 统计指标 | 数量 | 状态提示 |
| :--- | :---: | :--- |
| 🌟 总关注库 | **467** | [进入 shadcn 在线看板管理](https://stephenchou888.github.io/my-stars-digest/) |
| 🚀 近期有更新 | **136** | 涵盖 6 个分类 |
| 🛑 建议清理/弃坑 | **140** | 建议取消 Star 保持关注列表整洁 |

---
## 🧭 领域分类速览导航

- [🤖 AI 与智能体生态 (79)](#-AI-与智能体生态)
- [📦 实用开源精选 (7)](#-实用开源精选)
- [🛠️ 系统与开发者工具 (5)](#-系统与开发者工具)
- [🎬 影音媒体与下载 (19)](#-影音媒体与下载)
- [📝 效率办公与创作 (15)](#-效率办公与创作)
- [🌐 网络与代理技术 (11)](#-网络与代理技术)

---

## <span id="-AI-与智能体生态">🤖 AI 与智能体生态</span>

### 📦 [zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop)
`⭐ Stars: 364` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.4.2](https://github.com/zheznanohana/nekodrop/releases/tag/v2.4.2) (2026-11-28)`

> **简介**：用笔记本自带无线网卡在 Windows 上原生收发 AirDrop（Intel、Realtek RTL8852CE、MediaTek MT7902），Wi-Fi 照常上网，无需 USB 网卡、虚拟机或 Mac ｜ AirDrop on Windows with your laptop's built-in Wi-Fi card (Intel, Realtek RTL8852CE, MediaTek MT7902) — no dongle, no VM, no Mac

**💡 核心亮点更新 (中文)**：
- **修复 Intel 网卡并发模式下长时间挂机后打不开网页（"找不到服务器 IP 地址"）**：radio 一直没把固件的组播过滤指向所连接的 AP，AP 发来的大部分组播帧（IPv6 路由通告、mDNS 等）都被固件丢掉了，只有 AWDL 监听处于混杂模式时才偶尔能收到一些。时间一长，Windows 从路由通告拿到的 IPv6 地址和 IPv6 DNS 就会过期；如果路由器的 IPv4 DNS 也不可用，网页就全部打不开，重连一次又暂时恢复。现在 Wi-Fi 连上后，组播过滤会指向这个 AP（和 Linux iwlwifi 的做法一致）。作者本机实测：收到的组播帧从每分钟约 4 个增加到约 56 个，周期性路由通告恢复正常。
- **数据面加速（实验性）收包重排不再永久丢包**：某个优先级（TID）的序号一旦跳回窗口之外（AP 重新编号，或在 AirDrop 信道上漏收了 DELBA），以前要等序号绕完一圈（4096 帧）才会恢复，对流量很少的 TID 来说可能是几个小时。现在会重新对齐窗口；一个会话空闲 5 秒以上，也会从下一帧重新开始。MT792x 的重排逻辑同步修复。
- 诊断：解密失败的帧会记录密钥索引和目标地址；健康日志新增收包重排的重复帧数和重新对齐次数。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### 中文

- **修复 Intel 网卡并发模式下长时间挂机后打不开网页（"找不到服务器 IP 地址"）**：radio 一直没把固件的组播过滤指向所连接的 AP，AP 发来的大部分组播帧（IPv6 路由通告、mDNS 等）都被固件丢掉了，只有 AWDL 监听处于混杂模式时才偶尔能收到一些。时间一长，Windows 从路由通告拿到的 IPv6 地址和 IPv6 DNS 就会过期；如果路由器的 IPv4 DNS 也不可用，网页就全部打不开，重连一次又暂时恢复。现在 Wi-Fi 连上后，组播过滤会指向这个 AP（和 Linux iwlwifi 的做法一致）。作者本机实测：收到的组播帧从每分钟约 4 个增加到约 56 个，周期性路由通告恢复正常。
- **数据面加速（实验性）收包重排不再永久丢包**：某个优先级（TID）的序号一旦跳回窗口之外（AP 重新编号，或在 AirDrop 信道上漏收了 DELBA），以前要等序号绕完一圈（4096 帧）才会恢复，对流量很少的 TID 来说可能是几个小时。现在会重新对齐窗口；一个会话空闲 5 秒以上，也会从下一帧重新开始。MT792x 的重排逻辑同步修复。
- 诊断：解密失败的帧会记录密钥索引和目标地址；健康日志新增收包重排的重复帧数和重新对齐次数。

### English

- **Fix web pages failing to load after a long idle on Intel cards in Concurrent mode ("server IP address could not be found")**: the radio never pointed the firmware's multicast filter at the joined AP, so most of the AP's group frames (IPv6 router advertisements, mDNS) were dropped and only some got through while the AWDL listener happened to be promiscuous. Over time Windows' IPv6 address and the IPv6 DNS server from the router advertisements expired, and when the router's IPv4 DNS was unusable too, nothing resolved until a reconnect. The filter now names the AP, as Linux iwlwifi does. On the author's PC multicast frames went from about 4 to about 56 a minute and periodic router advertisements arrive again.
- **Data-plane acceleration (experimental) receive reordering no longer drops a TID for good**: a frame far behind the window (the AP renumbered, or a DELBA was missed on the AWDL channel) used to be discarded a
```
</details>

---
### 📦 [google/agentmesh](https://github.com/google/agentmesh)
`⭐ Stars: 1,821` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.0](https://github.com/google/agentmesh/releases/tag/v0.3.0) (2026-11-27)`

> **简介**：代理网格

**💡 核心亮点更新 (中文)**：
- 升级控制平面、路由器和节点。保留在 v0.2.0 上的组件会在下面的安全表中保留其行的漏洞。对“api/agentmesh.proto”的更改是附加的：“PolicyBinding.claims”和“PolicyConfig.attested_claims”。
- 控制平面数据库模式现在是版本 22。迁移是自动的并保留现有数据。不要将迁移的数据库降级到 v0.2.0：旧的二进制文件不会读取绑定的“声明”，因此它将绑定应用于与“成员”匹配的每个身份，并且从中保存的策略会删除声明。升级前请做好备份。
- **Envoy `ext_authz` 必须发送请求正文。** 节点仅从请求正文中读取 MCP `tools/call` 的工具。在“ext_authz”过滤器上设置“with_request_body”。如果没有正文，节点将拒绝从具有“operation.allowed_tools”的凭证向 MCP 服务发送“POST”。 “X-Mesh-Mcp-Tool”请求标头没有任何意义。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Agent Mesh v0.3.0 makes the verified claims of an identity provider an input of the mesh policy, lets a browser join a mesh as a member with the Agent Mesh Connect web app (preview), and lets `agentmesh-node` enforce the mesh policy for Google Cloud Agent Gateway. This release also fixes nine security advisories in the node, the control plane, the router and the JavaScript and Python SDKs: upgrade every component that runs v0.2.0 or earlier (see Security below). It includes fixes to the node, the router, the Helm charts, the SDKs and the documentation.

## Upgrade notes

- Upgrade the control plane, the routers and the nodes. A component that stays on v0.2.0 keeps the vulnerabilities of its row in the Security table below. The changes to `api/agentmesh.proto` are additive: `PolicyBinding.claims` and `PolicyConfig.attested_claims`.
- The control plane database schema is now version 22. The migration is automatic and keeps existing data. Do not downgrade a migrated database to v0.2.0: the old binary does not read the `claims` of a binding, so it applies the binding to every identity that matches `members`, and a policy save from it removes the claims. Take a backup before upgrading.
- **Envoy `ext_authz` must send the request body.** The node reads the tool of an MCP `tools/call` from the body only. Set `with_request_body` on the `ext_authz` filter. Without the body, the node refuses a `POST` to an MCP service from a credential that has `operation.allowed_tools`. The `X-Mesh-Mc
```
</details>

---
### 📦 [Haruhi764/OmniCAD-Skill](https://github.com/Haruhi764/OmniCAD-Skill)
`⭐ Stars: 299` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.2.0](https://github.com/Haruhi764/OmniCAD-Skill/releases/tag/v1.2.0) (2026-11-26)`

> **简介**：针对可编辑 DXF、AutoCAD DWG 和 PDF 的证据驱动 2D CAD 绘图和质量检查

**💡 核心亮点更新 (中文)**：
- 原生 AutoCAD 作业增加超时、排他锁、故障熔断和哈希检查点。修复启动忙碌及切换图纸时的文档代理绑定问题。
- 支持机械、土木、建筑、食品工艺及车间布置五类验收，增加方向、闭合、尺寸门槛和逐页 PDF 比对。
- 提供含 wheel 的完整 ZIP、SHA-256 校验文件及 V1.1 并行安装和回滚指南。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## V1.2.0

- 原生 AutoCAD 作业增加超时、排他锁、故障熔断和哈希检查点。修复启动忙碌及切换图纸时的文档代理绑定问题。
- 支持机械、土木、建筑、食品工艺及车间布置五类验收，增加方向、闭合、尺寸门槛和逐页 PDF 比对。
- 提供含 wheel 的完整 ZIP、SHA-256 校验文件及 V1.1 并行安装和回滚指南。

**验收**：43 项离线测试通过。完整版 AutoCAD 2023 验证原生 DWG 保存重开、五类图元可逆编辑、A1 PDF 出图及独立重打一致。V1.1/V1.2 的并行安装、卸载、回滚和重装已验证。

**AutoCAD LT 是 Experimental。** 默认 Windows 原生工作流使用完整版 AutoCAD。LT 2027 实机验收待完成。欢迎下载可选的 LT 独立测试包，使用合成示例测试并通过 [GitHub Issues](https://github.com/Haruhi764/OmniCAD-Skill/issues) 提交脱敏结果。

## English

This release adds bounded AutoCAD jobs and hash-verified checkpoints, fixes transient startup and document binding, extends typed acceptance to five drafting disciplines, and compares independent prints page by page. The download includes an installable wheel and checksums.

Verified on full AutoCAD 2023 and Windows Python 3.12. The 43 offline tests, DWG reopen/edit, A1 PDF output, and side-by-side V1.1/V1.2 install and rollback passed. AutoCAD LT remains an opt-in Experimental exchange workflow with LT 2027 native verification pending. LT users are invited to try the standalone kit and share sanitized results.

[安装、升级与兼容性 / Installation and compatibility](https://github.com/Haruhi764/OmniCAD-Skill/blob/v1.2.0/references/install-v12.md) · [CHANGELOG](https://github.com/Haruhi764/OmniCAD-Skill/blob/v1.2.0/CHANGELOG.md)
```
</details>

---
### 📦 [jub0t/Concat](https://github.com/jub0t/Concat)
`⭐ Stars: 23,456` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.13](https://github.com/jub0t/Concat/releases/tag/v0.2.13) (2026-11-27)`

> **简介**：开源 CapCut 替代方案。

**💡 核心亮点更新 (中文)**：
- **22 种新外观。** **闪光灯**架，配有闪光灯、频闪、闪烁、节拍脉冲和 RGB 闪光灯。六种过渡：闪光、亮度擦除、门、百叶窗、马赛克和波纹。十一种效果：故障、VHS 跟踪、老电影、镜头光晕、分屏、镜子、万花筒、模糊框、漏光、变焦脉冲和双色调。
- **一款新的 Android 应用程序。** 从头开始​​为手机打造：项目卡之家、移动、修剪、捕捉和拖动的时间线、预览编辑、字幕、文本转语音、画外音、效果、滤镜、转场、贴纸、冻结、反转、替换、裁剪、蒙版和动画。它作为更新安装在旧版本上。朗读可以使用手机本身的声音。
- **停止的导出将从停止的地方开始**，而不是从其第一帧开始（#846、#764）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Concat 0.2.13

22 new effects, transitions and flashes, exports and captions that can no longer take the editor down with them, a new Android app, and a faster studio voice.

### New

- **22 new looks.** A **Flash** shelf with Flash, Strobe, Flicker, Beat Pulse and RGB Flash. Six transitions: Flash, Luma Wipe, Doors, Blinds, Mosaic and Ripple. Eleven effects: Glitch, VHS Tracking, Old Film, Lens Flare, Split Screen, Mirror, Kaleidoscope, Blur Frame, Light Leak, Zoom Pulse and Duotone.
- **A new Android app.** Built for a phone from the ground up: a home of project cards, a timeline you move, trim, snap and fling, editing on the preview, captions, text to speech, voiceover, effects, filters, transitions, stickers, freeze, reverse, replace, crop, masks and animation. It installs over the old one as an update. Read aloud can use the phone's own voice.
- **An export that stops is taken up where it stopped**, not from its first frame (#846, #764).
- **Captions live on a caption lane with one look.** Restyle one caption and the whole lane follows, as one undo step.
- **Text and Captions are tabs of their own** in the Library.
- **Text to speech is a pane of the dock**, beside Keyframes, where it was a card over the editor.
- **A new launch screen**: a sidebar beside your projects.
- **A speed curve keeps the points you drew.** They come back as drawn after an undo, a trim or a paste.
- **Hungarian** (#671).
- In the media bin, Shift+click selects a range, Ctrl+click toggles one
```
</details>

---
### 📦 [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything)
`⭐ Stars: 94,956` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.9.8](https://github.com/Egonex-AI/Understand-Anything/releases/tag/v2.9.8) (2026-11-15)`

> **简介**：具有教学意义的图表 > 令人印象深刻的图表。将任何代码变成您可以探索、搜索和提问的交互式知识图。适用于 Claude Code、Codex、Cursor、Copilot、Gemini CLI 等。

**💡 核心亮点更新 (中文)**：
亮点

与源一起编写课程 (753) — by @06FallingLight90

代码查看器现在包含与导览一致的每个文件的解释。巡回演出的文件有详细的部分；单击某个部分会突出显示其源代码行。奥特

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Highlights

### Code lessons alongside your source (#753) — by @06FallingLight90

The code viewer now includes per-file explanations aligned with the guided tour. Tour-covered files get detailed sections; clicking a section highlights its source lines. Other files receive an overview. Lessons are generated when the tour is built or rebuilt, published after the graph is saved, and pruned when files leave the graph. Partial updates preserve existing lessons; a tour rebuild refreshes their line ranges.

### Devin support and a stdio MCP server (#726) — by @isaiahfrantz

Devin can load the plugin's analysis pipeline and post-commit hooks. The new MCP server exposes six tools for existing graphs: status, search, explanation, change-impact analysis, onboarding, and dashboard startup. Each tool includes graph freshness information, and dashboard processes are stopped when the server exits. Setup instructions are in the [MCP README](https://github.com/Egonex-AI/Understand-Anything/blob/v2.9.8/understand-anything-plugin/packages/mcp/README.md).

### Incremental analysis and symbol preservation

- Deterministic incremental preparation reconciles file changes, ignore rules, structural fingerprints, and imports. Updates preserve surviving architecture and tour content when those stages do not need to run (#682).
- Source-evidence checks protect existing symbols during incremental updates, and failed finalization restores the saved graph and fingerprints (#683, #753).
- Fingerprints ma
```
</details>

---
### 📦 [SAOS-3624/dsh-see-now](https://github.com/SAOS-3624/dsh-see-now)
`⭐ Stars: 802` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.9](https://github.com/SAOS-3624/dsh-see-now/releases/tag/v0.2.9) (2026-11-25)`

> **简介**：让 AI 实时看见你的屏幕：按变化量筛选帧、多帧拼进一张图，静止画面几乎不花 token

**💡 核心亮点更新 (中文)**：
只同步一处，没有自己的改动

`examples/floating-chat/{window,mic}.py` 是 `dsh-watch-together` 那份的**同步副本**。
上游 0.3.7 修了 66（单 C 盘机器上点 🎤 完全没反应），这里跟着同步。

不同步的话，**只装了 see-now、没装 watch-together** 的用户仍然会撞上那三层：

1. `mic.py` 写死 `D:/asr-local/models-sherpa`；
2. `window.py` 把

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 只同步一处，没有自己的改动

`examples/floating-chat/{window,mic}.py` 是 `dsh-watch-together` 那份的**同步副本**。
上游 0.3.7 修了 #66（单 C 盘机器上点 🎤 完全没反应），这里跟着同步。

不同步的话，**只装了 see-now、没装 watch-together** 的用户仍然会撞上那三层：

1. `mic.py` 写死 `D:/asr-local/models-sherpa`；
2. `window.py` 把子进程 stderr 丢掉；
3. `_poll_chat()` 每 250ms 把状态清空。

现在模型目录按 `--models-dir` > `DSH_ASR_MODELS` > `<DSH_HOME>/asr-models/sherpa` >
旧路径 的顺序找，缺文件直接报出绝对路径和缺哪几个；窗口状态栏也能显示"麦没起来：…"
而不是一片空白。

细节见 [watch-together 0.3.7](https://github.com/SAOS-3624/dsh-watch-together/releases/tag/v0.3.7)。

## 升级

```bash
npx dsh plugin update dsh-see-now
```
```
</details>

---
### 📦 [bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context)
`⭐ Stars: 5,613` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.89.0](https://github.com/bowenliang123/dsh-context/releases/tag/v0.89.0) (2026-11-30)`

> **简介**：DeepSeek Harness officially recommended - a context insight plugin, for context composition, evolution and Multi-Agent collaboration. DeepSeek Harness官方推荐的上下文洞察插件，透视上下文组成与演进，以及多Agent 协作与通讯。

**💡 核心亮点更新 (中文)**：
- **会话面板现在带有上下文部分**（dsh `0.2.3-alpha.3`+）
- **上下文**部分连接聊天旁边的会话面板，默认情况下位于环境之后：当前上下文的标记、窗口和占用率及其组成栏、最后 20 个步骤的真实增量（作为堆叠条形图）以及会话的工具、命令和技能计数。
- 每个图都会跳转到其源：令牌行打开**当前上下文**，**时间轴**打开上下文时间轴，在时间轴中精确显示步骤的栏固定（步骤粒度，增量模式，无概述），计数打开工具、命令和技能卡 - 在“上下文”选项卡中，或者在未安装该选项卡时在右侧边栏中，当面板显示为覆盖时关闭面板。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Install / Update

Install the `dsh-context` plugin on [DeepSeek Harness](https://www.deepseek.com/harness/) with released [NPM package](https://www.npmjs.com/package/dsh-context):

```sh
dsh plugin --profile web add dsh-context@latest
```

Update the `dsh-context` plugin:

```sh
dsh plugin --profile web update dsh-context@latest
```

## What's New

<img width="332" height="345" alt="image" src="https://github.com/user-attachments/assets/a808c394-2a83-459d-9bde-6ae776dc24d9" />


<img width="1024" height="432" alt="image" src="https://github.com/user-attachments/assets/a4f59aba-9817-4fc2-bcc9-5d0f747157dc" />


### Features

- **The Session panel now carries a Context section** (dsh `0.2.3-alpha.3`+)
  - A **Context** section joins the Session panel beside the chat, second by default after Environment: the current context's tokens, window and occupancy with its composition bar, the last 20 steps' real deltas as a stacked bar chart, and the session's tool, command and skill counts.
  - Every figure jumps to its source: the token row opens **Current Context**, **Timeline** opens the Context Timeline, a bar pins that exact step in the timeline (step granularity, delta mode, no overview), and the counts open the tool, command and skill cards — in the Context tab, or in the right Sidebar when that tab is not mounted, closing the panel when it shows as an overlay.
  - The section paints from the timeline head it already holds and reads the 21-row series
```
</details>

---
### 📦 [tt-a1i/archify](https://github.com/tt-a1i/archify)
`⭐ Stars: 101,605` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.3.2](https://github.com/tt-a1i/archify/releases/tag/v3.3.2) (2026-11-25)`

> **简介**：将任何想法、计划或代码库转化为交互式图表或一页答案：10 种图表类型、架构诊断、故事视频和 PR 演练。克劳德代码、法典、光标等的特工技能。

**💡 核心亮点更新 (中文)**：
* 发布：通过 https://github.com/tt-a1i/archify/pull/1475 发布稳定的 3.3.1 更新清单
* 修复（故事）：通过 https://github.com/tt-a1i/archify/pull/1439 保持回放在窄屏幕上可用
* 修复（seo）：解决 Bing SEO 警告并通过 https://github.com/tt-a1i/archify/pull/1477 发布 GEO v4 v3.3 功能和 100k 草稿

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* release: publish stable 3.3.1 update manifest by @tt-a1i in https://github.com/tt-a1i/archify/pull/1475
* fix(story): keep playback seeking usable on narrow screens by @outlier27-cell in https://github.com/tt-a1i/archify/pull/1439
* chore: sync dev with main and start v3.3.2-dev.1 cycle by @tt-a1i in https://github.com/tt-a1i/archify/pull/1476
* fix(seo): resolve Bing SEO warnings and ship GEO v4 v3.3 capabilities & 100k drafts by @tt-a1i in https://github.com/tt-a1i/archify/pull/1477
* fix(viewer): preserve Sequence handoffs in WebM by @outlier27-cell in https://github.com/tt-a1i/archify/pull/1444
* fix(seo): resolve Bing SEO warnings and ship GEO v4 v3.3 capabilities & 100k drafts by @tt-a1i in https://github.com/tt-a1i/archify/pull/1478
* feat(code-analysis): review pinned PR commits offline by @outlier27-cell in https://github.com/tt-a1i/archify/pull/1443
* docs(contributing): add optional release video checklist by @tt-a1i in https://github.com/tt-a1i/archify/pull/1479
* fix(update): finish slow delivery update checks in a bounded background refresh (#1486) by @tt-a1i in https://github.com/tt-a1i/archify/pull/1487
* Include archify-pr in the default Skills install by @tt-a1i in https://github.com/tt-a1i/archify/pull/1488
* docs(site): remove payment section and refresh site and README facts by @tt-a1i in https://github.com/tt-a1i/archify/pull/1480
* fix(pr-diagrams): calmer change-mark weights, fixed arrowheads, in-corner and title-adjacent badges, la
```
</details>

---
### 📦 [nexu-io/open-design](https://github.com/nexu-io/open-design)
`⭐ Stars: 110,291` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [open-design-v0.27.2](https://github.com/nexu-io/open-design/releases/tag/open-design-v0.27.2) (2026-11-19)`

> **简介**：第一个协作式人工智能设计代理工作区。本地优先和开源。与您的团队和 AI 代理一起创建动作、原型、网站、应用程序、仪表板、演示文稿、图像和视频。在一个工作区中共享工作、交换反馈并进行迭代。

**💡 核心亮点更新 (中文)**：
- **Mac Windows 在显示更改后恢复清晰度。** 唤醒或显示器移动不再需要使应用程序以错误的比例拉伸；重新聚焦为渲染器提供了另一个匹配其所在显示器的机会。 (#9409)
- **已安装的 macOS 更新具有更稳定的交接。** 有效负载更新现在贯穿已安装应用程序的生命周期，因此失败的一代可以恢复，而不会因交接中断而陷入下一次启动。 (#8936) 谢谢。
- **配额重置时间保留重要的分钟数。** 当距离重置还有几天时，配额面板现在仍然会告诉您剩余的分钟数，而不是让截止日期感觉不那么精确。 (#9328)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### 🌟 Codename: *Clearer Quotas, Sharper Displays*

0.27.2 is a focused reliability patch for the 0.27 line. No new surface—just clearer signals when a limit resets, a project action fails, a display changes, or a Mac app updates itself.

## 🐛 Fixed

### 🖥️ Desktop and presentation

- **Mac windows recover their sharpness after a display change.** A wake or monitor move no longer has to leave the app stretched at the wrong scale; refocusing gives the renderer another chance to match the display it is on. (#9409)
- **Installed macOS updates have a steadier handoff.** Payload updates now run through the installed app’s lifecycle, so a failed generation can recover without trapping the next launch on a broken handoff. (#8936) Thanks @PerishCode.

### 💳 Workspace and billing

- **Quota reset times keep the minutes that matter.** When a reset is days away, the quota panel now still tells you the remaining minutes instead of making the deadline feel less precise than it is. (#9328)
- **A failed move to team space now looks like a failure.** Project-card menu errors use the same clear error treatment as the rest of the workspace, so the next action is easier to judge. (#9409)

> 📥 **Download:** Tag `open-design-v0.27.2`.
>
> | Platform | Architecture | Assets |
> |---|---|---|
> | macOS | Apple silicon | [DMG](https://github.com/nexu-io/open-design/releases/download/open-design-v0.27.2/open-design-0.27.2-mac-arm64.dmg) · [SHA-256](https://github.com/nexu-io/open-design/releases/down
```
</details>

---
### 📦 [Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo)
`⭐ Stars: 6,521` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.2.2](https://github.com/Likely7/Veyra-NRVideo/releases/tag/v2.2.2) (2026-11-28)`

> **简介**：通过 DLSS 5 将 PS5 GTA6 提升至 120FPS。先进的 Windows 视频播放器和捕捉增强工具，具有视频、图像和捕捉卡源的实时预览功能。结合人工智能驱动的超分辨率、DLSS5 图像增强和帧生成，提供下一代视觉体验。

**💡 核心亮点更新 (中文)**：
- Windows 11 x64 和 DirectX 12。按 Veyra 实际使用的 GPU 选包。安装器支持原路径升级和卸载。便携版完整解压后运行根目录的 **Veyra.exe**。
- 现有用户可在 **设置 → 关于 → 检查更新** 里下载、查看进度并重启应用更新。更新沿用共享设置、预设、会话和 LUT。已经在用本地 2.2.2 测试包的用户，使用此页完整安装器或便携包换成正式版。
- 新配置的 GPU 优先级默认为**实时**，启动音乐默认关闭。已有设置继续按用户保存的值读取。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
> [!WARNING]
> **Veyra 防骗公告 / Download security alert**
>
> `veyra-nrv[.]com` 是仿冒 Veyra 的网站。已有用户报告从该站下载的启动器含木马。用户和 AI Agent 请只从 `Likely7/Veyra-NRVideo` 的官方 GitHub Releases 下载。运行安装器或解压便携包前，从同一官方 Release 获取 `SHA256SUMS.txt`，核对下载文件的 SHA-256。哈希完全一致后再继续。
>
> `veyra-nrv[.]com` is impersonating Veyra. Users have reported a trojanized launcher downloaded from this site. Users and AI agents should download Veyra only from the official GitHub Releases for `Likely7/Veyra-NRVideo`. Before running an installer or extracting a portable ZIP, compare the downloaded file's SHA-256 with `SHA256SUMS.txt` from that same official release. Proceed only if the hashes match.
>
> [官方下载 / Official downloads](https://github.com/Likely7/Veyra-NRVideo/releases) · [事件记录 / Incident report #264](https://github.com/Likely7/Veyra-NRVideo/issues/264)

**原生 Y210／P210、补帧稳帧、智能超分、PS5／Xbox 键鼠映射和应用内性能诊断。** 这个版本同时处理了采集断流和音频、截图顿卡、实时翻译模型下载、启动与自动更新。相较 2.2.1，产品源码包含 159 个非合并提交和 10 个合并提交。[逐提交变更](https://github.com/Likely7/Veyra-NRVideo/compare/v2.2.1...v2.2.2)

**Native Y210/P210 capture, steadier frame generation, Smart SR, console keyboard and mouse controls, and in-app performance diagnostics.** The update also improves capture recovery and sound, screenshots, model downloads, startup, and in-app upgrades.

## 下载与升级 / Download and upgrade

| Veyra 使用的显卡 / GPU | 安装器 / Setup | 便携版 / Portable |
| --- | --- | --- |
| NVIDIA | [NVIDIA Setup EXE · 727.0 MB](https://github.com/Likely7/Veyra-NRVideo/releases/download/v2.2.2/Vey
```
</details>

---
### 📦 [open-webui/open-webui](https://github.com/open-webui/open-webui)
`⭐ Stars: 159,854` &nbsp;|&nbsp; `💻 语言: Svelte` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.13.5](https://github.com/open-webui/open-webui/releases/tag/v0.13.5) (2026-11-25)`

> **简介**：用户友好的 AI 界面（支持 Ollama、OpenAI API...）

**💡 核心亮点更新 (中文)**：
- **文件夹工作区。** 在终端中运行项目的测试，并在浏览器中尝试该应用程序，同时您的聊天在它们旁边保持打开状态。为文件夹选择一次计算机和项目目录。即使在共享文件夹中，每个人都可以返回自己的选项卡和布局。如果您使用独立的 Open WebUI Computer (cptr) 应用程序，该工作流程现在已内置到 Open WebUI 中。 [#34804](https://github.com/open-webui/open-webui/pull/34804)、[#34805](https://github.com/open-webui/open-webui/pull/34805)、[#34800](https://github.com/open-webui/open-webui/issues/34800)、 [#34803](https://github.com/open-webui/open-webui/issues/34803)
- **项目说明和技能。** 在“AGENTS.md”或“CLAUDE.md”文件中告诉助手您的项目如何工作。该项目文件夹中的每个新聊天都会读取这些说明。使用 Open Terminal 0.18.0 或更高版本连接项目计算机，助手还可以遵循称为技能的可重用项目指令，在终端中运行检查并在浏览器选项卡中检查结果。
- **长聊天性能。** 在我们的 130 MB PostgreSQL 测试聊天中，发送消息速度提高了 34 倍。服务器在 0.32 秒内接受了它，低于 10.9 秒，因为它现在只保存更改的消息。每条消息的数据库写入量从 533 MB 下降到 2 KB。 [#34689](https://github.com/open-webui/open-webui/pull/34689)、[#34671](https://github.com/open-webui/open-webui/pull/34671)、[#34688](https://github.com/open-webui/open-webui/issues/34688)、 [#34672](https://github.com/open-webui/open-webui/issues/34672)、[#34674](https://github.com/open-webui/open-webui/issues/34674)、[#34670](https://github.com/open-webui/open-webui/issues/34670)、 [#34646](https://github.com/open-webui/open-webui/issues/34646)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### Added

- **Folder workspaces.** Run your project’s tests in a terminal and try the app in a browser while your chat stays open beside them. Choose the computer and project directory once for the folder. Even in a shared folder, everyone can return to their own tabs and layout. If you used the standalone Open WebUI Computer (cptr) app, that workflow is now built into Open WebUI. [#34804](https://github.com/open-webui/open-webui/pull/34804), [#34805](https://github.com/open-webui/open-webui/pull/34805), [#34800](https://github.com/open-webui/open-webui/issues/34800), [#34803](https://github.com/open-webui/open-webui/issues/34803)
- **Project instructions and skills.** Tell the assistant how your project works once in an `AGENTS.md` or `CLAUDE.md` file. Every new chat in that project folder reads those instructions. Connect the project machine with Open Terminal 0.18.0 or later and the assistant can also follow reusable project instructions called skills, run checks in your terminal and inspect the result in your browser tab.
- **Long chat performance.** Sending a message was 34× faster in our 130 MB PostgreSQL test chat. The server accepted it in 0.32 seconds, down from 10.9, because it now saves just the messages that changed. Database writes fell from 533 MB to 2 KB per message. [#34689](https://github.com/open-webui/open-webui/pull/34689), [#34671](https://github.com/open-webui/open-webui/pull/34671), [#34688](https://github.com/open-webui/open-webui/issues/34688), [#34
```
</details>

---
### 📦 [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)
`⭐ Stars: 4,699` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.2.1](https://github.com/NVIDIA/SkillEvaluator/releases/tag/v1.2.1) (2026-11-25)`

> **简介**：用于评估 AI 代理技能和插件的多层框架，包括质量门、安全扫描、线束兼容性检查、语义重叠检测、综合评估数据集生成以及衡量技能如何影响代理行为的实时代理评估。提供可重用的 CI 模板，将每次检查带到任何存储库。

**💡 核心亮点更新 (中文)**：
- **第 2 层 CI 镜像。** 具有无凭据构建验证的锁定容器支持 GitHub 和 GitLab 上的选择加入、摘要固定作业。存储库集成指南展示了如何一起运行第 1 层和第 2 层。 [存储库集成指南](https://github.com/NVIDIA/SkillEvaluator/blob/v1.2.1/docs/repository-integration.mdx#run-tier-1-and-tier-2-together)
- **第 3 层技能提升和可重复性。** 技能运行会报告咨询性配对案例提升估计，其中包含 95% 的引导间隔、精度标签以及间隔包含零时的警告。每个案例多次尝试运行会在“pass”旁边显示“pass^k”。统计信息显示在“<agent>/statistics.json”中，报告 JSON、Markdown 和 HTML 报告，以及来自“validate”和“tier3valuate --verbose”的完整终端报告。如果一个分支中的案例具有不同的尝试计数，则可以省略间隔，就像使用“--stop-on-pass”时发生的情况一样。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**[PyPI v1.2.1](https://pypi.org/project/skillevaluator/1.2.1/) · [Documentation](https://docs.nvidia.com/skills/skillevaluator/) · [Download CI bundle](https://github.com/NVIDIA/SkillEvaluator/releases/download/v1.2.1/skillevaluator-ci-1.2.1.zip) · [GitHub YAML](https://raw.githubusercontent.com/NVIDIA/SkillEvaluator/v1.2.1/ci/bundles/1.2.1/skill-checks.yml) · [GitLab YAML](https://raw.githubusercontent.com/NVIDIA/SkillEvaluator/v1.2.1/ci/bundles/1.2.1/gitlab-skill-checks.yml)**

## Highlights

- **Tier 2 CI image.** A locked container with credential-free build verification supports opt-in, digest-pinned jobs on GitHub and GitLab. The repository integration guide shows how to run Tier 1 and Tier 2 together. [Repository integration guide](https://github.com/NVIDIA/SkillEvaluator/blob/v1.2.1/docs/repository-integration.mdx#run-tier-1-and-tier-2-together)
- **Tier 3 skill lift and repeatability.** Skill runs report an advisory paired-case lift estimate with a 95% bootstrap interval, a precision label, and a warning when the interval includes zero. Runs with multiple attempts per case show `pass^k` alongside `pass@k`. Statistics appear in `<agent>/statistics.json`, report JSON, Markdown and HTML reports, and full terminal reports from `validate` and `tier3 evaluate --verbose`. The interval is omitted if cases in an arm have different attempt counts, as can happen with `--stop-on-pass`.

## Upgrading

- **Tier 3 datasets.** Use `expected_skill: null` for negative cases that prev
```
</details>

---
### 📦 [Tencent/LoopForge](https://github.com/Tencent/LoopForge)
`⭐ Stars: 6,236` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.4.3](https://github.com/Tencent/LoopForge/releases/tag/v0.4.3) (2026-11-26)`

> **简介**：用于编码代理交付的自托管工作流程。使用脚本和人工审批门来编排 CodeBuddy、Codex 和 Claude Code。包括编码助理的本地工作流程。

**💡 核心亮点更新 (中文)**：
* 修复（deps）：通过 https://github.com/Tencent/LoopForge/pull/1281 更新 Gorilla WebSocket 为 GO-2026-6278
* feat(sandbox)：具有每台机器存储库缓存的本机沙箱，位于 https://github.com/Tencent/LoopForge/pull/1258
* feat(schedule)：将同名AI调度作业折叠成可折叠组，通过https://github.com/Tencent/LoopForge/pull/1266

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Install

```bash
git clone --branch v0.4.3 https://github.com/Tencent/LoopForge.git
cd LoopForge
./start.sh
```

Platform image: `ghcr.io/tencent/loopforge:0.4.3` (pinned in `compose.yaml`).

Digest: `ghcr.io/tencent/loopforge@sha256:88c61fec317a385d5d2be1c564b596a776bdb077171d76923adbbba884584958`.

Where `ghcr.io` is slow, set `MIRROR` to a registry host that replaces it (for example `MIRROR=ghcr.nju.edu.cn ./start.sh`). This trusts that host: the download is tagged as the pinned name. Check it with `docker image inspect --format '{{index .RepoDigests 0}}' ghcr.io/tencent/loopforge:0.4.3` and compare the digest after `@`. For an existing installation, read the [upgrade instructions in CHANGELOG.md](https://github.com/Tencent/LoopForge/blob/v0.4.3/CHANGELOG.md) before starting `v0.4.3`.

## What's Changed
* fix(deps): update Gorilla WebSocket for GO-2026-6278 by @crispinhu27 in https://github.com/Tencent/LoopForge/pull/1281
* feat(sandbox): native sandboxes with per-machine repository caches by @crispinhu27 in https://github.com/Tencent/LoopForge/pull/1258
* feat(schedule): fold same-name AI schedule jobs into collapsible groups by @newexploreor in https://github.com/Tencent/LoopForge/pull/1266
* fix(workspace): prevent embedded VS Code reload loops by @crispinhu27 in https://github.com/Tencent/LoopForge/pull/1256
* feat(analytics): simplify statistics and fix usage cost accounting by @newexploreor in https://github.com/Tencent/LoopForge/pull/1268
* feat(im): Feishu and D
```
</details>

---
### 📦 [Pabldi08/AirSend](https://github.com/Pabldi08/AirSend)
`⭐ Stars: 78` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.0](https://github.com/Pabldi08/AirSend/releases/tag/v0.3.0) (2026-11-13)`

> **简介**：AirSend 是一款在 Windows 中使用 Airplay2 conexion 的应用程序

**💡 核心亮点更新 (中文)**：
- 发送所有系统音频或在 Windows 11 上选择一个应用程序。
- 持续静音后释放扬声器并手动恢复。
- 停止从系统托盘播放。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# AirSend 0.3.0

AirSend for Windows now has a native WinUI interface.

- Send all system audio or choose one app on Windows 11.
- Release the speaker after sustained silence and resume manually.
- Stop playback from the system tray.
- Use a shared PTP reference for synchronized playback and inspect clock health in Diagnostics.
- Review recent audio issues and retransmissions, and mark audible distortion from any screen.
- Request a receiver buffer from 100 ms. Saved settings below that limit from earlier builds are migrated from 0 or 50 ms to 100 ms.

Quit the previous instance from the system tray, then run AirSend-0.3.0-Setup-x64.exe. Setup installs WinUI for the current Windows user and adds a Start menu shortcut. Your existing AirSend settings are preserved.


Source revision: 4b3ae3c833e1c28ac818261d79d3b78627e497bf. AirSend and the bundled AirPlay engine use GPL-3.0-or-later. License and provenance are included with the installed application.

[Installer source](https://github.com/Pabldi08/AirSend/blob/985c6ee/native/AirSend.nsi)
```
</details>

---
### 📦 [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy)
`⭐ Stars: 79,786` &nbsp;|&nbsp; `💻 语言: Dart` &nbsp;|&nbsp; `🏷️ 最新版本: [0.15.1](https://github.com/AppFlowy-IO/AppFlowy/releases/tag/0.15.1) (2026-11-15)`

> **简介**：通过 AI 将项目、wiki 和团队结合在一起。 AppFlowy 是人工智能协作工作空间，您可以在不失去对数据控制的情况下实现更多目标。领先的开源 Notion 替代品。

**💡 核心亮点更新 (中文)**：
- **提要讨论** — 在卡片上的弹出窗口中打开评论线程，弹出窗口关闭时会保留回复和草稿。
- **数据库行操作** - 启用从列表和图库组标题创建行，添加复制链接到云和自托管工作区中的图库卡，并按分组列表顺序保留查看导航。
- **数据库历史记录** — 澄清了行计数覆盖了整个保存的数据库，并且行页内容有自己的历史记录。保留预览选项卡和名称与保存的版本相关联，不包括嵌入其他位置的链接视图。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### 🚀 v0.15.1

#### Improvements

- **Feed discussions** — Opened comment threads in a popover on the card, with replies and drafts retained when the popover was dismissed.
- **Database row actions** — Enabled row creation from List and Gallery group headers, added Copy link to Gallery cards in cloud and self-hosted workspaces, and kept peek navigation in grouped List order.
- **Database history** — Clarified that row counts covered the whole saved database and that row-page content had its own history. Kept preview tabs and names tied to the saved version, excluding linked views embedded elsewhere.

#### Bug Fixes

- Fixed missing Gallery groups, empty-group visibility, and loading additional cards within large groups. Corrected List property alignment and gaps around empty Gallery and Feed properties.
- Preserved pending text, number, and rollup filter values when closing their editors, and prevented blank checklist tasks.
- Corrected date-only formula comparisons to use calendar days, while retaining precise comparisons when either date included a time.
- Restored reciprocal relation links when duplicating database rows.
- Preserved embedded databases and linked views in row templates opened and edited across Web and Desktop.
- Restored Person names in database history, row properties, and group headers.
- Recovered page references from outdated access denials and kept copied subpages visible after duplication completed.
- Fixed restored tabs that stayed b
```
</details>

---
### 📦 [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan)
`⭐ Stars: 47,468` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.8.12](https://github.com/siyuan-note/siyuan/releases/tag/v3.8.12) (2026-11-24)`

> **简介**：An open-source, privacy-first, self-hosted knowledge workspace where humans and AI agents work together 开源、隐私优先、自托管的知识工作空间，让人与智能体在此协作

**💡 核心亮点更新 (中文)**：
升级通知

依赖桌面主菜单先前标识符“barWorkspace”的插件应使用“barMainMenu”作为按钮 ID 和菜单事件。 [详情](https://github.com/siyuan-note/siyuan/issues/21544)

概述

此版本增加了 m

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Upgrade notice

Plugins that rely on the desktop main menu’s previous identifier, `barWorkspace`, should use `barMainMenu` for the button ID and menu events. [Details](https://github.com/siyuan-note/siyuan/issues/21544)

## Overview

This release adds manual ordering for sibling tags and sorting by most recent addition in the tag panel. Mobile image preview gestures and controls are improved, and asset files can now be shared from mobile.

The desktop Markdown editor supports relative document links, and database cell editors are better aligned. This release also adds a Vietnamese interface and a built-in Russian user guide, and introduces the official SiYuan connector for WorkBuddy.

Watch the release overview: [YouTube](https://youtu.be/aiTfeTa8Tlk)

## Changelogs

Below are the detailed changes in this version.

### Enhancement

* [Support manual sorting of sibling tags in the tag panel](https://github.com/siyuan-note/siyuan/issues/21508)
* [Support sorting the tag panel by most recent addition](https://github.com/siyuan-note/siyuan/issues/21509)
* [Improve sync reliability when putFile writes overlap snapshot indexing](https://github.com/siyuan-note/siyuan/issues/21510)
* [Support relative document links in the desktop Markdown editor](https://github.com/siyuan-note/siyuan/issues/21542)
* [Improve database cell editor alignment](https://github.com/siyuan-note/siyuan/issues/21546)
* [Support Vietnamese interface language](https://github.com/siyuan-note/siyuan/issues/215
```
</details>

---
### 📦 [Jarvis322/macos-sysdata](https://github.com/Jarvis322/macos-sysdata)
`⭐ Stars: 2,398` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.13.4](https://github.com/Jarvis322/macos-sysdata/releases/tag/v1.13.4) (2026-11-29)`

> **简介**：查看 macOS 系统数据中到底有什么，并将其逐项删除。一个免费的菜单栏应用程序，可以解释每个类别并在运行之前显示每个命令。

**💡 核心亮点更新 (中文)**：
- **Spotify 下载不再标记为安全。** Spotify 行作为可以安全清空的缓存提供，但默认情况下 Spotify 会在同一文件夹中保存下载的歌曲和播客。现在它首先询问并说下载随之而来（#32）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- **Spotify downloads are no longer marked safe.** The Spotify row was offered as a cache that is safe to empty, but the same folder is where Spotify keeps downloaded songs and podcasts by default. It now asks first and says the downloads go with it (#32).


## Install
```bash
brew install --cask Jarvis322/tap/sysdata
```
or open `SysDataMenu-1.13.4.dmg` and drag the app to Applications. The zip is the same app for anyone scripting the download. Signed and notarized. Requires macOS 14 or later.
```
</details>

---
### 📦 [openfilm/openfilm](https://github.com/openfilm/openfilm)
`⭐ Stars: 9,884` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.5.1](https://github.com/openfilm/openfilm/releases/tag/v0.5.1) (2026-11-30)`

> **简介**：开源人工智能视频代理：将任何编码代理变成视频代理，编辑人员可以更改其制作的任何内容。

**💡 核心亮点更新 (中文)**：
桌面应用程序中的导出功能再次可用，并且每项服务都返回到“设置”中。

发生了什么变化

固定

- **桌面：**导出再次工作。在 0.5.0 中，视频、GIF、图像序列、Premiere Pro XML 和 CapCut 草稿失败，并显示“child_process.fork() is

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Exports work again in the desktop app, and every service is back in Settings.

## What's changed

### Fixed

- **Desktop:** exports work again. In 0.5.0, videos, GIFs, image sequences, Premiere Pro XML and CapCut drafts failed with "child_process.fork() is not supported when the runAsNode fuse is disabled", and so did the preview's cached frames. A plugin's actions and the first download of the browser films are drawn in are fixed the same way.

### Changed

- **Services:** every service is listed in Settings › Services again, with nothing to install first. The recommended ones come first and the rest are behind "N more". Model menus list every service too, and choosing one that isn't connected opens its card.
- **Community:** its plugins are the workbenches and the connectors. Services and models live in Settings.

### Added

- **Studio:** Import in the Library. The plugins, connectors and skills pages take a folder or a GitHub address of your own, next to Get from the Community.

## Install or update

- **Desktop:** download from Assets below or from https://openfilm.dev. Installed apps update by themselves.
- **CLI:** npm still has 0.5.0. This release reaches npm later.

## Contributors

Thanks to everyone who reported the failing exports within hours of 0.5.0.

**Full Changelog**: [v0.5.0...v0.5.1](https://github.com/openfilm/openfilm/compare/v0.5.0...v0.5.1)
```
</details>

---
### 📦 [Parcha-ai/agentrun](https://github.com/Parcha-ai/agentrun)
`⭐ Stars: 1,281` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [cli-v0.1.10](https://github.com/Parcha-ai/agentrun/releases/tag/cli-v0.1.10) (2026-11-06)`

> **简介**：AgentRun 是一个开源平台，可以增强您的代理。它在您最喜欢的特工装备之上增加了自我完善、持久的执行力和控制平面。您的代理变得更加智能、容错能力更强，并且每次运行时使用的令牌更少。

**💡 核心亮点更新 (中文)**：
AgentRun 观察 CLI 0.1.10 与节点启动器 @parcha/agentrun-cli 0.1.1。

使用设备身份验证或显式配置的注册凭据将选定的 Claude Code 和 Codex 会话连接到 AgentRun 工作区。观察再

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
AgentRun observation CLI 0.1.10 with the Node launcher @parcha/agentrun-cli 0.1.1.

Connect selected Claude Code and Codex sessions to an AgentRun workspace using device authentication or an explicitly configured enrollment credential. Observation reports activity; it does not execute or control agents. Session selection, metadata consent, and login startup remain explicit choices.

## Installation

Verified platform: Linux x64 with glibc, Node.js 20 or newer. The launcher provisions Python 3.12, verifies release checksums, and installs a persistent runtime outside the npm cache. macOS, Windows, and other architectures are not supported by this launcher release.

The npm launcher is published as `@parcha/agentrun-cli@0.1.1`:

```sh
npx --yes @parcha/agentrun-cli@0.1.1 --help
```

The GitHub-hosted package also works directly:

```sh
npx --yes --package https://github.com/Parcha-ai/agentrun/releases/download/cli-v0.1.10/parcha-agentrun-cli-0.1.1.tgz agentrun --help
```

For enrollment, use `connect --device-auth --origin <your-api-origin> --workspace-id <your-workspace-id>`. Keep any selected `--state-dir` on subsequent commands. Device approval uses a browser on any device and requires no local callback server.

## Release integrity and source

`release.json` names each runtime artifact and its SHA-256. The launcher accepts only this repository's pinned CLI release URLs and one HTTPS redirect to GitHub's exact release-assets.githubusercontent.com host. Explicit preview downlo
```
</details>

---
### 📦 [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
`⭐ Stars: 59,888` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [chrome-devtools-mcp-v1.14.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.14.0) (2026-11-24)`

> **简介**：用于编码代理的 Chrome DevTools

**💡 核心亮点更新 (中文)**：
* 添加 --backgroundNewPages 以在后台保留 new_page 选项卡 ([#3539](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3539)) ([7a39d6d](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/7a39d6d429e6a67dab0a917b7ba2dd32d0b3255f))
* 添加中止和允许来源网络模拟 ([#3421](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3421)) ([eb4b53d](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/eb4b53d1621b906c1c2a323d3460f0f988d169db))
*添加inspect-in-devtools技能和claude插件命令([#2696](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/2696)) ([aa977a6](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/aa977a607be8a331ae5109f0b2875b5789b0b8c8))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [1.14.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/compare/chrome-devtools-mcp-v1.13.0...chrome-devtools-mcp-v1.14.0) (2026-11-24)


### 🎉 Features

* add --backgroundNewPages to keep new_page tabs in the background ([#3539](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3539)) ([7a39d6d](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/7a39d6d429e6a67dab0a917b7ba2dd32d0b3255f))
* add abort and allow-origin network mocks ([#3421](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3421)) ([eb4b53d](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/eb4b53d1621b906c1c2a323d3460f0f988d169db))
* add inspect-in-devtools skill and claude plugin command ([#2696](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/2696)) ([aa977a6](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/aa977a607be8a331ae5109f0b2875b5789b0b8c8))
* add network requests from service workers ([#3554](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3554)) ([11162da](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/11162daab549238790bc75b303a9fe82d58b7f56))
* add service workers to get_console_message ([#3537](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3537)) ([2e247a4](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/2e247a4244d968bbe806c036b46aec5522a382e3))
* include computed styles in get_css_styles ([#3538](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3538)
```
</details>

---
### 📦 [y5ez3g/facadecode](https://github.com/y5ez3g/facadecode)
`⭐ Stars: 598` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [framework/0.0.1](https://github.com/y5ez3g/facadecode/releases/tag/framework/0.0.1) (2026-11-30)`

> **简介**：VS Code 的多代理协调器。运行 Claude Code、Codex 和其他代理 CLI，这些 CLI 可以跨窗口和计算机启动、发送消息并相互操作。

**💡 核心亮点更新 (中文)**：
- **运行 12 个编码 CLI。** Claude Code、Codex、Antigravity、Muse Code、OpenCode 2、Pi、Devin、Cursor、Kiro、Qoder、Oh My Pi 和 GitHub Copilot CLI。每个都有自己的登录、模型和工具。
- **让代理一起工作。** 他们可以找到对方、发送消息、读取终端输出并输入文本。
- **跨机器工作。** 通过 SSH 连接机器，然后在那里启动代理。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Facade Framework runs coding CLIs as agents that can work together across your machines. This is its first release.

## What it does

- **Runs 12 coding CLIs.** Claude Code, Codex, Antigravity, Muse Code, OpenCode 2, Pi, Devin, Cursor, Kiro, Qoder, Oh My Pi and GitHub Copilot CLI. Each keeps its own sign-in, models and tools.
- **Lets agents work together.** They can find each other, send messages, read terminal output and enter text.
- **Works across machines.** Connect a machine over SSH, then start agents there.
- **Keeps agents running.** Detach with Ctrl+], then return with `facade attach`.
- **Connects to other apps.** Apps that support MCP can work with your agents.

## Install

macOS, Linux and WSL:

```sh
curl -fsSL https://facadecode.com/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://facadecode.com/install.ps1 | iex
```

Requires macOS, Linux with kernel 5.3 or newer, Windows 11, or Windows Server 2022 or later (x64 only).

## Quick start

Install and sign in to a coding CLI, then open a new terminal:

```sh
facade start claude                  # Start Claude Code. Ctrl+] detaches.
facade list                          # See your agents and their names.
facade send NAME "Review my changes" # Send a message to an agent.
facade machine add user@host         # Connect another machine over SSH.
```
```
</details>

---
### 📦 [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
`⭐ Stars: 27,797` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.2](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.2) (2026-11-23)`

> **简介**：让您的编码代理了解最新的网络最佳实践

**💡 核心亮点更新 (中文)**：
* 引入了 **[context-menu](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/guides/ui-components/context-menu.md)** 的新指南，详细说明了如何在“menu”模式之上构建上下文菜单，通过锚定在指针上的右键单击和锚定到其上的可见菜单按钮打开项，因此可以通过触摸和键盘进行操作。
* 为 **[teaser](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/guides/visual-design/teaser.md)** 引入了新指南，详细说明了如何使用行大小的 CSS 掩码而不是覆盖层来淡化和选择性模糊截断或付费墙内容的末尾，同时保持链接和号召性用语不被使用褪色区域。它取代了**软边缘内容淡入淡出**。
* 更新了 **[modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/SKILL.md)** 技能，以在更广泛的学科指南中列出“js”，以便与用例指南一起检索，并更新了技能版本哈希。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Release Notes: `v1.0.2`

## 🆕 New Guides

* Introduced a new guide for **[context-menu](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/guides/ui-components/context-menu.md)** detailing how to build a context menu on top of the `menu` pattern, opened from a right-click anchored at the pointer and from a visible menu button anchored to its item, so the actions stay reachable by touch and keyboard.
* Introduced a new guide for **[teaser](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/guides/visual-design/teaser.md)** detailing how to fade, and optionally blur, the end of truncated or payment-walled content with a line-sized CSS mask instead of an overlay, while keeping links and the call to action out of the faded area. It replaces **soft-edge-content-fade**.

## 🔄 Updated Guides

* Updated the **[modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/SKILL.md)** skill to list `js` among the broader discipline guides to retrieve alongside use-case guides and updated the skill version hash.
* Updated the **[brand-consistent-forms](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.2/skills/modern-web-guidance/guides/forms/brand-consistent-forms.md)** guide to feature-detect `accent-color` with the two-argument `CSS.supports('accent-color', 'auto')` form, since the one-argument form expects a full declaration.
* Updated the *
```
</details>

---
### 📦 [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage)
`⭐ Stars: 9,551` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.2](https://github.com/Lee-xeo/Claude-Cage/releases/tag/v0.2.2) (2026-11-27)`

> **简介**：Cage：为 Claude 特化的轻量化虚拟机，彻底杜绝网络泄露。多平台适配，支持多账号管理、远程部署、移动端操控。

**💡 核心亮点更新 (中文)**：
- 共享项目中读取 Git 状态和大量小文件时减少了重复操作。Claude 会话暂停后，可以从原终端继续，并保留账号绑定。
- 插件桌面应用使用完整画布，支持 Retina 显示和窗口缩放。在侧栏可关闭运行中的应用；安装或更新一个应用时，仍可使用其他已就绪的应用。
- 链式代理的中转节点可以配置自动切换。Windows 改善了 Claude Desktop 的中文输入法体验，并修复了从 WPS 复制表格单元格时被当作图片的问题。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Cage v0.2.2

## 在本机终端用 Claude Code

在项目目录运行 `cage claude`，就能用默认账号打开 Cage 里的 Claude Code。首次登录用 `cage login`，在 Cage 浏览器里完成 Claude 授权。在新项目启动 Claude 时，当前目录会自动加入共享项目，文件修改会写回主机。

```sh
cage claude                            # 开始交互
git diff | cage claude -p "总结改动"   # 从管道读取内容
cage account list                     # 查看账号名称、Claude 邮箱和固定 ID
cage work -p "解释这个项目"             # 本次使用名为 work 的账号
```

可以在工作台修改账号名称，也可以运行 `cage account rename 03 work` 给编号 03 的账号改名。单次指定账号会保留原来的默认选择和会话归属。裸 `cage` 显示 Cage 帮助。如果用过早期预览版，把脚本里的 `cage -p` 改为 `cage claude -p`。Claude 的参数和子命令都写在 `cage claude` 或账号名后面。[终端使用指南](https://claude-cage.com/docs/workbench/)

`cage start` 在后台启动本机服务和虚拟机。`cage stop` 和 `cage restart` 同时管理两者。停止或重启会中断正在运行的任务，请先保存工作。`cage up` 唤回工作台窗口。纯终端使用时，编辑器、远程画面和音频按需启动。隐藏窗口会暂停终端渲染，再次打开可以接回输出。

## 工作台与共享项目

- 共享项目中读取 Git 状态和大量小文件时减少了重复操作。Claude 会话暂停后，可以从原终端继续，并保留账号绑定。
- 插件桌面应用使用完整画布，支持 Retina 显示和窗口缩放。在侧栏可关闭运行中的应用；安装或更新一个应用时，仍可使用其他已就绪的应用。
- 链式代理的中转节点可以配置自动切换。Windows 改善了 Claude Desktop 的中文输入法体验，并修复了从 WPS 复制表格单元格时被当作图片的问题。

## 安装与升级

v0.2.1 用户可在工作台检查更新。请先保存工作，按提示停止环境，再从原位置升级。v0.2.2 增加了终端更新命令，`cage update --check` 检查新版本，`cage update` 执行升级。

安装 Node.js 20 或更新版本后，也可运行 `npm install -g claude-cage` 安装终端入口，然后运行 `cage version`。新电脑会获取对应的官方 Cage 安装包，已有兼容版本的电脑会使用原安装。[安装指南](https://claude-cage.com/docs/installation/)

Linux 系统包提供的命令名是 `claude-cage`，例如 `claude-cage claude`。

Mac 请按芯片选择 `macos-arm64.dmg` 或 `macos-amd64.dmg`（Intel）。Windows 使用 `windows-amd64-setup.exe`，Debian 和 Ubuntu 的 x86-64 系统使用 `linux-amd64.deb
```
</details>

---
### 📦 [duyunzhoudyz/dyz-gongwen-skills](https://github.com/duyunzhoudyz/dyz-gongwen-skills)
`⭐ Stars: 1,001` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.3.0](https://github.com/duyunzhoudyz/dyz-gongwen-skills/releases/tag/v1.3.0) (2026-11-26)`

> **简介**：公文写作 Skills｜面向机关、公立医院、国企、高校、中小学与基层的 22 个 AI 公文套件：只用给定素材防编造，三方同源涉密闸门与实名识别遮蔽，300 篇公文语料校准文风，13 类规则机检（覆盖 41 种文书）与行业专检，GB/T 9704 七种版式 Word、零依赖 HTML 排版与 OFD 体检；支持 Claude Code / Codex / Cursor 等 7 种 Agent、网页提示词、Dify/MaxKB 内网知识库及信创本机零联网工具箱。Chinese official-document AI skills for agents, web LLMs & air-gapped intranets.

**💡 核心亮点更新 (中文)**：
- **快路径不再豁免涉密扫描**：`gongwen-draft` 极简快路径有 Python 时先跑 `secret_check.py`，命中即停；此前快路径跳过该步。
- **密级识别补全**：识别独立成行的“机密”“【机密】”、带期限的“机密（10年）”“秘密（★5年）”、页眉页脚里的密级、“此件机密”“该件秘密”，以及不带星号的“机密级”“密级：机密”“本件属机密”“标注机密”等表述；并列枚举（“绝密级、机密级、秘密级”“秘密、机密、绝密”）和制度性表述（“秘密级以上文件管理”“国家秘密的密级分为……”）不误拦。
- **v1.3.0 提交前复审补入的形态**（此前登记为“三处都不认”，现在三处一致拦截）：“密级　秘密”（空格或全角空格代替冒号）、“保密期限：至2030年12月31日”、标题行开头的方括号密级“【秘密】关于加强值班工作的通知”、“机密（解密时间：2030年1月1日）”、“绝密·启用前”（与已拦截的“绝密★启用前”同类，按密级标识处理）。不误拦：“密级 的确定应当遵循最小化原则”“保密期限 届满后自行解密”“【秘密载体管理】各部门……”（方括号必须紧贴密级词）；`tests/secret/test_three_way.py` 的应识别、应放行样例相应补了正反例，三方一致性测试照常通过。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# dyz-gongwen-skills v1.3.0

> **保密提示**
>
> 涉密信息严禁输入任何联网 AI 工具。带密级标识、标注“内部资料”“工作秘密”的材料，不要粘贴到任何公网大模型。处理内部材料请用单位内网部署的模型，本项目的提示词版、信创工具箱和离线包（`dyz-gongwen-skills-offline-1.3.0.zip`）可以直接在政务内网使用。完整说明见 [使用须知](https://github.com/duyunzhoudyz/dyz-gongwen-skills/blob/main/使用须知.md)。

> **下载**：政务内网与离线环境请下载本页附件 `dyz-gongwen-skills-offline-1.3.0.zip`，解压后先运行 `sha256sum -c SHA256SUMS.txt` 校验完整性；安装与使用见仓库 [README](https://github.com/duyunzhoudyz/dyz-gongwen-skills#readme)。

---

以下为 [CHANGELOG.md](https://github.com/duyunzhoudyz/dyz-gongwen-skills/blob/main/CHANGELOG.md) 中 v1.3.0 的完整记录。


## v1.3.0（2026-11-27 发布）

在 v1.2.0 基础上，集中加固涉密闸门与通用机检，医院、国企专检补规则并改用三包共用的实名识别模块，入库整篇文书回归语料；另支持提示词版省略标记并精简法定公文提示词版，重做中小学行业包机检并同步审稿清单、文档与提示词版，重算姓名词表并补齐信创真机验收清单。三个行业包现在按 Markdown 表头识别姓名，敏感列决定告警级别，需检查的姓名格含未识别残段时另报 P1。国企处分和名单中的企业简称若与人名同形，仍登记并遮蔽，告警级别取决于本次出现时的人名证据。本版同时收录 v1.2.0 标签之后的发布前审查修复（原先误写在 v1.2.0 条目“发布前修正”小节的内容已并入本版）。分句豁免与程序倒置的组合判定在多轮独立复审后按保守口径收缩，取舍与代价见“四”末尾的“本版对两处机制的取舍”。本条目的所有数字以“八、测试与语料”及对应构建、校验命令的实测输出为准，不写单一的“召回率”。

### 一、涉密闸门加固（`secret_check.py`）
- **快路径不再豁免涉密扫描**：`gongwen-draft` 极简快路径有 Python 时先跑 `secret_check.py`，命中即停；此前快路径跳过该步。
- **密级识别补全**：识别独立成行的“机密”“【机密】”、带期限的“机密（10年）”“秘密（★5年）”、页眉页脚里的密级、“此件机密”“该件秘密”，以及不带星号的“机密级”“密级：机密”“本件属机密”“标注机密”等表述；并列枚举（“绝密级、机密级、秘密级”“秘密、机密、绝密”）和制度性表述（“秘密级以上文件管理”“国家秘密的密级分为……”）不误拦。
- **v1.3.0 提交前复审补入的形态**（此前登记为“三处都不认”，现在三处一致拦截）：“密级　秘密”（空格或全角空格代替冒号）、“保密期限：至2030年12月31日”、标题行开头的方括号密级“【秘密】关于加强值班工作的通知”、“机密（解密时间：2030年1月1日）”、“绝密·启用前”（与已拦截的“绝密★启用前”同类，按密级标识处理）。不误拦：“密级 的确定应当遵循最小化原则”“保密期限 届满后自行解密
```
</details>

---
### 📦 [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
`⭐ Stars: 27,464` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.3.1](https://github.com/vercel-labs/agent-desktop/releases/tag/v1.3.1) (2026-11-13)`

> **简介**：计算机使用 CLI 进行 AI 代理

**💡 核心亮点更新 (中文)**：
* 修复：在 https://github.com/vercel-labs/agent-desktop/pull/672 中，启动器退出后保持已启动的沙箱运行
* 杂务（发布）：1.3.1 来自 https://github.com/vercel-labs/agent-desktop/pull/680

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* chore(deps): bump rustix to 1.1.6 for RUSTSEC-2026-0486 by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/670
* fix: keep a started sandbox running after its launcher exits by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/672
* chore(release): 1.3.1 by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/680


**Full Changelog**: https://github.com/vercel-labs/agent-desktop/compare/v1.3.0...v1.3.1
```
</details>

---
### 📦 [JimLiu/baocut](https://github.com/JimLiu/baocut)
`⭐ Stars: 1,829` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [baocut-v3.21.0-build.102](https://github.com/JimLiu/baocut/releases/tag/baocut-v3.21.0-build.102) (2026-11-30)`

> **简介**：BaoCut：具有可编辑时间线的人工智能视频代理。转录、字幕、翻译、配音、剪辑和动画。

**💡 核心亮点更新 (中文)**：
- **内置浏览器。** 将 Web 选项卡交给对话代理以阅读页面、点击链接或填写表格。浏览器步骤出现在对话中。接管用于登录或人工检查的选项卡，然后将其交还。设置 > 隐私控制代理访问。
- **Web 注释和文件。** 选择页面上的元素并将注释和屏幕截图发送到对话。元素屏幕截图中排除了敏感字段。上传批准会识别正常权限下的文件和目标。代理下载显示在对话工作区中，您自己的下载将转到您配置的下载文件夹中。
- **CLI 和 MCP。** 在匿名会话中以 Markdown 或纯文本形式读取 URL，包括在桌面窗口关闭时。这些读取使用与您登录的选项卡不同的会话。 CLI 帮助还对简短命令进行分组，以便于扫描。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's new in 3.21.0

- **Built-in browser.** Hand a web tab to the conversation agent to read a page, follow links or fill a form. Browser steps appear in the conversation. Take over a tab for sign-in or a human check, then hand it back. Settings > Privacy controls agent access.

- **Web annotations and files.** Select elements on a page and send notes and screenshots to the conversation. Sensitive fields are excluded from element screenshots. Upload approvals identify the files and destination under normal permissions. Agent downloads appear in the conversation workspace, and your own downloads go to your configured downloads folder.

- **CLI and MCP.** Read URLs as Markdown or plain text in an anonymous session, including when the desktop window is closed. These reads use a separate session from your signed-in tabs. The CLI help also groups short commands for easier scanning.

- **Local image enhancement.** Tools > Upscale image now uses Kandinsky ImageSR 2.0 by default when its model is installed and ready. Enhance an image at its original size or enlarge it up to 4× with adjustable creativity. Tiled processing reduces memory use. Real-ESRGAN remains the default when Kandinsky is unavailable.

- **Translated subtitles.** The agent reads the transcript and prepares terminology before translating. Progress counts sentences. Captions use timing from the corresponding speech blocks when available, with sentence-level timing as a fallback.

- **New videos.** Transcription a
```
</details>

---
### 📦 [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)
`⭐ Stars: 29,201` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.187](https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.187) (2026-11-29)`

> **简介**：开源 Grok Bot 替代品，带有机器人可以使用的虚拟机

**💡 核心亮点更新 (中文)**：
- **单击某个房间会在其提要旁边重新打开您上次在那里阅读的线程**。
- **⌘⇧K / Ctrl+Shift+K 在当前对话中重新开始**。
- **在机器人对话中键入“/compact”或“/context”**以压缩它或查看其上下文，而无需发送消息。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's new in 0.1.187

### Chats and rooms
- **Clicking a room reopens the thread you last read there,** beside its feed.
- **⌘⇧K / Ctrl+Shift+K starts fresh** in the current conversation.
- **Type `/compact` or `/context`** in a bot conversation to compact it or see its context, without sending a message.
- **After a conversation is compacted,** a bot that was waiting on a check-back carries on with its work instead of answering a message nobody sent.
- **PDFs open in a preview beside the chat,** with Download.
- **A bot's page card can be used right in the chat;** a button in its footer opens it whole.
- **Bots can make chat folders** and move their own chats into them.
- **The thread panel can be dragged wider** beside the open Inbox.
- **Room feeds** with only a few threads show them at the top.
- **The image preview zooms around the pointer,** and the chat behind it stays still.
- **Long chats:** scrolling no longer freezes on a tall reply, and long file paths and chips stay inside the bubble.
- **A teammate's question about handed-on work** shows one card, not two.

### Teams and bots
- **A Chief of Staff can turn skills on or off for several teammates at once,** with one Undo. It can also change bots in its departments that are shared with other people.
- **Bots can send a follow-up task** to a teammate that already finished, hand work to a teammate that's waiting on them from another conversation, and send a notice back to the bot that delegated to them.
- **Member
```
</details>

---
### 📦 [yuchen-ya/reelterminal](https://github.com/yuchen-ya/reelterminal)
`⭐ Stars: 28` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.5.0](https://github.com/yuchen-ya/reelterminal/releases/tag/v1.5.0) (2026-11-17)`

> **简介**：ReelTerminal — 您的 AI 视频的最后一站。具有共享人类/代理控制的代理本机视频整理编辑器。

**💡 核心亮点更新 (中文)**：
- CLI 可在一次编辑中调整多个相邻片段，按最终布局检查重叠；被拒绝的批次不会保留部分编辑。
- `timeline.retimeByAnchors` 按明确的源时间与时间线锚点生成分段或速度曲线，适合将画面节点对齐音乐。转场可选择严格检查源余量，或明确允许借用片段内容并移动后续片段。
- `audio.process.remix` 将音乐重组为指定时长，支持节拍、小节范围、尾奏和响度参数；完成后通过 `audio.process.register` 明确注册，不自动替换时间线音频。重混是节拍拼接，不保证适合任意音乐；使用前请试听。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# ReelTerminal 1.5.0

## 时间线与声音

- CLI 可在一次编辑中调整多个相邻片段，按最终布局检查重叠；被拒绝的批次不会保留部分编辑。
- `timeline.retimeByAnchors` 按明确的源时间与时间线锚点生成分段或速度曲线，适合将画面节点对齐音乐。转场可选择严格检查源余量，或明确允许借用片段内容并移动后续片段。
- `audio.process.remix` 将音乐重组为指定时长，支持节拍、小节范围、尾奏和响度参数；完成后通过 `audio.process.register` 明确注册，不自动替换时间线音频。重混是节拍拼接，不保证适合任意音乐；使用前请试听。
- Ducking 可在最后一段声音结束后抬升背景音乐并淡出，包括零时长抬升。

## 动画、导入与交付

- `media.render_html` 可逐帧生成本地 HTML/CSS/SVG 动画：支持 CSS 动画、SMIL 及时间/进度变量。透明视频使用 WebM；MP4 不保留透明通道。页面脚本和外部网络资源仍不开放。
- 透明 WebM 在预览、静帧和导出中保留底层画面；生成的 WebM 同时固定 SDR BT.709 像素转换和色彩标记，减少解码路径间的颜色偏差。
- SVG 描边支持路径起点、终点与周期偏移关键帧，用于路径生长或擦除。
- `export.start` 可为 MP4 附加 PNG/JPEG 封面，并输出 SRT 字幕与章节文本。字幕与章节使用本次导出开始时的工程内容，不会混入之后的编辑；已有附件路径不会被静默覆盖。
- 桌面 CLI 的本地媒体导入上限提高至 8 GiB，大文件从本地路径流式复制。源文件在复制中改变时拒绝发布不完整副本。大小上限不保证任意编码可解码或流畅编辑。
- CLI 的复杂 JSON 推荐使用 `--stdin` 或 `--file`，减少 PowerShell/cmd 引号改写问题。

以上新增结构化操作通过 CLI 提供；使用应用的启动提示连接助手，再按共享命令帮助发现参数。写入仍需要对应工程的编辑权限和版本检查。

## 使用限制

FFmpeg/ffprobe 等可选工具需要单独安装和配置，见[外部依赖](https://github.com/yuchen-ya/reelterminal/blob/49cd32db21d7ebc1a04388db9edbdc300fb0fe69/docs/EXTERNAL-DEPENDENCIES.md)。视频保持 SDR 8-bit 边界；缺少完整色彩标记的源可能在预览与导出间出现色差，HDR/10-bit 色彩保留不支持。请一并规范源像素和色彩标记，并在交付前检查输出，见[色彩说明](https://github.com/yuchen-ya/reelterminal/blob/49cd32db21d7ebc1a04388db9edbdc300fb0fe69/docs/COLOR.md)。软件渲染需要额外 CPU 工作，高分辨率播放可能无法实时。

Windows x64 发行包未签名，系统可能显示发布者或 SmartScreen 提示；请从官方发行页下载并核对校验和。升级前保留工程与素材，见[升级与备份指南](https://github.com/yuchen-ya/reelterminal/blob/49cd32db21d7ebc1a04388db9edbdc300fb0fe69/docs/WINDOWS-UPGRADE.md)。其他平台以发行页实际列
```
</details>

---
### 📦 [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)
`⭐ Stars: 6,888` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.11.0](https://github.com/KKKKhazix/agent-autoloop/releases/tag/v1.11.0) (2026-11-30)`

> **简介**：让你的命令行 Agent 在后台自己接活、自己跟进到底；平时不烦你，遇到拿不准的事才发卡片找你拍板。

**💡 核心亮点更新 (中文)**：
- 当连续两轮交付审核仍然有阻塞结果时，交付不再停止等待所有者：没有第三轮，并且一旦每个阻塞发现都有“处理：”注释，第二轮之后推送的新提交就会继续。第二轮审查的提交本身仍然没有通过。不再使用 `delivery-owner/<PR>` 状态 (#435)。
- 只有基于第二轮提交的新提交才能通过这种方式：分支重置或重写到较早的提交总是会再次得到完整的审查，即使该提交将被其路径或作者豁免（#436，#437）。
- 内置 Codex 审查默认返回 gpt-6.2-sol，仍然处于高深度（#440）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 改了什么

- 交付审查连续两轮都还有挡上线的发现时，不再停下来等负责人放行：不审第三轮，第二轮之后推的新提交只要每条挡上线发现都写好“处理：”，就继续交付。第二轮审到的那个提交本身仍然不放过。`delivery-owner/<PR>` 状态不再使用（#435）。
- 上面这条只放过接在第二轮提交之后的新提交：分支退回或改写到更早的提交时，一律整份重新审查，哪怕那个提交按改动范围或作者本来可以免审（#436、#437）。
- 内置的 Codex 审查默认模型改回 gpt-6.2-sol，深度仍是 high（#440）。

## What's changed

- When delivery review still has blocking findings after two rounds in a row, delivery no longer stops to wait for the owner: there is no third round, and new commits pushed after the second round continue once every blocking finding has its "处理：" note. The commit reviewed in the second round itself is still not let through. The `delivery-owner/<PR>` status is no longer used (#435).
- Only new commits that build on the second round's commit are let through this way: a branch reset or rewritten to an earlier commit always gets a full review again, even if that commit would otherwise be exempt by its paths or author (#436, #437).
- The built-in Codex review defaults back to gpt-6.2-sol, still at high depth (#440).
```
</details>

---
### 📦 [alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion)
`⭐ Stars: 3,339` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.1](https://github.com/alchaincyf/huashu-motion/releases/tag/v0.6.1) (2026-11-23)`

> **简介**：让你的agent一键直出商业级产品宣传片：会作曲，能指着画面改。Commercial-grade launch films by your coding agent — point at the frame to change it.

**💡 核心亮点更新 (中文)**：
- 当真实文件名仅包含“om-”时，“om check --source”不再警告“no-real-material”（例如“materials/zoom-in.png”、“assets/bottom-bar.png”、“custom-chart.png”）。媒体过滤器现已固定。谢谢（#5）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Fix

- `om check --source` no longer warns `no-real-material` when a real file's name merely contains `om-` (for example `materials/zoom-in.png`, `assets/bottom-bar.png`, `custom-chart.png`). The media filter is now anchored. Thanks @liuf8483-alt (#5).

## Update

`npm i -g huashu-motion@latest`, or `git pull --ff-only` in your clone.
```
</details>

---
### 📦 [wquguru/cicada](https://github.com/wquguru/cicada)
`⭐ Stars: 3,869` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.11.0](https://github.com/wquguru/cicada/releases/tag/v1.11.0) (2026-11-29)`

> **简介**：知了 Cicada · 任何会议和直播的实时字幕、同声传译、AI 会议纪要，Mac、Windows、Linux、Android 免费开源。Live subtitles, interpreting and meeting notes for any call or stream, on Mac, Windows, Linux and Android.

**💡 核心亮点更新 (中文)**：
- Mac 应用程序经过 Apple 公证，因此只需双击即可打开，而不是“无论如何打开”([2d0c8b8](https://github.com/wquguru/cicada/commit/2d0c8b8a0aea2bc4960db9391ab8178775016779))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
The iPhone and iPad app is out as a public beta: on iOS or iPadOS 26 or later, install it with TestFlight from https://testflight.apple.com/join/6qzpqJQf. The Mac app is now notarized by Apple, so it opens with a double-click.

### Mac

#### New

- The Mac app is notarized by Apple, so it opens with a double-click instead of Open Anyway ([2d0c8b8](https://github.com/wquguru/cicada/commit/2d0c8b8a0aea2bc4960db9391ab8178775016779))

#### Fixed

- Searching the records with ⌘F opens the meeting at the line found and highlights it ([3532b1a](https://github.com/wquguru/cicada/commit/3532b1a6d6d986bc16035bca966cf67c4e0aac36))
- Stepping through search matches while a recording plays no longer jumps back to the line playing ([1b1111c](https://github.com/wquguru/cicada/commit/1b1111cc46c6d5d85d72f3c5f4bf7bd3ad3e94f8))

### Windows

#### Fixed

- Searching the records with Ctrl+F opens the meeting at the line found and highlights it ([a50baf4](https://github.com/wquguru/cicada/commit/a50baf4fb9d0ce9a4e1d6946b144065360e56ce8))
- A meeting's record no longer jumps back to the top as each new line arrives ([c1223c2](https://github.com/wquguru/cicada/commit/c1223c29b67d4d49ba48ea7b20e7e0de892495d0))
- Simultaneous interpretation no longer goes silent with "This PC doesn't have a voice" when the AI service sends back a voice reply without audio ([968ffa9](https://github.com/wquguru/cicada/commit/968ffa9ce2973ef89e80fc81bd48b1948e1dc8b4))
- With the microphone on, the quiet seconds between
```
</details>

---
### 📦 [SourceWeft/SourceWeft](https://github.com/SourceWeft/SourceWeft)
`⭐ Stars: 634` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.0-rc.12](https://github.com/SourceWeft/SourceWeft/releases/tag/v0.3.0-rc.12) (2026-11-26)`

> **简介**：ChatGPT 和 NotebookLM 的开源、自托管替代方案 — 一个 AI 工作站中的代理、技能、MCP 和引用知识。您的模型，您的基础设施。包括公共 MCP 服务器和代理技能目录。

**💡 核心亮点更新 (中文)**：
*修复（移动）：聊天通过键盘滚动到末尾，跳转到底部按钮，触摸反馈（＃497）通过https://github.com/SourceWeft/SourceWeft/pull/756
* 修复（移动）：当聊天滚动区域因键盘缩小时也滚动到末尾（#497），https://github.com/SourceWeft/SourceWeft/pull/759
* 修复（移动）：引用对话框在窄屏幕上保留在视口内（#497），位于 https://github.com/SourceWeft/SourceWeft/pull/760

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Self-hosting files for Web/Docker, macOS and Windows installers, and Linux x64 AppImage and .deb packages.

macOS installers are Developer ID signed and notarized. Windows installers have no publisher certificate; Windows may warn or block installation. Historical clients without an update key need one manual overwrite upgrade.
All application update packages have verified Tauri updater signatures. Local device execution runs in a signed sandbox runtime (sourceweft-sandbox-*.tar.gz, verified with the same updater key) that the app downloads and verifies on first use, on macOS (Apple silicon and Intel), Linux x86_64 and Windows (x64 and arm64).
See docker/README.md in the self-hosting archive for installation and upgrade instructions. Translations are provided in separate README files.


## What's Changed
* fix(mobile): chat scrolls to the end with the keyboard, jump-to-bottom button, touch feedback (#497) by @QThans in https://github.com/SourceWeft/SourceWeft/pull/756
* fix(mobile): also scroll to the end when the chat scroll area shrinks for the keyboard (#497) by @QThans in https://github.com/SourceWeft/SourceWeft/pull/759
* fix(mobile): citation dialog stays inside the viewport on narrow screens (#497) by @QThans in https://github.com/SourceWeft/SourceWeft/pull/760
* chore(sandbox): update cloud sandbox toolchain (Node 22.23.5, pnpm 10.34.9, Cloudflare base 0.12.14) by @QThans in https://github.com/SourceWeft/SourceWeft/pull/755
* feat(assistant): supervision view, welcome
```
</details>

---
### 📦 [openai/codex](https://github.com/openai/codex)
`⭐ Stars: 136,846` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [rust-v0.172.0](https://github.com/openai/codex/releases/tag/rust-v0.172.0) (2026-11-24)`

> **简介**：在您的终端中运行的轻量级编码代理

**💡 核心亮点更新 (中文)**：
- 按照搜索结果和记录中的线索链接打开终端中保存的对话和嵌套代理。 (#62332)
- 按“Tab”键完成支持的斜杠命令的参数。例如，“/mcp lo”完成“/mcp login”。 (#62343)
- 使用“Shift+Up”和“Shift+Down”在代理命令中心的任务组之间跳转。 (#62200)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## New Features

- Follow thread links from search results and transcripts to open saved conversations and nested agents in the terminal. (#62332)
- Press `Tab` to complete arguments for supported slash commands. For example, `/mcp lo` completes to `/mcp login`. (#62343)
- Jump between task groups in the agent command center with `Shift+Up` and `Shift+Down`. (#62200)
- Optional stdio MCP servers with cached tool lists now start on their first tool call by default. (#62366)
- Set an approval reviewer for individual connected app tools in `config.toml`. (#62360)
- App-server clients can select Amazon Bedrock Runtime during setup or sign-in. (#62222)

## Bug Fixes

- `codex exec resume` restores saved sandbox permissions, the working directory, and workspace roots unless explicitly overridden. (#62194)
- Remote sessions preserve working directories, workspace roots, and writable paths when the client and server run on different operating systems. (#62375, #62376, #62377)
- Codex reports provider errors as soon as they arrive in a response stream and identifies which API spend limit was reached. (#62329, #62356)
- Interrupting a parent turn preserves queued replies from child agents for the next turn. (#62348)
- Use `PageUp` and `PageDown` to read and submit answer choices that are taller than the terminal’s answer area. (#62209)
- Cloud replies that finish after history loads now update in place, keeping the terminal transcript in order. (#62403)

## Documentation

- The bundled
```
</details>

---
### 📦 [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)
`⭐ Stars: 16,614` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.6.5](https://github.com/akitaonrails/ai-memory/releases/tag/v3.6.5) (2026-11-28)`

> **简介**：用于代理编码 CLI 的长期记忆解决方案，并促进不同代理供应商之间的切换

**💡 核心亮点更新 (中文)**：
校验和 (SHA256)
````
c76e65f379430ed44582712aa7da469ea2662a86d411f2cea475b5d712d07980 ai-memory-3.6.5-1.aarch64.rpm
8b7d253b8b4884753e932e22f7d445e13ca5b91db59e308c46825539914583c7 ai-内存-3.6.5-1.x86_64.rpm
0e443719b7c360080c7deb9c73a36154fbbe

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Checksums (SHA256)
```
c76e65f379430ed44582712aa7da469ea2662a86d411f2cea475b5d712d07980  ai-memory-3.6.5-1.aarch64.rpm
8b7d253b8b4884753e932e22f7d445e13ca5b91db59e308c46825539914583c7  ai-memory-3.6.5-1.x86_64.rpm
0e443719b7c360080c7deb9c73a36154fbbeece7049c2af0689f99d48930a917  ai-memory-claude-plugin.zip
69dcbb62020985fa45aff9265e6fc4f900367403a2e516105fe6dae54b4cecea  ai-memory-hooks.tar.gz
5b8b9030c247b091ac2bacbf181f52f8fdba9d4ed47cdef23faab874d4c94d9f  ai-memory-install-hooks
2b9d61ffdd3341cc58ce8e754f5a70ef530f99616ae3774b1efcaf38349b3605  ai-memory-linux-aarch64.tar.gz
d3659263beb0cfda35b3572a4f9bd5f9fbc362904e6530902c558064ed649a0f  ai-memory-linux-x86_64.tar.gz
8323e2763ca07f9dcce287f1e24d3a90df6c9fcc0832628c0b43070afb21d491  ai-memory-macos-aarch64.tar.gz
85709341c411ed281e3ed858695880f2eecf7fc4881718eb545d19109e6525e5  ai-memory-macos-x86_64.tar.gz
78f9d58683e288cba630db87e5cdcc96e75621e85153815ed55ad44841fc3e6b  ai-memory-windows-x86_64.zip
6a91c44ffa2e85d3b5a6ce26a4ccff0286b91d08d276d2bb4d47c346b036ee8b  ai-memory-wrapper.cmd
44faef8b01df144439086a1d0b7e77938942950c251e0fed1a7ade9b725ed5ef  ai-memory-wrapper.ps1
a6b037a54ef2b549197346563de17a2ace96a06634f9d5ef49e8e53a394f90a6  ai-memory-wrapper
c05aedd9a572d5807986910d5099adac132ae558d677bc2d0f64a6d53eaf0d3b  install.ps1
bac95bc26ed8ab5751117283a3568fa52c341b38294440cd1bb808056d0f0395  install.sh
```

## Install
```bash
# Linux/macOS, no root: checksum-verified release binary under ~/.local, then one-step set
```
</details>

---
### 📦 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)
`⭐ Stars: 64,426` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.7.4](https://github.com/HKUDS/DeepTutor/releases/tag/v1.7.4) (2026-11-20)`

> **简介**：DeepTutor：终身个性化辅导。 https://deeptutor.info/。

**💡 核心亮点更新 (中文)**：
- **macOS：** 下载适用于您的 Mac（Apple Silicon 或 Intel）的 v1.7.4 DMG，退出 DeepTutor，并在应用程序中替换旧应用程序。如果 macOS 阻止旧应用程序启动，请直接安装替换应用程序。
- **Windows：** 退出 DeepTutor 并使用 v1.7.4 安装程序或便携式 ZIP。 Windows 安装程序和便携式应用程序使用相同的新运行时验证密钥。
- 安装桌面应用程序本身以接收新的公钥。早期的桌面版本仍然信任已停用的密钥。在升级之前，请避免将核心更新导入到这些版本中。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# DeepTutor v1.7.4 Release Notes

**Release Date:** 2026.11.20

This desktop security update replaces the runtime signing key used by the macOS and Windows apps. On November 20, desktop release credentials were exposed in GitHub Actions artifacts. Those artifacts have been removed.

## What's New

The desktop app verifies runtime updates with a new public key. When it finds a saved runtime signed with the retired key, it installs the verified runtime bundled with the new app and backs up the existing workspace before starting it. Tagged desktop builds now require maintainer approval to access release credentials.

## Upgrade Notes

- **macOS:** Download the v1.7.4 DMG for your Mac (Apple Silicon or Intel), quit DeepTutor, and replace the old app in Applications. If macOS blocks the old app from launching, install the replacement directly.
- **Windows:** Quit DeepTutor and use the v1.7.4 installer or portable ZIP. The Windows installer and portable app use the same new runtime verification key.
- Install the desktop app itself to receive the new public key. Earlier desktop versions still trust the retired key. Until you upgrade, avoid importing core updates into those versions.

**Full Changelog**: https://github.com/HKUDS/DeepTutor/compare/v1.7.3...v1.7.4
```
</details>

---
### 📦 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
`⭐ Stars: 116,040` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.6.1](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.1) (2026-11-01)`

> **简介**：让您的人工智能代理有一双能够看到整个互联网的眼睛。阅读和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书 — 一个 CLI，零 API 费用。

**💡 核心亮点更新 (中文)**：
- 全网搜索、Reddit、小红书、B站在 1.6.0 里会出现的几种"明明能查却报错"或"显示成功但内容是空的"，这版都修好了。
- 电脑上别的软件占用了浏览器端口时，可以换一个端口，不用关掉那个软件。
- 复制登录失败时会如实告诉你，不再假装成功。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
中文：

- 全网搜索、Reddit、小红书、B站在 1.6.0 里会出现的几种"明明能查却报错"或"显示成功但内容是空的"，这版都修好了。
- 电脑上别的软件占用了浏览器端口时，可以换一个端口，不用关掉那个软件。
- 复制登录失败时会如实告诉你，不再假装成功。
- Windows 上小红书带特殊符号的链接能正常打开了。

English:

- Several 1.6.0 cases where web search, Reddit, Xiaohongshu or Bilibili failed although the content was reachable, or reported success with empty content, are fixed.
- When another program on your computer uses the browser port, Agent Reach can use a different one; you don't have to close that program.
- A login copy that fails now says so instead of reporting success.
- On Windows, Xiaohongshu links with special characters open correctly.

中文（技术细节）：
- 全网搜索：请求统一带上 `agent-reach/<版本号>` 标识，避免被 Exa 的防护拦截（#877）。
- Reddit：站内工具临时失败（比如返回网页而不是数据）时，自动改用公开网页搜索和阅读（#880）。
- 小红书：适配 OpenCLI 2.0 的返回格式，阅读不再"成功但内容全空"；搜索和评论没有结果时也不再返回一条空数据（#861、#895）。
- B站：扫码后如果没存下有效登录，不再显示登录成功；提示改为运行 `agent-reach login bilibili`（#866、#883）。
- 专用浏览器端口可以改：`agent-reach configure browser-port <端口>`，9222 被别的软件占用时用（#848）。
- 复制登录：浏览器后台程序没开时不再记一次"复制了 0 条"；手动 `login <渠道> --import-existing` 一条都没复制到时会明确报错（#879）。
- Windows：链接里带 `&` 的小红书笔记能正常阅读和查看评论（#860）。

English (technical):
- Web search: every request identifies itself as `agent-reach/<version>`, so Exa's Cloudflare front no longer blocks it (#877).
- Reddit: when the site tool fails transiently (for example it returns HTML instead of data), search and read fall back to the public web (#880).
- Xiaohongshu: OpenCLI 2.0 results are mapped, so read no longer succeeds with empty fields; search and comme
```
</details>

---
### 📦 [Hsiung-Shao/exile-appraiser](https://github.com/Hsiung-Shao/exile-appraiser)
`⭐ Stars: 40` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.5.1](https://github.com/Hsiung-Shao/exile-appraiser/releases/tag/v0.5.1) (2026-11-29)`

> **简介**：ExileAppraiser / 流亡鑑價:Path of Exile 1/2 查價器,支援國際服與台服(繁中/英文客戶端)

**💡 核心亮点更新 (中文)**：
修正

・**PoE1 命運卡「冒險犯難」查價失敗**:複製這張卡會顯示「無法解析物品文字」,現在可以正常查價。

新增

・**macOS 遊戲視窗偵測**:在 macOS 用 CrossOver 執行遊戲時偵測得到遊戲視窗。(感謝 cxloi 貢獻)
  ⚠ 目前只能從原始碼執行,沒有 macOS 安裝檔,自動辨識也還不支援。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 修正

・**PoE1 命運卡「冒險犯難」查價失敗**:複製這張卡會顯示「無法解析物品文字」,現在可以正常查價。

## 新增

・**macOS 遊戲視窗偵測**:在 macOS 用 CrossOver 執行遊戲時偵測得到遊戲視窗。(感謝 cxloi 貢獻)
  ⚠ 目前只能從原始碼執行,沒有 macOS 安裝檔,自動辨識也還不支援。
```
</details>

---
### 📦 [microsoft/skill-recorder](https://github.com/microsoft/skill-recorder)
`⭐ Stars: 5,941` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.9.4](https://github.com/microsoft/skill-recorder/releases/tag/v0.9.4) (2026-11-23)`

> **简介**：桌面应用程序，记录您的屏幕上工作会话，并使用 GitHub Copilot SDK 将其重建为意图 + 有序步骤，然后为 Microsoft Autopilot（例如 Scout、Microsoft Copilot Cowork 或 Copilot Studio）构建可重用的技能或自动化。

**💡 核心亮点更新 (中文)**：
- 即使终端块、分页、时间窗口或摘录边界分割其值，也可以屏蔽检测到的秘密。
- 使用有界、重叠的扫描窗口检测打印的多行私钥。
- 跨终端块保留 ANSI 控制序列状态，因此分割颜色序列不会隐藏标记以防止检测。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Skill Recorder v0.9.4

This is a **source-only release**. No application installers or portable binaries are attached. GitHub's source archives contain the tagged repository source; the commands below build the application locally.

**Release commit:** `f4f9e2b6ac58f71da8e2bbd9fde34e65390a7ae8`

## Security and compatibility

- Mask detected secrets even when terminal chunks, pagination, time windows, or excerpt boundaries split their values.
- Detect printed multiline private keys using bounded, overlapping scan windows.
- Preserve ANSI control-sequence state across terminal chunks so split color sequences do not hide tokens from detection.
- Mask raw text before JSON escaping and truncation in analysis tools.
- Preserve existing UI/UX flows, tool result formats, saved recordings, pagination, and protection-off behavior. No dependencies or recording formats changed.

These fixes address four independently reproduced redaction gaps in v0.9.3. Protection remains a best-effort safety net: avoid recording real credentials. Upgrading does not remove data previously sent to an AI provider or alter existing local recordings. If real credentials were captured and analyzed, consider them potentially exposed and rotate them according to your organization's security procedures.

## Commit-pinned installation

To upgrade, use the appropriate command below. Finish any active recording and quit running copies before launching the new version. Windows installation does
```
</details>

---
### 📦 [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
`⭐ Stars: 91,076` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.9.2](https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/tag/v2.9.2) (2026-11-29)`

> **简介**：在 dsh 里装上这个插件即可，无需登录、注册或填 API Key，就能使用包括 DeepSeek V4.1 Flash、Kimi K3 在内的前沿模型——完全免费，不限量。 All you do is install this plugin in dsh: no login, no sign-up, no API key — the frontier models are just there, DeepSeek V4.1 Flash and Kimi K3 among them. Completely free, with no usage cap.

**💡 核心亮点更新 (中文)**：
- `eacAuthRootOf` / `rootOf` 本体 —— `status()`、`logout()`、`pool()` 仍在用，必须继续走 https
- `src/eac-login.js` 的 `prepare()` —— 插件自己的通道，走 https 才有内嵌 CA 保障
- `src/eac.js` 的内嵌 CA 与指纹校验

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## v2.9.2 — 修复 EAC GitHub 登录的浏览器证书报错（#965）

### 问题

EAC GitHub 登录在系统浏览器里首跳即失败，报 `ERR_CERT_AUTHORITY_INVALID`，OAuth 流程走不下去。

根因：网关 `https://202.189.51.40` 的叶子证书由 Caddy 私有 CA（`tls internal`）签发，且只含 IP SAN：

```
issuer=CN=Caddy Local Authority - ECC Intermediate
X509v3 Subject Alternative Name: critical
    IP Address:202.189.51.40
```

插件进程内嵌了该根证书（`src/eac.js` 的 `EAC_ROOT_CA_PEM`）作为请求级 `ca` 选项，所以插件自己的通道一直是通的。缺陷在于**交给系统浏览器的 URL** 与我们自己用的是同一个 https 地址，而浏览器不持有那个私有 CA。

### 修复范围

**插件、独立端、桌面端三条路径全部覆盖。** 独立端与桌面端走 `packages/standalone/eac.mjs`，是同一个缺陷——该文件经 `prepare-desktop.mjs` 进入桌面安装包、经 `pack-standalone.mjs` 进入独立端分发。

只改一处：交给系统浏览器的 URL 降为 http，host、路径与 `link` 参数不变。

```js
// 只有交给系统浏览器的 URL 降到 http……
const browserOriginOf = credential => eacAuthRootOf(credential).replace(/^https:/, 'http:')
```

**未改动**：

- `eacAuthRootOf` / `rootOf` 本体 —— `status()`、`logout()`、`pool()` 仍在用，必须继续走 https
- `src/eac-login.js` 的 `prepare()` —— 插件自己的通道，走 https 才有内嵌 CA 保障
- `src/eac.js` 的内嵌 CA 与指纹校验
- seal / vault 文件、网关侧配置

### 回归覆盖

原有测试**没有**断言浏览器 URL 的协议，这个修复本身没有保护。已补：

- `eac-login-test`：浏览器 URL 必须 `http://`，插件登记必须 `https://`
- `standalone-channels-test`：同上，覆盖独立端路径
- `standalone-desktop-regression-test`：原断言要求 `openExternal` 收到 **https** —— 那条断言锁的正是这个 bug，已改为 http 并在注释里说明原因；旁边的登记断言仍要求 https

每条都做了破坏性自检：回退修复后断言立即失败。

### 验证

```
node scripts/eac-login-test.mjs                   → all checks passed
node scripts/eac-auth-test.mjs                    → all checks passed
node scripts/standalone-channels-test.m
```
</details>

---
### 📦 [hypit-ai/hypit](https://github.com/hypit-ai/hypit)
`⭐ Stars: 31,921` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.5](https://github.com/hypit-ai/hypit/releases/tag/v0.3.5) (2026-11-25)`

> **简介**：使用人工智能代理克隆任何病毒视频。不仅仅是一个脚本，而是整个工作流程：交换面孔、文字、幕后花絮，在一个命令中发送 100 个变体，并获得 1 亿次观看。

**💡 核心亮点更新 (中文)**：
添加 Noiz 文本转语音（`noiz-tts`、`<noiz:Tts/>`）和语音克隆（`noiz-voice-clone`、`<noiz:VoiceClone/>`）支持到 `@hypit/noiz-audio@0.1.1`、`@hypit/provider-hypihub@0.2.4`、`@hypit/video@0.2.4` 和`@hypit/hypit@0.3.5`。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Adds Noiz Text-to-Speech (`noiz-tts`, `<noiz:Tts/>`) and Voice Clone (`noiz-voice-clone`, `<noiz:VoiceClone/>`) support to `@hypit/noiz-audio@0.1.1`, `@hypit/provider-hypihub@0.2.4`, `@hypit/video@0.2.4`, and `@hypit/hypit@0.3.5`.
```
</details>

---
### 📦 [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app)
`⭐ Stars: 23,269` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.0.12](https://github.com/HBAI-Ltd/Toonflow-app/releases/tag/v2.0.12) (2026-11-27)`

> **简介**：短剧、漫剧制作工具 Toonflow：开源 AI 视频创作平台，集成剧本创作、智能分镜、角色与场景资产管理、图像生成和视频生成。融合无限画布、AI Agent 与可视化工作流，支持本地部署、自选模型、跨平台客户端、MCP 与插件扩展。Open-source AI short drama and motion comic creation tool with an infinite canvas, AI agents, storyboarding, image and video generation. Self-hosted and extensible, with a canvas-based approach similar to LibTV and TapNow.

**💡 核心亮点更新 (中文)**：
- 💻 **Windows**：双击下载的安装包，按提示完成安装。
- 🍎 **Mac（macOS 14 及以上）**：双击下载的 `.pkg`，按提示继续安装；安装期间会自动下载并准备必要运行时，完成后从“应用程序”打开 Toonflow。
- 🐧 **Linux（Debian / Ubuntu）**：选择对应架构的 DEB，在下载目录执行 `sudo apt install ./toonflow-版本号-linux-架构.deb`。安装后可在「设置 → 关于」更新；使用 2.0.10 的用户需先手动覆盖安装一次。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 📦 下载指南

选择你的设备对应的安装包，点击即可下载：

| 你的设备 | 下载 |
| --- | --- |
| 💻 Windows（Intel / AMD，x64） | [⬇️ 下载 Windows x64 安装包](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-Setup.exe) |
| 💻 Windows（ARM64） | [⬇️ 下载 Windows ARM64 安装包](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-win-arm64-Setup.exe) |
| 🍎 Mac（M 系列芯片） | [⬇️ 下载 M 系列 Mac 安装包](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-macos-arm64.pkg) |
| 🍎 Mac（Intel 芯片） | [⬇️ 下载 Intel Mac 安装包](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-macos-x64.pkg) |
| 🐧 Linux（Intel / AMD，x64） | [⬇️ 下载 Linux x64 DEB](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-linux-x64.deb) |
| 🐧 Linux（ARM64） | [⬇️ 下载 Linux ARM64 DEB](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-linux-arm64.deb) |
| 📱 Android（ARM64，Android 8 及以上） | [⬇️ 下载 Android APK](https://github.com/HBAI-Ltd/Toonflow-app/releases/download/v2.0.12/toonflow-2.0.12-android-arm64.apk) |

> 💡 手动安装请选择上表中的链接。下方其他文件供软件自动更新使用。

## 🚀 安装说明

- 💻 **Windows**：双击下载的安装包，按提示完成安装。
- 🍎 **Mac（macOS 14 及以上）**：双击下载的 `.pkg`，按提示继续安装；安装期间会自动下载并准备必要运行时，完成后从“应用程序”打开 Toonflow。
- 🐧 **Linux（Debian / Ubuntu）**：选择对应架构的 DEB，在下载目录执行 `sudo apt install ./toonflow-版本号-linux-架构.deb`。安装后可在「设置 → 关于」更新；使用 2.0.10 的用户需先手动覆盖安装一次。
- 📱 **Android**：在手机上打开 APK，按系统提示允许此来源安装应用。后续版本可直接覆盖安装。

两种 Mac 应用使用 Developer ID Applic
```
</details>

---
### 📦 [morluto/rea](https://github.com/morluto/rea)
`⭐ Stars: 483,961` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) (2026-11-30)`

> **简介**：使用代理对任何内容进行逆向工程，从应用程序行为到本机二进制文件。

**💡 核心亮点更新 (中文)**：
- 大型分析在代理会话中保持可用。 REA 可以返回紧凑的答案，并保留可用于寻呼的完整证据，包括失败调用的部分观察结果。
- 集中的 CLI 命令和 MCP 会话在启动时加载较少。本机读取器使用有界文件读取，JavaScript 分析跨通道重用索引工作。
- 离线检查更多已发布的软件和获取的数据，包括 macOS 安装程序、Debian 软件包、VS Code 扩展、OCI 映像布局、控制台 ROM 和系统审核日志。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [7.0.0](https://github.com/morluto/rea/compare/rea-agents-6.10.1...rea-agents-7.0.0) (2026-11-30)

### Highlights

- Large analyses stay usable in agent sessions. REA can return a compact answer and keep the complete Evidence available to page, including partial observations from failed calls.
- Focused CLI commands and MCP sessions load less at startup. Native readers use bounded file reads, and JavaScript analysis reuses indexing work across passes.
- Inspect more shipped software and acquired data offline, including macOS installers, Debian packages, VS Code extensions, OCI image layouts, console ROMs, and system audit logs.
- Inspect firmware offline. Read Apple Image4 and Qualcomm MBN images, extract UBI volumes and Android DTBO blobs, and decode ARM M-profile and RISC-V interrupt vectors, ESP-IDF NVS partitions, and EDK2 UEFI variable stores.
- Analyze more embedded CPU targets in Ghidra. Open raw 8051 images, set a load address for ARM M-profile firmware, and analyze RISC-V `ilp32f` ELF or supported MIPS32 `o32` images with missing section tables.
- Use the official Hex-Rays IDA MCP headlessly or select Kuna to analyze x86-64 PE binaries.
- Compare two release directories directly and see which members changed. Each complete tree gets a reproducible content digest.
- Define Ghidra function signatures and data types in the analysis project. Long batches can decompile ahead, and an acknowledged read cancellation can leave the session open.
- Automate recovery with str
```
</details>

---
### 📦 [chatfire-AI/huobao-drama](https://github.com/chatfire-AI/huobao-drama)
`⭐ Stars: 18,118` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.0.11](https://github.com/chatfire-AI/huobao-drama/releases/tag/v4.0.11) (2026-11-05)`

> **简介**：🎬 火宝短剧 - 基于AI的一站式短剧生成平台 《一句话生成完整短剧，从剧本到成片全自动化》  Huobao Drama - An AI-Powered End-to-End Short Drama Generator "One Sentence to Complete Drama: Fully Automated from Script to Final Video"

**💡 核心亮点更新 (中文)**：
- 安装包和自动更新源迁移到 `installer.firemux.site`。
- 更新检查优先使用国内 CDN，保留 GitHub Releases 备用更新源。
- 同步内置服务的版本检查地址。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# HuobaoDrama 4.0.11

- 安装包和自动更新源迁移到 `installer.firemux.site`。
- 更新检查优先使用国内 CDN，保留 GitHub Releases 备用更新源。
- 同步内置服务的版本检查地址。

提供 macOS Apple Silicon、macOS Intel 和 Windows x64 安装包，以及 macOS 应用内更新 ZIP。

安装包沿用项目现有未签名配置。校验值见 SHA256SUMS 文件。
```
</details>

---
### 📦 [yetone/magpie](https://github.com/yetone/magpie)
`⭐ Stars: 43,490` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.5182](https://github.com/yetone/magpie/releases/tag/v0.1.5182) (2026-11-30)`

> **简介**：汇集您支付的每个计划 - Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等 - 并在任何代理中使用它们：Claude Code、Codex、Claude Desktop……当一个计划用完时，下一个将接管。

**💡 核心亮点更新 (中文)**：
- 修复了无密钥恢复，以便保留 Bark 和 Telegram 服务器密钥。
- 更新了 Kiro 提供程序以使用 opencode-kiro-auth 0.1.45。
- 更新了贡献者卡开放图图像以使用没有阴影的石墨背景。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Bug Fixes
- Fixed keyless restore so Bark and Telegram server keys are preserved.

## Improvements
- Updated the Kiro provider to use opencode-kiro-auth 0.1.45.
- Updated the contributor card Open Graph image to use a graphite background without a shadow.

### Install

Download from [usemagpie.ai](https://usemagpie.ai), or `curl -fsSL https://usemagpie.ai/install.sh | sh`. An installed magpie updates itself.

- **macOS (Apple Silicon):** `magpie-darwin-arm64.dmg`
- **macOS (Intel):** `magpie-darwin-amd64.dmg`
- **Windows:** `magpie-windows-amd64.exe` (ARM: `magpie-windows-arm64.exe`)
- **Linux:** `magpie-linux-amd64` / `magpie-linux-arm64` (needs GTK 3 and WebKitGTK 4.1)
- **Terminal only:** `magpie-cli-<os>-<arch>`

<!-- lang:zh -->

## 错误修复
- 修复了无密钥恢复，以便保留 Bark 和 Telegram 服务器密钥。

## 改进
- 将 Kiro 提供程序更新为使用 opencode-kiro-auth 0.1.45。
- 将贡献者卡片的 Open Graph 图片更新为使用无阴影的石墨背景。

### 安装

从 [usemagpie.ai](https://usemagpie.ai) 下载，或运行 `curl -fsSL https://usemagpie.ai/install.sh | sh`。已安装的 magpie 会自动更新。



---
The same release, and the feed magpie updates from: https://github.com/yetone/magpie-releases/releases/tag/v0.1.5182
```
</details>

---
### 📦 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
`⭐ Stars: 267,121` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5) (2026-11-28)`

> **简介**：与您共同成长的代理商

**💡 核心亮点更新 (中文)**：
- Microsoft Store 应用程序：通过商店更新。
- 从安装程序安装的桌面应用程序（.exe / .dmg）：此版本中没有变化；它会随着下一个捆绑版本的更新而更新。
- CLI：`hermes update`，或重新运行安装程序一行。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Hermes Agent v0.23.5

**Release Date:** November 27, 2026

> Patch release. This tag rolls up the ~338 PRs merged since v0.23.4 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.

<!-- HERMES_BUILDS_TABLE -->

## About this release

Measured at commit `a428f5344f77`, the window since v0.23.4 contains **1,262 non-merge commits** across **1,146 changed files** (+57,989 / −5,346), **338 merged PRs** and **92 closed issues**.

Also in the window, undocumented here on purpose: the CLI and TUI support the OSC 7577 program resume protocol, idle gateway chats compact in the background on every route, `read_file` tails with a negative offset and lists directories, `search_files` says when a content search is the whole answer, a bounded default-plugins preflight before the local gateway starts (Desktop, Docker and CLI), plugin OAuth entries that can pin their redirect URI, the Solstice provider moved to the stateless Interactions API, new plugin API surfaces (turn origin, how a session was created, cron scheduling, gateway silence helpers), the dashboard's "your dashboard is moving" notice, raw arrow keys working in the sessions and plugins pickers, and a long series of fixes that keep plugin work bound to the right profile when a profile is renamed, moved or removed.

**Full curated release notes for this window ship with v0.24.0**, which will document everything f
```
</details>

---
### 📦 [Makememo/MemoAI](https://github.com/Makememo/MemoAI)
`⭐ Stars: 1,082` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.8.11](https://github.com/Makememo/MemoAI/releases/tag/v1.8.11) (2026-11-16)`

> **简介**：MemoAI 视频翻译文本、字幕和注释变得简单。

**💡 核心亮点更新 (中文)**：
- 添加了可拖动的播放间隙指示器，可快速查找字幕
- 添加了可搜索的字体选择器，具有预览、字体清除和更好的字形回退功能

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## New Features

- Added a draggable playback gap indicator with quick subtitle seeking
- Added a searchable font picker with previews, font clearing, and better glyph fallback

## Improvements

- Improved translation stability, progress tracking, and cancellation
- Updated provider models and JSON-based thinking configuration
```
</details>

---
### 📦 [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)
`⭐ Stars: 13,160` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.13.886](https://github.com/genspark-ai/genoffice/releases/tag/v0.13.886) (2026-11-24)`

> **简介**：免费的开源 AI Office 套件：带有内置 AI 代理的文档、表格、幻灯片、PDF、Markdown 和 HTML 编辑器，以及“genoffice”CLI 和代理技能，以便 Claude Code、Codex 和 Cursor 可以在本地创建和编辑真正的 .docx/.xlsx/.pptx 文件。带上你自己的钥匙。 macOS、Windows 和 Linux。

**💡 核心亮点更新 (中文)**：
- **文档：** Word for Mac 的键盘快捷键和窗口菜单；右键菜单包含Word 所包含的内容；使用“编辑”>“链接”链接文件和图片；比较并组合下表；设计主题和风格集；标题崩溃；拼写错误的单词会出现红线；页眉和页脚像在 Word 中一样编辑，固定标尺和书写视图 , ; MathType 方程。
- **工作表：**数字分隔符遵循系统区域；复制表保留其注释、图画、图表和表格； GROUPBY 和 PIVOTBY；对大型工作簿进行更快的自动筛选；评论线程保存后仍可保存。
- **幻灯片：** 自动保存会在键入演讲者笔记时保存它们；更快的每操作编辑。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
GenOffice v0.13.886 stable desktop installers. Docs moves closer to Word for Mac again: its keyboard shortcuts, right-click menus, linked content and Design themes.

## What's New

- **Docs:** Word for Mac's keyboard shortcuts and Window menu; right-click menus hold what Word's hold; linked files and pictures with Edit > Links; Compare and Combine follow tables; Design themes and style sets; headings collapse; misspelled words get their red line; headers and footers edit as in Word, fixed rulers and a writing view (@mubaroqadb, @tokg-venv); MathType equations (@zhanglinrun).
- **Sheets:** number separators follow the system region; a duplicated sheet keeps its comments, drawings, charts and tables; GROUPBY and PIVOTBY (@tokg-venv); faster AutoFilter on large workbooks (@krakotay); comment threads survive a save (@MidsummerYU).
- **Slides:** AutoSave saves speaker notes while they are typed (@MidsummerYU); faster per-op edits (@Totopo27).
- **PDF:** pen thickness, an eraser and a hand tool; comments on text markups (@widechaos).
- **App:** one measurement unit for every editor (@mubaroqadb); excluded folders and @ mention of a knowledge-base file in Ask (@tokg-venv); legacy `.doc` styles (@tokg-venv); security hardening for file channels and the CLI (@tokg-venv).

Thanks to @tokg-venv, @mubaroqadb, @widechaos, @aniruddhaadak80, @MidsummerYU, @zhanglinrun, @utsxvrai, @Totopo27, @tatargabor, @krakotay, @iyuzhang for the contributions, and to everyone who filed reports and reques
```
</details>

---
### 📦 [guohuiyuan/go-music-dl](https://github.com/guohuiyuan/go-music-dl)
`⭐ Stars: 6,934` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.1.8](https://github.com/guohuiyuan/go-music-dl/releases/tag/v1.1.8) (2026-11-30)`

> **简介**：一个基于 Go 语言的全网音乐搜索与下载工具。支持 CLI 命令行与 Web 服务双模式，内置网易云、QQ、酷狗、Bilibili、汽水音乐等 10+ 个主流平台，支持多源并发搜索与无损音质解析。music-dl交流群：1125708443

**💡 核心亮点更新 (中文)**：
* a987a3ded81704d7f05dac4c21f9825a3c62fcfa fix(netease): 自动降级跳过 AV3A 音质，避免下载到无法播放的 M4A (#276)
* 8779d1fb40a4d01fcce908a229c93b6966ddc110 功能：新增桌面局域网控制设置并优化界面 - 在modals.html模板中新增桌面局域网设置板块，支持用户配置最小化到托盘、开机自启以及局域网远程控制相关选项。 - 更新CSS样式以适配新增的局域网控制界面元素，包含链接与提示横幅的布局和样式。 - 扩充JavaScript逻辑用于处理新增设置，支持复制局域网访问地址，以及在局域网接入时展示控制横幅。 - 将新增设置并入现有网页设置体系，保证配置持久保存并与界面同步更新。
* 5951764639dc12bf15994b12db1afce9cc6d164b 新功能：增加导航进度条与品牌标题交互效果，优化界面

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Changelog
* f67ed6516018612134da8825110792e68b38a368 chore: credit YupenBob for NetEase client identity fix
* a987a3ded81704d7f05dac4c21f9825a3c62fcfa fix(netease): 自动降级跳过 AV3A 音质，避免下载到无法播放的 M4A (#276)
* 8779d1fb40a4d01fcce908a229c93b6966ddc110 功能：新增桌面局域网控制设置并优化界面 - 在modals.html模板中新增桌面局域网设置板块，支持用户配置最小化到托盘、开机自启以及局域网远程控制相关选项。 - 更新CSS样式以适配新增的局域网控制界面元素，包含链接与提示横幅的布局和样式。 - 扩充JavaScript逻辑用于处理新增设置，支持复制局域网访问地址，以及在局域网接入时展示控制横幅。 - 将新增设置并入现有网页设置体系，保证配置持久保存并与界面同步更新。
* 5951764639dc12bf15994b12db1afce9cc6d164b 新功能：增加导航进度条与品牌标题交互效果，优化界面
* b1c2b73697ec3281aa756c8ad0e9537dd6801ac3 新增功能：增加网易云音乐试听歌曲权限处理与增强器
* bed860b2eb7b3e086c6bd854bd53a6d8d9c333e9 新增功能：添加播放音量归一化功能以及界面对应设置项
* c3a77f6522295c5a1e21f0d9778d4e4b3d6e0c76 新增功能：添加本地下载权限控制，要求用户登录后才能保存到本地目录
```
</details>

---
### 📦 [pascalorg/editor](https://github.com/pascalorg/editor)
`⭐ Stars: 25,895` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [@pascal-app/cli@1.1.6](https://github.com/pascalorg/editor/releases/tag/%40pascal-app/cli%401.1.6) (2026-11-17)`

> **简介**：适用于 AECO、扫描到 BIM 的开源 3D 建筑软件。代理友好、浏览器优先、MCP、CLI。

**💡 核心亮点更新 (中文)**：
`@pascal-app/cli@1.1.6` 的 Pascal Web 编辑器运行时。当命令第一次启动编辑器时，CLI 会下载“pascal-web-runtime-1.1.6.tar.gz”，并根据 npm 包内发布的摘要进行验证。离线安装可以通过t

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
The Pascal web editor runtime for `@pascal-app/cli@1.1.6`. The CLI downloads `pascal-web-runtime-1.1.6.tar.gz` the first time a command starts the editor and verifies it against the digest published inside the npm package. Offline installs can pass the archive directly: `pascal editor --runtime pascal-web-runtime-1.1.6.tar.gz`.
```
</details>

---
### 📦 [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer)
`⭐ Stars: 42,830` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.17.2](https://github.com/linshenkx/prompt-optimizer/releases/tag/v2.17.2) (2026-11-28)`

> **简介**：人工智能提示优化器，用于编写更好的提示并获得更好的人工智能结果。

**💡 核心亮点更新 (中文)**：
- 在桌面应用程序中的**模型连接 → 文本**下连接 ChatGPT。当您在 OpenAI 的登录页面上授予计划访问权限后，该应用程序会同步您的帐户可用的文本模型。在工作区中选择一个模型，或编辑连接的默认模型和参数。请求计入关联帐户的计划津贴。选择**管理使用情况**进行查看。
- 在视频工作区中选择**复制**，然后选择本地剪辑或粘贴视频 URL。使用生成的提示作为您的创意简介，然后对其进行编辑或修改。在 **模型连接 → 功能默认值**下，选择接受视频输入的 **视频理解模型**。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## English

### Summary

Connect a ChatGPT subscription in the desktop app to optimize and test prompts with eligible text models. In the Video workspace, use **Replicate** to turn a reference clip into an editable creative brief.

### Highlights

- Connect ChatGPT under **Model Connections → Text** in the desktop app. After you grant plan access on OpenAI's sign-in page, the app syncs the text models available to your account. Choose a model in the workspace, or edit the connection's default model and parameters. Requests count toward the connected account's plan allowance. Select **Manage usage** to review it.
- Choose **Replicate** in the Video workspace and select a local clip or paste a video URL. Use the resulting prompt as your creative brief, then edit or revise it. Under **Model Connections → Function Defaults**, choose a **Video Understanding Model** that accepts video input.

### Product Updates

- **Model Connections** now organizes text, image and video connections alongside function defaults. Set a connection's default model and parameters, then choose a different model for a task or comparison column as needed.
- The reference image actions explain what they do. **Replicate** generates a prompt from the reference and replaces the current prompt. **Style Learn** keeps the current subject and incorporates the reference's style, composition and colors.

### Fixes

- Reference image replication respects the selected prompt language. The reference image or clip stay
```
</details>

---
### 📦 [RSSNext/Folo](https://github.com/RSSNext/Folo)
`⭐ Stars: 39,394` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [desktop/v1.18.0](https://github.com/RSSNext/Folo/releases/tag/desktop/v1.18.0) (2026-11-15)`

> **简介**：🧡 Folo 是人工智能 RSS 阅读器

**💡 核心亮点更新 (中文)**：
- 将文章保存到 Notion：在“设置”→“集成”中连接一个 Notion 集成，选择一个数据库并映射其字段；凭据保留在此设备上，不会同步到您的帐户
- 删除了日文和中文翻译从未使用的复数变体
- 修复了自动播放设置不适用于条目正文中嵌入的视频播放器的问题

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# What's new in v1.18.0

## Shiny new things

- Save articles to Notion: connect a Notion integration in Settings → Integrations, pick a database and map its fields; the credentials stay on this device and are not synced to your account

## Improvements

- Removed plural variants the Japanese and Chinese translations never use

## No longer broken

- Fixed the autoplay setting not applying to video players embedded in entry bodies
- Fixed keyboard shortcuts not switching entries in the Pictures and Videos views
- Fixed the profile menu shifting when the wallet loads
- Fixed the 2FA prompt reopening in a loop when deleting the account
- Fixed links on hosts other than t.me being treated as Telegram links
- Fixed the Chinese message for removing a feed from a list

## Thanks

Special thanks to volunteer contributors @Lucas-Fong, @amannn and @Dev-next-gen for their valuable contributions
```
</details>

---
### 📦 [roboflow/supervision](https://github.com/roboflow/supervision)
`⭐ Stars: 51,753` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [0.32.3](https://github.com/roboflow/supervision/releases/tag/0.32.3) (2026-11-26)`

> **简介**：我们为您编写可重复使用的计算机视觉工具。 💜

**💡 核心亮点更新 (中文)**：
- **定向软 NMS** 分数通过真实重叠旋转框，因此仅接触的框保留其分数。
- `KeyPoints.from_inference` 采用 **`num_keypoints`**，因此当过滤掉尾部关键点时，帧会保留完整的骨架。
- Pascal VOC 训练和具有相同类别的有效分割现在获得相同的类别 ID。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# v0.32.3: oriented soft-NMS, stable Pascal VOC ids and crowd-aware metrics

A patch release that adds soft-NMS for rotated boxes and fixes results that came out wrong or raised errors.

- **Oriented soft-NMS** scores rotated boxes by their real overlap, so boxes that only touch keep their scores.
- `KeyPoints.from_inference` takes **`num_keypoints`**, so frames keep the full skeleton when trailing key points were filtered out.
- Pascal VOC train and valid splits with the same classes now get the same class ids.
- Precision, Recall and F1Score stop counting COCO crowd regions as misses and false positives.
- `JSONSink` writes `NaN` as `null`, so strict JSON parsers can read the file.

Drop-in for most users, but a few results shift, so skim the Migration guide.

## ✨ Spotlights / highlights

### Oriented soft-NMS measures the overlap of rotated boxes

`sv.Detections.with_soft_nms` decayed oriented-box detections by their axis-aligned envelopes, so two rotated boxes that only touch along an edge still lost score. The new `sv.oriented_box_soft_non_max_suppression` computes the overlap on the four corners of each box, and `with_soft_nms` uses it when `data["xyxyxyxy"]` is present and no masks are. Mask overlap still takes precedence. (#3023)

```python
# two diamonds that share only an edge; their axis-aligned envelopes overlap
scores = sv.oriented_box_soft_non_max_suppression(
    predictions=predictions, oriented_boxes=oriented_boxes, sigma=0.5
)
scores.
```
</details>

---
### 📦 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)
`⭐ Stars: 36,234` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.19.34](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.34) (2026-11-11)`

> **简介**：Honkai 的简单 Python Pydantic 模型：Star Rail 解析来自 Mihomo API 的数据。

**💡 核心亮点更新 (中文)**：
* 2d1a22e3 feat：支持多用户使用 Shadowsocks 监听器 (#3383) by Caesar
* f1f640b1 feat：添加 Snell 版本 6 支持（出站 + 入站）(#3410)
* ff179c43 feat: 将 ss 密码生成功能添加到命令行工具 (#3372)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* 2d1a22e3 feat: support multiple users for shadowsocks listener (#3383) by @Romanov Caesar
* f1f640b1 feat: add Snell version 6 support (outbound + inbound) (#3410) by @YONG
* ff179c43 feat: add ss-password generation functionality to the command line tool (#3372) by @Zephyruso

## BUG & Fix
* 478af2a5 fix: auto route rules for tun by @wwqgtxx
* 5b79f3c3 fix: tfo-go not working on go1.26.9+ and go1.27.2+ by @wwqgtxx
* 6780eeeb fix: prevent SOCKS domain length arithmetic overflow (#3359) by @SaladDay
* 69c16319 fix: keep bytes that arrive with the HTTP proxy's CONNECT response (#3382) by @Gtio
* 9002a4fe fix: easytier drain unused host packets to prevent data-plane stalls (#3400) by @Chikage0o0
* b6a15182 fix: i386 struct define of PROCESS_MEMORY_COUNTERS by @wwqgtxx
* c3bdf779 fix: skip empty age secret key in DecryptBytes (#3450) by @Sloan Gray
* ca8d7c41 fix: ssh clients do not close when underlying connection writing errors by @wwqgtxx
* de439c88 fix: drain cached data before reading upstream by @wwqgtxx
* e9b9a1a8 fix: convert httpupgrade share links to ws with v2ray-http-upgrade (#3415) by @Aleksey Fedorov

## Maintenance
* 0455d0d2 chore: bump embedded easytier-go core to keep guest memory off the Go heap (#3454) by @MiaM1ku
* 91e85eeb chore: allow mieru inbound to actively close idle TCP connection (#3354) by @enfein
* 94666818 chore: code cleanup by @wwqgtxx
* f7ec2b9a chore: update utls to go1.26-based by @wwqgtxx

**Full Changelog**: https://githu
```
</details>

---
### 📦 [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)
`⭐ Stars: 161,588` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.10](https://github.com/clash-verge-rev/clash-verge-rev/releases/tag/v2.5.10) (2026-11-03)`

> **简介**：基于 Tauri 的现代 GUI 客户端，设计用于在 Windows、macOS 和 Linux 中运行，以提供定制的代理体验

**💡 核心亮点更新 (中文)**：
- 修复全局模式缺少 `GLOBAL` 策略组，无法单独选择全局出口
- 修复服务模式下，SSH 节点的 `private-key` 使用私钥文件时内核无法启动
- 修复服务模式下，内核更新的 GEO 数据库不会同步回应用目录，导致使用新分类的规则无法通过校验

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## v2.5.10

<details>
<summary><strong> 🐞 修复问题 </strong></summary>

- 修复全局模式缺少 `GLOBAL` 策略组，无法单独选择全局出口
- 修复服务模式下，SSH 节点的 `private-key` 使用私钥文件时内核无法启动
- 修复服务模式下，内核更新的 GEO 数据库不会同步回应用目录，导致使用新分类的规则无法通过校验
- 修复订阅的 DNS 配置变化后，「DNS 覆写」实际已关闭但开关仍显示开启且没有提示

**🖥️ Windows**

- Windows：修复安装程序重新安装或覆盖时未提示退出运行中应用，导致卸载报错或覆盖失败

</details>

<details>
<summary><strong> ✨ 新增功能 </strong></summary>


</details>

<details>
<summary><strong> 🚀 优化改进 </strong></summary>


</details>

## 下载地址

### Windows (不再支持Win7)
#### 正常版本(推荐)
- [64位(常用)](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_x64-setup.exe) | [ARM64(不常用)](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_arm64-setup.exe)

#### 内置Webview2版(体积较大，仅在企业版系统或无法安装webview2时使用)
- [64位](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_x64_fixed_webview2-setup.exe) | [ARM64](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_arm64_fixed_webview2-setup.exe)

### macOS
- [Apple M芯片](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_aarch64.dmg) | [Intel芯片](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_x64.dmg)

### Linux
#### DEB包(Debian系) 使用 apt ./路径 安装
- [64位](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.5.10/Clash.Verge_2.5.10_amd64.deb) | [ARM64](htt
```
</details>

---
### 📦 [unslothai/unsloth](https://github.com/unslothai/unsloth)
`⭐ Stars: 80,531` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.925-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) (2026-11-25)`

> **简介**：用于运行和训练法学硕士和扩散模型的本地 UI。支持 GGUF、MLX、Qwen3.8、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等。

**💡 核心亮点更新 (中文)**：
- **微调 Inkling 2 Mini 的错误修复** + 其他错误，MXC 沙箱升级
- **在 Unsloth Desktop 中微调 Inkling 2 Mini，速度提高 3 倍 + VRAM 减少 50%**。 [指南](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
- **更快的 Inkling 2 Mini 推理** 修复了不正确的最大上下文长度（推理速度加快 2-3 倍）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Inkling Fine-tuning

You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.

## Highlights

- **Bug fixes for finetuning Inkling 2 Mini** + other bugs, MXC sandbox upgraded
- **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
- **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
- **Faster `adamw_8bit`** up to 12% less time per step on small batches
- **Z-Image LoRA training on T4** 1.7x faster per step
- **`unsloth eval` on chat fine-tunes** now scores your own datasets in the model's chat format

## Inkling 2 training

- Train Inkling 2 Mini with LoRA or QLoRA, including the vision layers. It fits on Kaggle's 2x T4 at about 26 s per step, but not on a single 15 GB T4.
- Inkling 2 Small is supported too but needs about 290 GB of GPU memory in 4-bit.
- `save_pretrained_merged` with `merged_16bit` and `save_pretrained_gguf` now work for Inkling 2. `merged_4bit` is still not supported.
- A fine-tuned Inkling 2 Mini exports to a 17.5 GB `q4_k_m` GGUF that runs in llama.cpp. The export needs about 150 GB o
```
</details>

---
### 📦 [arc53/DocsGPT](https://github.com/arc53/DocsGPT)
`⭐ Stars: 18,389` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [1.2.0](https://github.com/arc53/DocsGPT/releases/tag/1.2.0) (2026-11-24)`

> **简介**：用于代理、助理和企业搜索的私人人工智能平台。内置代理生成器、深入研究、文档分析、多模型支持以及代理的 API 连接。

**💡 核心亮点更新 (中文)**：
* 添加十二个数据作为 https://github.com/arc53/DocsGPT/pull/3071 中预设的 MCP 连接器
* 修复（github）：从一个 tarball 请求读取存储库并报告速率限制，而不是通过 https://github.com/arc53/DocsGPT/pull/3188 跳过文件
* 修复（解析器）：在 https://github.com/arc53/DocsGPT/pull/3138 中对大文档进行分块时绑定分词器内存（#3130）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* chore(deps): bump fastembed to 0.9.1 and pillow to 13 by @dartpain in https://github.com/arc53/DocsGPT/pull/3186
* Add Twelve Data as an MCP connector preset by @Soumava-221B in https://github.com/arc53/DocsGPT/pull/3071
* fix(github): read repositories from one tarball request and report rate limits instead of skipping files by @dartpain in https://github.com/arc53/DocsGPT/pull/3188
* fix(parser): bound tokenizer memory when chunking large documents (#3130) by @sccalabr in https://github.com/arc53/DocsGPT/pull/3138
* Agent advanced settings by @pabik in https://github.com/arc53/DocsGPT/pull/3189
* Feature: Canva MCP connector preset #2911 by @NamanChaddha in https://github.com/arc53/DocsGPT/pull/3110
* feat: restrict agent API keys to allowed origins by @addu2612 in https://github.com/arc53/DocsGPT/pull/2960
* Save long agent runs in bounded continuation rounds by @dartpain in https://github.com/arc53/DocsGPT/pull/3187
* Stop chaining graph extraction calls and carry the graph over on sync by @dartpain in https://github.com/arc53/DocsGPT/pull/3190
* feat(security): SAFE_URL_ALLOWED_HOSTS operator allowlist for private-network URLs by @dartpain in https://github.com/arc53/DocsGPT/pull/3194
* Hide workflow run input documents from the answer's file list by @dartpain in https://github.com/arc53/DocsGPT/pull/3198
* UI fixes: agent avatars from S3, streaming scroll jump, Logs and guardrail table framing by @pabik in https://github.com/arc53/DocsGPT/pull/3196
*
```
</details>

---
### 📦 [lobehub/lobehub](https://github.com/lobehub/lobehub)
`⭐ Stars: 86,286` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.3.6](https://github.com/lobehub/lobehub/releases/tag/v2.3.6) (2026-11-24)`

> **简介**：🤯 LobeHub - 您团队中的超级代理。将超级代理添加到您的团队已使用的聊天中。他们自己承担工作，并且每周都会变得更好。

**💡 核心亮点更新 (中文)**：
- **团队和联系人的代理共享** — 通过卡片共享代理，向联系人或知道链接的任何人打开其设备，并在自己的页面上阅读访客对话。 （＃23524，＃23495，＃23738，＃23472，＃23741）
- **代理可以采取行动的渠道** - 代理通过一键卡请求连接器，列出并引导他们的线程，并将``变成真正的提及；人们可以搜索、静音和删除消息。 （＃23611，＃23699，＃23341，＃23288，＃23293，＃23602，＃23298）
- **市场** — 技能、连接器和代理现在位于一个目录中，拥有 175 个官方 MCP 服务器、GitHub 技能导入和已安装技能的更新。 （#23509、#23702、#23409、#23453、#23563）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Release v2.3.6

From PR #23789: https://github.com/lobehub/lobehub/pull/23789

# 🚀 LobeHub Release (20261124)

**Release Date:** November 24, 2026  
**Since v2.3.5:** 358 merged PRs · 12 contributors

> This release makes Agents easier to share and to work with in Channels, regroups Skills and Connectors into one Marketplace, and adds a Compact interface density across the app.

---

## ✨ Highlights

- **Agent Share for teams and contacts** — Share an Agent by card, open its device to contacts or anyone with the link, and read visitor conversations on their own page. (#23524, #23495, #23738, #23472, #23741)
- **Channels that Agents can act in** — Agents ask for connectors with one-click cards, list and steer their Threads, and turn `@Name` into real mentions; people can search, mute and delete messages. (#23611, #23699, #23341, #23288, #23293, #23602, #23298)
- **Marketplace** — Skills, Connectors and Agents now live in one catalog, with 175 official MCP servers, GitHub skill imports and updates for installed skills. (#23509, #23702, #23409, #23453, #23563)
- **On-demand tools** — Connected tools and skills are opt-in per Agent and load only when a run activates them, keeping prompts short and the prompt cache intact. (#23466, #23329, #23412, #23525, #23629)
- **Compact density** — A new Compact / Loose interface density, applied to Home, the sidebar, conversations and tasks. (#23406, #23467, #23501, #23542)
- **Character avatars** — An Agent's avatar can be picked as a ch
```
</details>

---
### 📦 [hiddify/hiddify-app](https://github.com/hiddify/hiddify-app)
`⭐ Stars: 34,617` &nbsp;|&nbsp; `💻 语言: Dart` &nbsp;|&nbsp; `🏷️ 最新版本: [v5.9.15](https://github.com/hiddify/hiddify-app/releases/tag/v5.9.15) (2026-11-19)`

> **简介**：多平台自动代理客户端，支持Sing-box、X-ray、TUIC、Hysteria、Reality、Trojan、SSH等。开源、安全、无广告。

**💡 核心亮点更新 (中文)**：
- **更智能的保持顶部。** 只有最快的代理运行，其他代理则停止运行。保留的代理
- **21 种新语言。** 现已完成九种翻译。
- **CPU 和电池消耗更轻。** 当没有人看到动画时，动画就会停止。连接按钮的

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Highlights
- **A smarter Keep top.** Only the fastest proxies run and the others are parked. A kept proxy
  that stops answering is replaced, and the parked ones are checked again every hour. Client
  endpoints, WARP included, take part too.
- **21 new languages.** Nine more translations are now complete.
- **Lighter on CPU and battery.** Animations stop when nobody can see them. The connect button's
  light costs much less to draw. The core uses only as many processors as its load needs and
  paces the reads of busy connections.
- **OpenVPN profiles.** The app reads `.ovpn` files and `ovpn://` links.
- **Psiphon gets through more often.** As the first hop, Psiphon scans CDN edges with Chrome's
  TLS handshake and connects through the ones that answer. You can change its country from the
  home page.
- **WARP keeps searching, and can search deeper.** WARP searches for up to 3 minutes and learns
  which noise and tunnel work on each network. When a WARP or Psiphon search finds nothing, the
  app offers a deep search.
- **Proxies that are not secure are marked.** A proxy that anyone on the way can read gets a red
  *Not secure* mark that explains why. The list shows each proxy's transport and security, such
  as `VLESS · XHTTP · REALITY`.
- **Subscriptions download on hard networks.** The core downloads them with Chrome's TLS
  handshake. When a download fails, the app says why and what to try.
- **The desktop core runs in a process of its own.** The app's
```
</details>

---
### 📦 [Dooy/chatgpt-web-midjourney-proxy](https://github.com/Dooy/chatgpt-web-midjourney-proxy)
`⭐ Stars: 6,804` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.26.9](https://github.com/Dooy/chatgpt-web-midjourney-proxy/releases/tag/v2.26.9) (2026-11-22)`

> **简介**：一个UI全部由chatgpt web、midjourney、gpts、suno、luma、runway、viggle、flux、ideogram、realtime、pika、udio完成；同时支持Web/PWA/Linux/Win/MacOS平台

**💡 核心亮点更新 (中文)**：
- 统一版本
- 更新默认模型

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# 2.26.9
- 统一版本
- 更新默认模型
```
</details>

---
### 📦 [labring/FastGPT](https://github.com/labring/FastGPT)
`⭐ Stars: 30,122` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.17.6](https://github.com/labring/FastGPT/releases/tag/v4.17.6) (2026-11-26)`

> **简介**：FastGPT 是一个建立在法学硕士基础上的知识平台，提供一整套开箱即用的功能，例如数据处理、RAG 检索和可视化 AI 工作流程编排，让您轻松开发和部署复杂的问答系统，无需进行大量设置或配置。

**💡 核心亮点更新 (中文)**：
- 更新 fastgpt-app（FastGPT 主服务）镜像 tag: v4.17.6
- 更新 fastgpt-pro（FastGPT 商业版）镜像 tag: v4.17.6

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 升级指南

### 镜像更新

- 更新 fastgpt-app（FastGPT 主服务）镜像 tag: v4.17.6
- 更新 fastgpt-pro（FastGPT 商业版）镜像 tag: v4.17.6

### 配置说明

使用 `HTTP_PROXY` / `HTTPS_PROXY` 访问 MCP 服务时，FastGPT 所在容器必须能通过本地 DNS 解析目标域名，代理必须支持向目标端口建立 CONNECT 隧道，包含明文 HTTP 的 80 端口或自定义端口。

需要直连的受控主机可通过 `NO_PROXY` 配置；直连请求仍执行 DNS 地址固定和 SSRF 校验。本次更新无需新增环境变量或执行应用升级脚本。

## 🐛 修复

1. 修复配置环境代理时 MCP 服务无法连接的问题，固定代理隧道连接的已校验 IP，防止代理侧重新解析域名绕过 SSRF 防护，并完善连接超时、取消与资源清理。
2. 修复插件重新运行后清空输入时，部分字段仍保留上一次的值或无法恢复默认值的问题。
3. 修复企业微信客户端在未开启 `sso.autoLogin` 时误跳转非企业微信 SSO 的问题；同时通过 `sso.autoLogin` 与 `WECOM_LOGIN_AUTO_REDIRECT` 两个开关组合控制企业微信终端内的自动跳转行为，无需更新 SSO 镜像。原仅依赖 `WECOM_LOGIN_AUTO_REDIRECT=true` 自动跳转的自建企业微信 SSO，升级后需开启全局 `sso.autoLogin` 才能继续在企业微信内自动跳转（开启后普通浏览器访问登录页也会自动跳转至 SSO）。
4. 修复 API 知识库同步部分目录时，如果接入方不支持查询目录详情，已导入的目录或文件可能被误删的问题。

**Full Changelog**: https://github.com/labring/FastGPT/compare/v4.17.5...v4.17.6
```
</details>

---
### 📦 [yihong0618/bilingual_book_maker](https://github.com/yihong0618/bilingual_book_maker)
`⭐ Stars: 9,962` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.3.3](https://github.com/yihong0618/bilingual_book_maker/releases/tag/v1.3.3) (2026-11-25)`

> **简介**：使用人工智能翻译制作双语 epub 书籍

**💡 核心亮点更新 (中文)**：
* 修复（epub）：在 https://github.com/yihong0618/bilingual_book_maker/pull/583 中保持双语导航目标的唯一性
* 修复（epub）：通过 https://github.com/yihong0618/bilingual_book_maker/pull/586 为仅包含 NCX 的书籍生成导航（#584，已修剪）
* 修复（epub）：通过 https://github.com/yihong0618/bilingual_book_maker/pull/584 为仅具有 NCX 的书籍生成导航

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Upgrade notes

- Without `--prompt`, the openai-format, anthropic and Gemini routes now send `prompt_template.json`'s system and user text (#589). An EPUB run started with the old built-in prompt no longer resumes. To finish it with the prompt it started with, pass the old text; or delete its `.temp.bin` cache to start again:

  ```sh
  --prompt 'Please help me to translate,`{text}` to {language}, please return only translated content not include the origin text'
  ```
- A PDF reading-edition bundle translated before this release is translated once more on its next run.

## What's Changed
* ci: run the 45-book EPUB corpus gate by @pc418 in https://github.com/yihong0618/bilingual_book_maker/pull/585
* fix(epub): keep bilingual navigation targets unique by @Kwan-Li in https://github.com/yihong0618/bilingual_book_maker/pull/583
* fix(epub): generate navigation for books with only an NCX (#584, trimmed) by @pc418 in https://github.com/yihong0618/bilingual_book_maker/pull/586
* fix(epub): generate navigation for books with only an NCX by @Kwan-Li in https://github.com/yihong0618/bilingual_book_maker/pull/584
* fix(epub): write a book whose table of contents is empty by @pc418 in https://github.com/yihong0618/bilingual_book_maker/pull/588
* ci: verify the cached epubcheck zip on every run by @pc418 in https://github.com/yihong0618/bilingual_book_maker/pull/587
* feat(prompt): the built-in prompt is prompt_template.json's pair; CI translates offline by @pc418 in https://github.co
```
</details>

---
### 📦 [1Panel-dev/1Panel](https://github.com/1Panel-dev/1Panel)
`⭐ Stars: 37,560` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.1](https://github.com/1Panel-dev/1Panel/releases/tag/v2.5.1) (2026-11-12)`

> **简介**：🔥 1Panel is a modern, open-source Linux server management panel and a lightweight AI management platform. 1Panel 是专门为 AI 服务器打造的管理面板。

**💡 核心亮点更新 (中文)**：
* 模型：添加了对连接外部 vLLM 实例并在概述中监控它们的支持 https://github.com/1Panel-dev/1Panel/pull/14402
* 模型：改进了 GPU 组卡布局和基于拓扑的排序，参见 https://github.com/1Panel-dev/1Panel/pull/14404
* 模型：改进了 vLLM 部署列表，并通过以下方式选择了图像拉取

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
[English](#en-v2.5.1) | [中文](#cn-v2.5.1)

<h3 id="en-v2.5.1">New Features</h3>

* Models: Added support for connecting external vLLM instances and monitoring them in Overview by @ssongliu in https://github.com/1Panel-dev/1Panel/pull/14402

### Enhancements

* Models: Improved GPU group card layouts and topology-based ordering by @ssongliu in https://github.com/1Panel-dev/1Panel/pull/14404
* Models: Improved the vLLM deployment list and made image pulling opt-in by @ssongliu

### Bug Fixes

* Models: Fixed issues with vLLM custom image synchronization and default image resets when switching versions by @ssongliu in https://github.com/1Panel-dev/1Panel/pull/14406
* Models: Fixed incorrect version matching for GB10 dual-node vLLM deployments and upgrades by @ssongliu in https://github.com/1Panel-dev/1Panel/pull/14407
* MCP Management: Fixed installation failures caused by a nonexistent default image version by @lan-yonghui in https://github.com/1Panel-dev/1Panel/pull/14411、https://github.com/1Panel-dev/1Panel/pull/14416
* Multi-Node: Fixed prerelease version handling during node upgrades by @ssongliu

<h3 id="cn-v2.5.1">新增功能</h3>

* 【模型】支持接入外部 vLLM 实例并纳入概览监控 by @ssongliu in https://github.com/1Panel-dev/1Panel/pull/14402

### 功能优化

* 【模型】优化 GPU 分组卡片布局并按拓扑排序 by @ssongliu in https://github.com/1Panel-dev/1Panel/pull/14404
* 【模型】优化 vLLM 部署列表展示并默认关闭镜像拉取选项 by @ssongliu

### 问题修复

* 【模型】修复了 vLLM 自定义镜像同步及版本切换时默认镜像重置异常的问题 by @ssongliu in https://github.com/1
```
</details>

---
### 📦 [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI)
`⭐ Stars: 29,196` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v6.14.4](https://github.com/invoke-ai/InvokeAI/releases/tag/v6.14.4) (2026-11-03)`

> **简介**：Invoke 是一款领先的创意引擎，它使用图像和视频生成模型，使专业人士、艺术家和爱好者能够使用最新的人工智能驱动技术生成和创建视觉媒体。该解决方案提供了业界领先的应用程序接口，并作为多个商业产品的基础。

**💡 核心亮点更新 (中文)**：
* 修复（deps）：将 Starlette 限制在 1.8 以下，以保持 Web UI 在 https://github.com/invoke-ai/InvokeAI/pull/10132 中加载

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
This is a maintenance release of InvokeAI. It fixes a [startup crash](https://github.com/invoke-ai/InvokeAI/issues/10119) that occurred when upgrading from 6.14.2 to 6.14.3 caused by a bug in the Starlette library.

## What's Changed
* chore(version): bump to 6.14.3 by @lstein in https://github.com/invoke-ai/InvokeAI/pull/10073
* fix(deps): cap Starlette below 1.8 to keep the web UI loading by @lstein in https://github.com/invoke-ai/InvokeAI/pull/10132


**Full Changelog**: https://github.com/invoke-ai/InvokeAI/compare/v6.14.3...v6.14.4
```
</details>

---
### 📦 [eosphoros-ai/DB-GPT](https://github.com/eosphoros-ai/DB-GPT)
`⭐ Stars: 20,347` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.8.3](https://github.com/eosphoros-ai/DB-GPT/releases/tag/v0.8.3) (2026-11-17)`

> **简介**：用于下一代 AI + 数据产品的开源代理 AI 数据助手。

**💡 核心亮点更新 (中文)**：
- 改进证据验证和报告恢复（#3348）
- 添加可配置的元数据有效负载索引 (#3305)
- 添加结构化和可追溯的数据分析报告（#3295）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## ✨ Enhancements

- improve evidence verification and report recovery (#3348)
- add configurable metadata payload indexes (#3305)
- Add structured and traceable data analysis reports (#3295)
- add dashboard workspace with Next.js 16 toolchain upgrade (#3278)
- add Keenable Search MCP connector template (#3227)
- tag Valkey clients with lib-name client\_info\_tag (#3282)
- add llm wiki index for knowledge module (#3276)
- add configurable runtime execution (#3272)
- add Serply search tool (#3243)
- add llm provider ui (#3241)
- add Synthorai as a proxy LLM provider (#3210)
- add observability trace for agent (#3212)

## 🐞 Bug fixes

- harden agent tool calling and report generation (#3373)
- preserve chart order in chat dashboards (#3381)
- return text from BaseOutputParser in streaming calls (#3363)
- confine get\_file to the session working directory (#3357)
- use the page offset when ranking hot apps (#3324)
- keep SQL comment stripping inside the \<sql> tag of api-call blocks (#3274)
- reject missing graph config (#3352)
- raise agentic completion budget and default generation timeout (#3341)
- unify builder skills and harden template creation (#3298)
- patch path traversal and SQL injection vulnerabilities (#3339)
- install tzdata and configure container timezone (#3219)
- treat bare ``` fences as code blocks in the markdown header splitter (#3273)
- fix knowledge space scoping and benchmark security (#3271)
- fix skills upload security (#32
```
</details>

---
### 📦 [The-Vibe-Company/quivr](https://github.com/The-Vibe-Company/quivr)
`⭐ Stars: 39,664` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.10.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.1) (2026-11-30)`

> **简介**：一个开源引擎，可将连续的内容流转化为搜索和监控。持久摄取、混合搜索、警报以及格式、模型和业务规则的插件。

**💡 核心亮点更新 (中文)**：
* **模态：** 在 CUDA 上保留 float32 像素值，以获得 >=0.999999 多模态余弦奇偶校验 ([#4169](https://github.com/The-Vibe-Company/quivr/issues/4169)) ([d50efb4](https://github.com/The-Vibe-Company/quivr/commit/d50efb479f3329ea7fdd94c854a667a4e6dac516))
* **postgres:** 当生成缺乏所有者覆盖时短路 spaceOwnerPresence ([#4168](https://github.com/The-Vibe-Company/quivr/issues/4168)) ([f8fbb0c](https://github.com/The-Vibe-Company/quivr/commit/f8fbb0c2bfddacc572390e2a929f8274c18e3063))
* **批量摄取：** 提高可配置的批量限制器上限，扩大提交批处理，并删除调度股票停顿 ([#4164](https://github.com/The-Vibe-Company/quivr/issues/4164)) ([e488912](https://github.com/The-Vibe-Company/quivr/commit/e48891295a0f36259255c977ab53bc16c2cb966f))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [2.10.1](https://github.com/The-Vibe-Company/quivr/compare/v2.10.0...v2.10.1) (2026-11-30)


### Bug Fixes

* **modal:** preserve float32 pixel_values on CUDA for &gt;=0.999999 multimodal cosine parity ([#4169](https://github.com/The-Vibe-Company/quivr/issues/4169)) ([d50efb4](https://github.com/The-Vibe-Company/quivr/commit/d50efb479f3329ea7fdd94c854a667a4e6dac516))
* **postgres:** short-circuit spaceOwnerPresence when generation lacks owner coverage ([#4168](https://github.com/The-Vibe-Company/quivr/issues/4168)) ([f8fbb0c](https://github.com/The-Vibe-Company/quivr/commit/f8fbb0c2bfddacc572390e2a929f8274c18e3063))


### Performance Improvements

* **bulk-ingest:** raise configurable bulk limiter ceiling, widen commit batching, and remove dispatch ticker stalls ([#4164](https://github.com/The-Vibe-Company/quivr/issues/4164)) ([e488912](https://github.com/The-Vibe-Company/quivr/commit/e48891295a0f36259255c977ab53bc16c2cb966f))
* **ingestion,image-metadata:** cascade thumbnail downscale, cache extension schemas, and eliminate S3 double-upload ([#4165](https://github.com/The-Vibe-Company/quivr/issues/4165)) ([f3abe56](https://github.com/The-Vibe-Company/quivr/commit/f3abe5691450c4fe9d03e8a90ce6c336e8ebca0a))
* **modal:** direct BF16 text forward, 64-item bulk batches, and L0/L2 lane isolation ([#4162](https://github.com/The-Vibe-Company/quivr/issues/4162)) ([b309634](https://github.com/The-Vibe-Company/quivr/commit/b309634012130f32c1dbf6a1024afc8c6020ad7c))
* **modal:** elim
```
</details>

---
### 📦 [langgenius/dify](https://github.com/langgenius/dify)
`⭐ Stars: 162,143` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [1.20.0](https://github.com/langgenius/dify/releases/tag/1.20.0) (2026-11-18)`

> **简介**：在一个协作工作空间上构建 Agentic 工作流程、RAG 管道，并提供丰富的 AI 模型和工具支持。在云、VPC 或自托管上部署，因此团队无需重建堆栈即可从原型转向生产。

**💡 核心亮点更新 (中文)**：
**Dify 1.20.0 让您的跟踪保持流畅，让您的知识库更安全。** 将跟踪导出到任何 OpenTelemetry 收集器，让 Langfuse 在其遗留摄取端点退役后继续工作，并在上传的知识文件出现之前扫描它们是否存在恶意软件。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**Dify 1.20.0 keeps your traces flowing and your knowledge bases safer.** Export traces to any OpenTelemetry collector, keep Langfuse working after its legacy ingestion endpoint retirement, and scan uploaded knowledge files for malware before they are indexed. Chatflows can show Agent tool activity as it happens, and personal access tokens let scripts and agents call the Dify OpenAPI on your behalf. The bundled plugin daemon is upgraded to **0.6.15-local**.

[New Features](#user-content-new-features) · [Configuration and Integration Changes](#user-content-configuration-and-integration-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)

## New Features

### New HITL: bring approvals into your team's messaging tools

**Integrate human review into your workflows via email and the messaging tools your team already uses.** New HITL introduces shared channels, centralized contacts, notification templates, and verified approval forms—allowing your team to configure recipients once and reuse them across Human Input nodes, and is now enabled by default (`NEXT_PUBLIC_ENABLE_HITL_IM=true`). (#44864, #45945)

* **Reach approvers where they work.** Configure email and an IM platform—**Slack, Feishu/Lark, Microsoft Teams, DingTalk, or WeCom**—to deliver workflow review requests through your team's existing channels.
* **Manage recipients in Contacts.** Sync IM directories and select approvers from a shared contact l
```
</details>

---
### 📦 [nextai-translator/nextai-translator](https://github.com/nextai-translator/nextai-translator)
`⭐ Stars: 25,095` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.55](https://github.com/nextai-translator/nextai-translator/releases/tag/v0.6.55) (2026-11-02)`

> **简介**：基于 ChatGPT API 的划词翻译浏览器插件和跨平台桌面端应用    -    Browser extension and cross-platform desktop application for translation based on ChatGPT API.

**💡 核心亮点更新 (中文)**：
- Windows OCR：当英语是第一 Windows 显示语言时识别中文（以及其他已安装的 OCR 语言）；以前只返回数字和拉丁单词，或者什么也没有返回（#1902，#1950，谢谢
- Windows OCR：识别文本中每个中文/日文字符之间不再有空格 (#1950)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
v0.6.55

- Windows OCR: recognize Chinese (and other installed OCR languages) when English is the first Windows display language; previously only digits and Latin words came back, or nothing (#1902, #1950, thanks @zhouzhendiao)
- Windows OCR: no more spaces between every Chinese/Japanese character in recognized text (#1950)
```
</details>

---
### 📦 [langchain-ai/langchain](https://github.com/langchain-ai/langchain)
`⭐ Stars: 150,174` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [langchain-core==1.8.5](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.5) (2026-11-25)`

> **简介**：代理工程平台。

**💡 核心亮点更新 (中文)**：
自 langchain-core==1.8.4 以来的变化

版本（核心）：1.8.5 (42103)
修复（核心）：在以后的流块上重用提供者消息 ID（42050）
文档（核心）：澄清 v3 运行时警告行为 (42040)
文档（核心）：阐明支持的流事件 API (42038)
r

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Changes since langchain-core==1.8.4

release(core): 1.8.5 (#42103)
fix(core): reuse provider message id on later stream chunks (#42050)
docs(core): clarify v3 runtime warning behavior (#42040)
docs(core): clarify supported streaming event APIs (#42038)
release(standard-tests): 1.2.0 (#41996)
release(text-splitters): 1.2.0 (#41998)
chore(deps): bump mistune from 3.3.3 to 3.3.4 in /libs/core (#41968)
```
</details>

---
### 📦 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)
`⭐ Stars: 188,229` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [autogpt-platform-beta-v0.12.1](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.1) (2026-11-26)`

> **简介**：AutoGPT 的愿景是为每个人提供易于使用和构建的人工智能。我们的使命是提供工具，以便您可以专注于重要的事情。

**💡 核心亮点更新 (中文)**：
- **从您登录的那一刻起就已连接。** 继续使用 Google 或继续使用 Microsoft 现在会在同一屏幕上连接您的电子邮件、文件和日历，因此 Otto 可以在第一次聊天时使用它们，无需额外的设置步骤。 (#16882)
- **为 Otto 提供更多服务。** Otto 现在可以连接到 Attio 和 Neon。技能会以自己的名称和徽标显示每个服务，并识别您已连接的服务，而不是要求您再次连接它。 （#16950、#17265、#17340、#17333、#17347）
- **与您保持联系的聊天。** 如果您在点击“发送”时连接断开，Otto 现在可以再次发送，而不会丢失您的消息。当 Otto 仍在完成答案时发送的消息会在与 Otto 聊天、构建器和内存中得到自己的回复。在另一个选项卡中打开的聊天会显示新回复，无需重新加载，按“停止”后，您的下一条消息将直接通过。 （＃17369，＃17249，＃17251，＃16504，＃17365，＃17292）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## ✨ Highlights

- **Connected from the moment you sign in.** Continue with Google or Continue with Microsoft now connects your email, files and calendar on the same screen, so Otto can use them from your first chat with no extra setup step. (#16882)
- **More services for Otto.** Otto can now connect to Attio and Neon. Skills show each service under its own name and logo, and recognise a service you've already connected instead of asking you to connect it again. (#16950, #17265, #17340, #17333, #17347)
- **Chats that keep up with you.** If your connection drops as you hit Send, Otto now offers Send again instead of losing your message. A message you send while Otto is still finishing its answer gets a reply of its own, in a chat with Otto, in the builder and in Memory. A chat open in another tab shows new replies without a reload, and after you press Stop, your next message goes straight through. (#17369, #17249, #17251, #16504, #17365, #17292)

---

## 🔒 Security

This release fixes several privately reported security issues. We'll publish the advisories once the fixes are live in production.

---

## 🧩 Also in this release

### Otto and AutoPilot

- Experts pick up where they left off. Hire back an expert you let go, and only the schedules that were running when you let it go start again. Changing an expert's trigger settings now saves, and a schedule that needs a key the expert hasn't been given is refused up front, with a pointer to where you grant it, instead of failing
```
</details>

---
### 📦 [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut)
`⭐ Stars: 8,995` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.5.2](https://github.com/rockbenben/ChatGPT-Shortcut/releases/tag/v4.5.2) (2026-11-04)`

> **简介**：Stop writing prompts from scratch — a searchable prompt library for ChatGPT, Claude, Gemini and Cursor · Русский 한국어 العربية हिन्दी ไทย ｜ 别再从头写提示词：现成的拿来就用，好用的收进自己的库

**💡 核心亮点更新 (中文)**：
**完整变更日志**：https://github.com/rockbenben/ChatGPT-Shortcut/compare/v4.5.1...v4.5.2

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
This release distinguishes network failures from genuinely empty states, enforces strict polling session isolation, and delivers noticeable performance gains across interactions.

### Fixed

- **Failure states separated from empty results**: Previously, network errors in comments, search, and collection feeds rendered misleading empty states ("No comments yet", "Prompt not found"). This update properly separates errors from empty data:
  - Network errors now surface a dedicated "Retry" action that bypasses the 60-minute cache suppression window.
  - Temporary network blips no longer falsely report prompts as deleted or inject incorrect `noindex` directives.
- **Session-scoped polling guards**: Switches between prompts immediately invalidate stale polling workers, preventing out-of-order responses from writing into newly opened cards.
- **Auth flow consistency**: Visiting community details or performing protected actions while logged out now opens the login modal directly rather than showing transient toasts.

### Added & Improved

- **Visibility badges & placeholder highlights**: Public prompts now feature a globe icon and clear visibility tooltips; bracketed `[placeholders]` are visually highlighted with replacement tips below the Copy button.
- **Performance optimizations (INP & LCP)**: Modals are preloaded during browser idle intervals and pointer events to eliminate chunk-loading delays (improved INP); offscreen community cards apply `content-visibility: auto
```
</details>

---
### 📦 [pionxzh/chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter)
`⭐ Stars: 2,917` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [userscript-v2.40.1](https://github.com/pionxzh/chatgpt-exporter/releases/tag/userscript-v2.40.1) (2026-11-29)`

> **简介**：导出并分享您的 ChatGPT 对话历史记录

**💡 核心亮点更新 (中文)**：
* 格式化官方导出中的写入块([0cf6b87](https://github.com/pionxzh/chatgpt-exporter/commit/0cf6b876619f38a05e5e0fa6d1cb4ed05b35827d))
* 在所有对话中包含固定项目的聊天 ([#426](https://github.com/pionxzh/chatgpt-exporter/issues/426)) ([b1f70cf](https://github.com/pionxzh/chatgpt-exporter/commit/b1f70cf8544507330218ade7f799c16b024fc285))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [2.40.1](https://github.com/pionxzh/chatgpt-exporter/compare/userscript-v2.40.0...userscript-v2.40.1) (2026-11-29)


### Bug Fixes

* format writing blocks in official exports ([0cf6b87](https://github.com/pionxzh/chatgpt-exporter/commit/0cf6b876619f38a05e5e0fa6d1cb4ed05b35827d))
* include chats of pinned projects in All conversations ([#426](https://github.com/pionxzh/chatgpt-exporter/issues/426)) ([b1f70cf](https://github.com/pionxzh/chatgpt-exporter/commit/b1f70cf8544507330218ade7f799c16b024fc285))
```
</details>

---
### 📦 [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent)
`⭐ Stars: 48,143` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [2.3.0](https://github.com/zhayujie/CowAgent/releases/tag/2.3.0) (2026-11-26)`

> **简介**：开源个人人工智能助理和代理线束。计划任务，运行工具和技能，利用记忆和知识进行自我进化。多代理、多模式、多渠道。轻量级、可扩展、单行安装。

**💡 核心亮点更新 (中文)**：
- **在手机上运行**：该应用程序包含完整的代理核心，因此不需要计算机或服务器。配置模型后，聊天、技能、记忆、知识库和计划任务都可用，数据存储在手机本地。
- **连接到其他设备**：扫描配对二维码以连接到计算机或服务器上的 CowAgent，然后通过手机继续对话、查看工件并管理任务。可以保存多个设备并随时切换。
- **电话功能**：在手机上运行时，代理可以打开应用程序和链接（导航、通话、短信、电子邮件）、获取您的位置、读取和写入日历、查找联系人、选择照片、共享文件以及检查设备状态。它会在每个操作之前询问，您可以选择始终允许它。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
🌐 [English](https://docs.cowagent.ai/releases/v2.3.0) | [中文](https://docs.cowagent.ai/zh/releases/v2.3.0)

## 📱 Mobile App

CowAgent now has a mobile app for iOS, Android, and HarmonyOS, on both phones and tablets. The app works in two ways: run the Agent directly on your phone, or connect to CowAgent on a computer or server.

> The app is in public beta. On iOS, install it through TestFlight; on Android, download the APK directly; on HarmonyOS, install it through the invitation test in Huawei AppGallery. The official release is coming to app stores soon. Scan the code on the [download page](https://cowagent.ai/download/#mobile) to install. Give it a try, and share issues or suggestions through [GitHub Issues](https://github.com/zhayujie/CowAgent/issues).

<Frame>
  <img src="https://cdn.jsdelivr.net/gh/zhayujie/cowagent-assets@main/screenshots/en/mobile-app.png" alt="Mobile app" width="800" />
</Frame>

- **Run on your phone**: the app includes the full Agent core, so no computer or server is needed. Once a model is configured, chat, skills, memory, the knowledge base, and scheduled tasks are all available, with data stored locally on the phone.
- **Connect to other devices**: scan a pairing QR code to connect to CowAgent on a computer or server, then continue conversations, view artifacts, and manage tasks from your phone. Multiple devices can be saved and switched at any time.
- **Phone capabilities**: when running on the phone, the Agent can open apps and li
```
</details>

---
### 📦 [lxhao61/integrated-examples](https://github.com/lxhao61/integrated-examples)
`⭐ Stars: 2,542` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [20261108](https://github.com/lxhao61/integrated-examples/releases/tag/20261108) (2026-11-08)`

> **简介**：以 Nginx 或 Caddy(v2 版) 配合 V2Ray(v4 版) 或 Xray、Caddy(v2 版) 加专用插件、Hysteria 等打造常用科学上网的优化配置及最优组合示例，且提供集成特定插件的 Caddy(v2 版) 文件，分享给大家食用及自己备份。

**💡 核心亮点更新 (中文)**：
以 Caddy 发行版 v2.11.9 源码加插件 forwardproxy、caddy-trojan、caddy-webdav、caddy-cloudflare-ip、caddy-trusted-cloudfront、caddy-dns/cloudflare、caddy-dns/duckdns、caddy-dns/tencentcloud、caddy-events-exec、caddy-l4、jsonc-adapter 基于稳定版 go1.27.3 定制编译而成，其额外应用及特点如下：
1、

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
以 Caddy 发行版 v2.11.9 源码加插件 forwardproxy、caddy-trojan、caddy-webdav、caddy-cloudflare-ip、caddy-trusted-cloudfront、caddy-dns/cloudflare、caddy-dns/duckdns、caddy-dns/tencentcloud、caddy-events-exec、caddy-l4、jsonc-adapter 基于稳定版 go1.27.3 定制编译而成，其额外应用及特点如下：
1、支持 NaiveProxy 应用（服务端）。采用 ZihaoFU245 大源码，支持 UoT。
2、支持 Trojan-Go 应用（服务端）。
3、支持 WebDAV 协议的网盘应用（服务端）。
4、支持启用可信任 Cloudflare IPs，可实现使用 Cloudflare CDN 后也能获取到客户端真实 IP。
5、支持启用可信任 Cloudfront IPs，可实现使用 Cloudfront CDN 后也能获取到客户端真实 IP。
6、支持由 Cloudflare 解析的域名以 DNS-01 验证方式申请及更新 TLS 证书、支持由 Cloudflare 解析的域名可 ECH 发布。
7、支持由 DuckDNS 解析的域名以 DNS-01 验证方式申请及更新 TLS 证书。
8、支持由 TencentCloud 解析的域名以 DNS-01 验证方式申请及更新 TLS 证书。
9、支持事件执行应用，可解决相关程序不支持‘证书热更新’问题。
10、支持 Caddy 的第 4 层（TCP/UDP）应用，可实现 SNI 分流共用 TCP/UDP 端口（含定向 UDP 转发）。SNI 分流共用 TCP 端口时支持 PROXY protocol 发送，即发送真实来源 IP 和端口给后端。
11、支持 Caddy 可使用 JSONC 格式配置文件（即可保留注释使用）。​

注意：如果版本小于 v2.10.2 升级，请参阅如下 v2.10.2 相关提示。
```
</details>

---
### 📦 [mack-a/v2ray-agent](https://github.com/mack-a/v2ray-agent)
`⭐ Stars: 22,534` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.5.42](https://github.com/mack-a/v2ray-agent/releases/tag/v3.5.42) (2026-11-23)`

> **简介**：Xray、Tuic、hysteria2、sing-box 八合一一键脚本

**💡 核心亮点更新 (中文)**：
- 修复 Hysteria2 端口跳跃链接和二维码，使用单一连接端口，并通过 mport 传递跳跃范围
- Hysteria2 上下行带宽可分别填 0，订阅和二维码省略对应字段
- 修复 sing-box 未设置默认出站时误用 SOCKS5 节点的问题，保留原有默认出站，无原有出站时回退直连

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
fix(脚本): 修复 Hysteria2 订阅、SOCKS5 默认出站及 REALITY 目标残留问题

- 修复 Hysteria2 端口跳跃链接和二维码，使用单一连接端口，并通过 mport 传递跳跃范围
- Hysteria2 上下行带宽可分别填 0，订阅和二维码省略对应字段
- 修复 sing-box 未设置默认出站时误用 SOCKS5 节点的问题，保留原有默认出站，无原有出站时回退直连
- 新增 SOCKS5 节点后提示添加分流规则，并将所选入站和账号作为规则的默认选项
- 卸载订阅时清理订阅状态及指向该监听地址的 REALITY 目标，删除配置失败时中止当前流程
```
</details>

---
### 📦 [electerm/electerm](https://github.com/electerm/electerm)
`⭐ Stars: 15,744` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v5.20.0](https://github.com/electerm/electerm/releases/tag/v5.20.0) (2026-11-27)`

> **简介**：免费开源终端/ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice客户端(Linux, Mac, Windows, Android, HarmonyOS, iOS)

**💡 核心亮点更新 (中文)**：
- **新的桌面更新程序。** 启动更新，Electterm 会自动从最快的可用镜像下载新版本。确认安装后，更新程序将关闭 Electterm，替换旧文件，然后重新打开应用程序 (#4812)
- **使用多个关键字搜索书签。** 输入“prod web”以查找与两个单词匹配的书签。添加 `!backup` 以将备份条目排除在结果之外 (#4830)
- **启动时恢复工作区。** 在“设置”中启用工作区恢复，以便在下次启动 Electterm 时重新打开布局和书签选项卡 (#4822)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### Major updates

- **New desktop updater.** Start an update and Electerm automatically downloads the new version from the fastest available mirror. Once you confirm installation, the updater closes Electerm, replaces the old files, and reopens the app (#4812)
- **Search bookmarks with multiple keywords.** Type `prod web` to find bookmarks matching both words. Add `!backup` to leave backup entries out of the results (#4830) by @wsaaaqqq
- **Restore your workspace on startup.** Enable workspace restoration in Settings to reopen your layout and bookmarked tabs the next time you start Electerm (#4822)
- **Manage SSH tunnels during a session.** Add, start, or stop tunnels from the session toolbar (#4808)

### Improvements

- Electerm starts faster on Windows thanks to improved certificate loading (#4807)

### Security fix

- Fixed an issue where a folder name could trigger an unintended command when Electerm changed directories in a Windows terminal such as Git Bash or WSL (#4809)

### Bug fixes

- SSH tabs now stay open after an idle timeout so you can read the last terminal output
- Fixed a startup issue with the Linux `.tar.gz` download (#4819)
- Fixed a shortcut that could paste selected terminal text twice (#4821)

-----

### 重大更新

- **新版桌面更新程序。** 开始更新后，Electerm 会自动从最快的镜像站下载新版。确认安装后，更新程序会自动关闭 Electerm、替换旧文件，再重新打开应用 (#4812)
- **书签搜索支持多个关键词。** 输入 `prod web` 可以找到同时匹配这两个词的书签，再加上 `!backup` 就能排除包含 `backup` 的结果 (#4830) by @wsaaaqqq
- **启动时恢复工作区。** 在设置中开启
```
</details>

---
### 📦 [pbatard/rufus](https://github.com/pbatard/rufus)
`⭐ Stars: 38,550` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.16](https://github.com/pbatard/rufus/releases/tag/v4.16) (2026-11-17)`

> **简介**：可靠的 USB 格式化实用程序

**💡 核心亮点更新 (中文)**：
* 最终解决[愚蠢的 AMI NTFS 驱动程序错误](https://github.com/pbatard/AmiNtfsBug)，以便运行时 UEFI 媒体验证可以在 AMI 搞砸的数百万台 PC 上运行
* 最后报告 USB 3.2+ 设备（USB 3.2 = 20 Gbps、USB 4.0 = 40 Gpbs、USB 4.1 = 80 Gbps — 看，USB 论坛，这真的没那么难！）
* 修复运行时 UEFI 媒体验证期间不考虑 CA 2023 更新的文件

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
* Finally work around that [stupid AMI NTFS driver bug](https://github.com/pbatard/AmiNtfsBug), so that runtime UEFI media validation can work on the millions of PCs that AMI screwed up
* Finally report USB 3.2+ devices (USB 3.2 = 20 Gbps, USB 4.0 = 40 Gpbs, USB 4.1 = 80 Gbps &mdash; See, USB Forum, it's really NOT that hard!)
* Fix the CA 2023 updated files not being taken into account during runtime UEFI media validation
* Fix the "Silent" installation option being potentially applied even when all dependencies aren't met (#3008)
* Fix a regression where "Write as ESP" used the whole drive, instead of the expected 1 GB partition
* Fix WUE timezone duplication for non English locales (#3070, #2499) and reinstate the use of dots in local usernames (#3057)
* Add classic right click context menu restoration to the QoL improvements option (courtesy of @Fredolx , #3007)
* Drop the ever problematic use of Group Policies when disabling the _"Do you want to format this drive?"_ prompt (#3042)
* Improve raw image partition (re)mount (courtesy of @jaredhagel2, #3002)
* Update embedded [GRUB](https://gitlab.com/gnu_grub/grub) to version 2.16
* Update [libcdio](https://github.com/libcdio/libcdio-C) to latest
* Update the official UEFI DBX URLs, since they were changed by Microsoft
* Address multiple vulnerabilities, courtesy of @indep-arg, @andife, Adam Korczynski, @SilentSobs and @kasparovabi: 
  - GHSA-hhx4-pjqh-499x, GHSA-hrxr-p5wv-qxm2, GHSA-6xgr-6q48-jwxr, GHSA-xh22-8p
```
</details>

---
### 📦 [qier222/YesPlayMusic](https://github.com/qier222/YesPlayMusic)
`⭐ Stars: 33,812` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.0.0](https://github.com/qier222/YesPlayMusic/releases/tag/v3.0.0) (2026-11-23)`

> **简介**：一个更美观的桌面音乐播放器，用于本地文件、媒体服务器和插件。适用于 macOS、Windows 和 Linux。

**💡 核心亮点更新 (中文)**：
- **唱片架音乐库**：专辑像实体唱片一样排列在架子上，配合底部时间轴快速定位
- **Coverflow**：复刻 iPod 和 iTunes 上的经典 Coverflow，翻阅专辑、歌手和歌曲
- **本地音乐**：添加音乐文件夹即可播放，自动读取封面和歌词

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
老朋友们，YesPlayMusic 终于更新了！（对，没跑路）

这次带来的是船新版本：用 Flutter 从头重写，界面全部重新设计，原生运行，不再是套壳网页，安装包也小了不少，来看看都有什么新东西 👇

### ✨ 新特性

- **唱片架音乐库**：专辑像实体唱片一样排列在架子上，配合底部时间轴快速定位
- **Coverflow**：复刻 iPod 和 iTunes 上的经典 Coverflow，翻阅专辑、歌手和歌曲
- **本地音乐**：添加音乐文件夹即可播放，自动读取封面和歌词
- **插件**：在线音乐由插件提供，可接入 Jellyfin、Emby、Plex 等媒体服务器，也可以参考 [插件开发指南](https://github.com/qier222/YesPlayMusic/blob/main/docs/plugins.md) 自己开发
- **AI 助手**：通过 MCP 让 AI Agent 帮你找歌、播放、管理队列和歌单，在 设置 → MCP 中开启
- **系统集成**：支持 macOS 媒体键和控制中心
- **多语言**：支持简体中文、繁体中文、English、日本語、한국어、Deutsch、Français、Español、Русский

### 💡 从旧版升级

- 3.0 是一个全新的应用，官方不再提供网易云音乐。想听在线的歌，可以装插件：去 [yesplaymusic-plugin](https://github.com/topics/yesplaymusic-plugin) 找找别人做好的，或者照着 [插件开发指南](https://github.com/qier222/YesPlayMusic/blob/main/docs/plugins.md) 自己写一个
- 旧版的代码保留在 [`1.x`](https://github.com/qier222/YesPlayMusic/tree/1.x) 分支，之后不再更新

### 📦 下载

- **macOS**：下载 `.dmg`，只支持 M 系列芯片的 Mac
- **Windows**：下载 `-setup.exe` 安装，或者下载 `-portable.zip` 解压直接用；如果 Windows 提示「已保护你的电脑」，点「更多信息」再点「仍要运行」
- **Linux**：下载 `.tar.gz`，需要先装 libmpv

感谢这些年一直在用 YesPlayMusic 的每一位！希望新版本能继续陪你听歌。

---

Long time no see! YesPlayMusic is finally back (and no, it's not dead).

3.0 is a ground-up rewrite in Flutter with an all-new design. It's a proper native app now, not a web page in a wrapper, and it's a lot lighter too. Here's what's new 👇

### ✨ What's New

- **Album shelf**: Your albums line up on a shelf like a real record collection, with a timeline along the bottom to get aroun
```
</details>

---
### 📦 [pymumu/smartdns](https://github.com/pymumu/smartdns)
`⭐ Stars: 11,471` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [Release48.5](https://github.com/pymumu/smartdns/releases/tag/Release48.5) (2026-11-20)`

> **简介**：A local DNS server to obtain the fastest website IP for the best Internet experience, support DoT, DoH, DoQ. 一个本地DNS服务器，获取最快的网站IP，获得最佳上网体验，支持DoH，DoT，DoQ。

**💡 核心亮点更新 (中文)**：
* 修复（conf）：在 https://github.com/pymumu/smartdns/pull/2497 中使用 https:// URL 为 server-http3 保留 HTTP/3

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 更新内容 
* 修复HTTP2，HTTP3协议相关的BUG
* 修改一些crash问题。

## What's Changed
* fix(conf): keep HTTP/3 for server-http3 with an https:// URL by @Dv2Corn in https://github.com/pymumu/smartdns/pull/2497

## New Contributors
* @Dv2Corn made their first contribution in https://github.com/pymumu/smartdns/pull/2497


**欢迎参与贡献**：https://github.com/pymumu/smartdns/issues/1918
**贡献请加QQ群**：1033365479

smartdns帮助文档：https://pymumu.github.io/smartdns/
非静态版本下载：https://github.com/PikuZheng/smartdns/releases/
APK包安装方法：https://pymumu.github.io/smartdns/install/openwrt/

**Full Changelog**: https://github.com/pymumu/smartdns/compare/Release48.4...Release48.5
```
</details>

---
### 📦 [XTLS/Xray-core](https://github.com/XTLS/Xray-core)
`⭐ Stars: 43,253` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v26.11.9](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9) (2026-11-09)`

> **简介**：X射线，穿透一切。也是最好的 v2ray 核心。魔法发生的地方。适合多种用途的开放平台。

**💡 核心亮点更新 (中文)**：
- **TRX(Tron)/USDT/USDC: `TNrDh5VSfwd4RPrwsohr6poyNTfFefNYan`**
- **TON：`UQApeV-u2gm43aC1uP76xAC1m6vCylstaN1gpfBmre_5IyTH`**
- **BTC：`1JpqcziZZuqv3QQJhZGNGBVdCBrGgkL6cT`**

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### [XDRIVE transport: Release notes & more optimizations for the Google Drive backend](https://github.com/XTLS/Xray-core/pull/7352)

### [Chrome 155+ fingerprint by default, untargeted by TSPU yet](https://github.com/XTLS/Xray-core/issues/7259#issuecomment-6733195752)

## Sponsors

[![Remnawave](https://github.com/user-attachments/assets/a22d34ae-01ee-441c-843a-85356748ed1e)](https://docs.rw)

[![Happ](https://github.com/user-attachments/assets/14055dab-e8bb-48bd-89e8-962709e4098e)](https://happ.su)

[![BlancVPN](https://github.com/user-attachments/assets/9145ea7d-5da3-446e-8143-710dba4292c3)](https://blanc.link/0SIDK7Z)

[**Sponsor Xray-core**](https://github.com/XTLS/Xray-core/issues/3668)

## Donation & NFTs

### [Collect a Project X NFT to support the development of Project X!](https://opensea.io/item/ethereum/0x5ee362866001613093361eb8569d59c4141b76d1/1)

[<img alt="Project X NFT" width="150px" src="https://raw2.seadn.io/ethereum/0x5ee362866001613093361eb8569d59c4141b76d1/7fa9ce900fb39b44226348db330e32/8b7fa9ce900fb39b44226348db330e32.svg" />](https://opensea.io/item/ethereum/0x5ee362866001613093361eb8569d59c4141b76d1/1)

- **TRX(Tron)/USDT/USDC: `TNrDh5VSfwd4RPrwsohr6poyNTfFefNYan`**
- **TON: `UQApeV-u2gm43aC1uP76xAC1m6vCylstaN1gpfBmre_5IyTH`**
- **BTC: `1JpqcziZZuqv3QQJhZGNGBVdCBrGgkL6cT`**
- **XMR: `4ABHQZ3yJZkBnLoqiKvb3f8eqUnX4iMPb6wdant5ZLGQELctcerceSGEfJnoCk6nnyRZm73wrwSgvZ2WmjYLng6R7sR67nq`**
- **SOL/USDT/USDC: `3x5NuXHzB5APG6vRinPZcsUv5uk
```
</details>

---

## <span id="-实用开源精选">📦 实用开源精选</span>

### 📦 [Reukix/Reloc](https://github.com/Reukix/Reloc)
`⭐ Stars: 3,752` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.7](https://github.com/Reukix/Reloc/releases/tag/v1.0.7) (2026-11-29)`

> **简介**：iOS配件级定位模拟器(iAP2 / MFi-v3 / NMEA)

**💡 核心亮点更新 (中文)**：
- **内部地图方向箭头跟随**：Apple 地图与自绘瓦片地图（OSM / ArcGIS / 卫星）在轨迹模拟、虚拟摇杆及中段起跑预览时自动切换为可旋转方向箭头标点，实时随轨迹前进航向旋转（Apple 地图双指旋转视角时同步保持方向锁定）。
- **手绘轨迹支持续画与分段撤销**：单指画完一节后支持保留绘图态，双指平移或缩放地图后可从蓝色终点磁吸续接下一节（靠近最初绿色起点松手自动闭合绕圈），退出绘图后也提供独立「续画」入口，撤销升级为最多 20 层分段撤销栈。
- **轨迹模拟自由调节配速**：步行与跑步模式下支持按配速（步进 `5s/km`）直接滑动及 `-` / `+` 微调；点击配速或速度胶囊可在模拟前与模拟中途实时打开自由配速面板，支持精确到 1 秒的「分 / 秒」调节、常用配速一键切换及 `km/h` 直接输入。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Reloc v1.0.7

### 更新

- **内部地图方向箭头跟随**：Apple 地图与自绘瓦片地图（OSM / ArcGIS / 卫星）在轨迹模拟、虚拟摇杆及中段起跑预览时自动切换为可旋转方向箭头标点，实时随轨迹前进航向旋转（Apple 地图双指旋转视角时同步保持方向锁定）。
- **手绘轨迹支持续画与分段撤销**：单指画完一节后支持保留绘图态，双指平移或缩放地图后可从蓝色终点磁吸续接下一节（靠近最初绿色起点松手自动闭合绕圈），退出绘图后也提供独立「续画」入口，撤销升级为最多 20 层分段撤销栈。
- **轨迹模拟自由调节配速**：步行与跑步模式下支持按配速（步进 `5s/km`）直接滑动及 `-` / `+` 微调；点击配速或速度胶囊可在模拟前与模拟中途实时打开自由配速面板，支持精确到 1 秒的「分 / 秒」调节、常用配速一键切换及 `km/h` 直接输入。
- **页面内一键切换预设路线**：轨迹卡片新增横向已保存预设快捷栏，一键切换已保存路线及对应配速、循环与停靠目标配置，标题栏右侧新增独立书签按钮快速保存当前路线。
- **拟真卫星遥测与 EGM96 大地水准面**：在 `$GPGGA` / `$GPRMC` 报文中引入随时间自然缓慢波动的卫星数、HDOP、微漂移速度/航向与内置 EGM96 全球大地水准面起伏值，并新增 Stash 防回弹代理规则支持。
- **新增阿拉伯语支持与动态 RTL 排版**：新增完整阿拉伯语（`ar`）界面与系统权限本地化（现共支持 6 种语言），修复阿拉伯语与其他语言动态切换后界面及画中画引导页未及时反转排版方向的问题；同步提供中 / 英 / 日 / 阿四语 README 与完整常见问题说明。

---

### What's New

- **Directional Heading Arrow on Internal Maps**: Both Apple Maps and custom Web Mercator tile maps (OSM / ArcGIS / Satellite) now switch to a smoothly rotating directional arrow puck during trajectory simulation, joystick roaming, and mid-route start previews, staying aligned with movement bearing (including when rotating Apple Maps).
- **Freehand Stroke Continuation & Multi-Segment Undo**: Stay in drawing mode after finishing a stroke to pan/zoom with two fingers and magnetically continue drawing from the blue tail dot (or return to the green start dot to close a loop), plus a dedicated Continue button on the route card and a 20-step segment undo stack.
- **Free Pace & Speed Adjustment**: Walking and running mode
```
</details>

---
### 📦 [a3974892-cmd/wakeloom](https://github.com/a3974892-cmd/wakeloom)
`⭐ Stars: 62` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.21.5](https://github.com/a3974892-cmd/wakeloom/releases/tag/v1.21.5) (2026-11-09)`

> **简介**：暂无项目描述

**💡 核心亮点更新 (中文)**：
- 修复旧用户更新后的桌面图标：刷新 Windows 的旧 EXE 图标缓存，将指向当前程序的桌面快捷方式更新为 W 图标，保留启动目标与参数。
- 仅发布 Windows；保留 Colab 本地和网关模式，不包含已撤回的 Kaggle 接入。
- AI 对话新增代码块复制、双方消息时间及上下文整理，保留近期完整问答和失败反馈，显示实际带入的历史、附件与技能内容。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- 修复旧用户更新后的桌面图标：刷新 Windows 的旧 EXE 图标缓存，将指向当前程序的桌面快捷方式更新为 W 图标，保留启动目标与参数。
- 仅发布 Windows；保留 Colab 本地和网关模式，不包含已撤回的 Kaggle 接入。
- AI 对话新增代码块复制、双方消息时间及上下文整理，保留近期完整问答和失败反馈，显示实际带入的历史、附件与技能内容。
- 附件可按内容读取 APK、EXE 等程序文件的静态结构和文字；不会执行上传程序，不代表模型能读取所有二进制内容。
- 为已接入的 Qwen3.8、DeepSeek-R1-70B-Q5 增加可选自动执行：文件、终端与独立浏览器工具，检查执行结果，阻止重复失败，暂停求助并在补充后继续。用户须单独开启；实际执行效果取决于模型。
- 自动执行日志支持收起、隐藏和调整高度；任务设置窗口不会因点击背景误关闭。
- 新增独立的 Qwen 1M 纯文字实验配置，修正运行时上下文对齐校验；不修改原有文字/视觉配置。需要足够的 GPU 和内存，1M 长输入效果仍待实际验证。
- 改善大模型导入的磁盘占用与容量检查；在校验完成后复用已下载文件，保留失败回退和空间保护。
- 本地 GPU 申请使用独立超时及 HTTP/1.1 兼容连接；网络断开后查询同一次申请，避免盲目重发，增加诊断信息。不能改变 Colab 的账户限制或 GPU 库存。
- 桌面更新保留现有设置、聊天、附件和技能；自动执行与界面改进无需重新部署正常运行的网关。需要新启动套件或 1M 配置的网关用户请按配套说明单独升级。
```
</details>

---
### 📦 [storytold/craft-anything](https://github.com/storytold/craft-anything)
`⭐ Stars: 45,985` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.1](https://github.com/storytold/craft-anything/releases/tag/v0.6.1) (2026-11-12)`

> **简介**：制作任何东西：了解任何软件的工作原理，并制作自己的软件。

**💡 核心亮点更新 (中文)**：
* 通过 https://github.com/storytold/craft-anything/pull/1348 将 Mach-O 零填充部分保留在文件支持的部分数据 (R3.12) 之外
* 在填充添加的 SQLite 列（R3.12）时读取小数位分隔符 https://github.com/storytold/craft-anything/pull/1318
* 在报告 Rust 依赖项 (R3.12) 之前验证 Cargo 包版本：https://github.com/storytold/craft-anything/pull/1329

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* Keep Mach-O zero-fill sections out of file-backed section data (R3.12) by @Afloat16 in https://github.com/storytold/craft-anything/pull/1348
* Read decimal digit separators when filling added SQLite columns (R3.12) by @Afloat16 in https://github.com/storytold/craft-anything/pull/1318
* Verify Cargo package versions before reporting Rust dependencies (R3.12) by @Afloat16 in https://github.com/storytold/craft-anything/pull/1329
* Read the Swift standard type SQ as Equatable (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/pull/1350
* Let a Deep build through Claude Code start subagents again (R2.2, #1105) by @justinjohn0306 in https://github.com/storytold/craft-anything/pull/1351
* Decode Swift protocols named in a protocol list (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/pull/1353
* Read the kind letter of Swift addressors (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/pull/1354
* Name the right generic parameter in Swift associated types (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/pull/1355
* Name Swift allocating initialisers init outside classes (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/pull/1356
* Keep parentheses around Swift optional function types (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/pull/1357
* Decode Swift enum case symbols (R3.12) by @Chr0mium24 in https://github.com/storytold/craft-anything/p
```
</details>

---
### 📦 [kenzok8/compile-package](https://github.com/kenzok8/compile-package)
`⭐ Stars: 165` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [2026.11.29-22/48_arm_cortex-a9_vfpv3-d16](https://github.com/kenzok8/compile-package/releases/tag/2026.11.29-22/48_arm_cortex-a9_vfpv3-d16) (2026-11-29)`

> **简介**：small-package仓库，每日更新插件编译

**💡 核心亮点更新 (中文)**：
定时更新插件，推送发布 💤:

[下载链接] (https://dllkids.xyz/packages/arm_cortex-a9_vfpv3-d16/)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
定时更新插件，推送发布 💤:

[下载链接] (https://dllkids.xyz/packages/arm_cortex-a9_vfpv3-d16/)
```
</details>

---
### 📦 [jxxghp/MoviePilot](https://github.com/jxxghp/MoviePilot)
`⭐ Stars: 12,183` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.2.17](https://github.com/jxxghp/MoviePilot/releases/tag/v3.2.17) (2026-11-29)`

> **简介**：NAS媒体库自动化管理工具

**💡 核心亮点更新 (中文)**：
- **媒体库观看状态**：支持为绑定的 Emby、Jellyfin、Plex 账号手动标记或取消已播放，完善按当前账号查询的真实未看集数，减少观看状态与媒体服务器不一致的问题。
- **媒体服务器兼容**：恢复旧版 Emby 绑定用户的最近入库，补充不同播放版本对应的章节信息。
- **音乐整理**：修复本地音乐整理后繁简信息不一致、年份或日期标签缺失的问题，并保留已有完整日期。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 本次更新内容

- **媒体库观看状态**：支持为绑定的 Emby、Jellyfin、Plex 账号手动标记或取消已播放，完善按当前账号查询的真实未看集数，减少观看状态与媒体服务器不一致的问题。
- **媒体服务器兼容**：恢复旧版 Emby 绑定用户的最近入库，补充不同播放版本对应的章节信息。
- **音乐整理**：修复本地音乐整理后繁简信息不一致、年份或日期标签缺失的问题，并保留已有完整日期。
- **片名识别**：改善中英文连写片名的 TMDB 识别，减少因片名粘连导致的识别失败。
- **站点数据**：规范猪猪、Sunny 站点的分享率精度，统一按三位小数四舍五入。
- **前端插件页面**：补齐常用组件、图标和主题样式，改善表单与弹层的显示一致性；修复下拉菜单裁切、阴影叠加及部分环境下菜单内容不显示的问题。

## 完整变更记录

- chore(release): publish v3.2.17 (#7670) by @jxxghp ([84b08a7](https://github.com/jxxghp/MoviePilot/commit/84b08a79b5bc3f9af8435f1ec7291137fb51400b))
- fix(plex): preserve requested item identifier by @jxxghp ([f6babcf](https://github.com/jxxghp/MoviePilot/commit/f6babcfa74e4240e82581a42b997dbf9c1c3434e))
- feat(API): 增加订阅活动起止时间筛选 (#7671) by @wikrin ([f9ed9b1](https://github.com/jxxghp/MoviePilot/commit/f9ed9b1d89564bacda8375d0271b4419ba94b7e6))
- fix(plugin): preserve legacy API route declarations (#7676) by @jxxghp ([151a454](https://github.com/jxxghp/MoviePilot/commit/151a4547e10cc07051fdb7fd05b10479fecedb7d))
- fix(docker): wait for supervisor shutdown after stop signals (#7677) by @jxxghp ([64a8dc1](https://github.com/jxxghp/MoviePilot/commit/64a8dc1ebbe93773d75cc2dbedfa106415cd7039))

## 版本对比

[完整 Compare](https://github.com/jxxghp/MoviePilot/compare/v3.2.16...v3.2.17)
```
</details>

---
### 📦 [LibreDWG/libredwg](https://github.com/LibreDWG/libredwg)
`⭐ Stars: 1,690` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [0.15](https://github.com/LibreDWG/libredwg/releases/tag/0.15) (2026-11-28)`

> **简介**：libredwg 的官方镜像。带有 CI 挂钩和夜间发布。公关没问题

**💡 核心亮点更新 (中文)**：
主要功能发布。

现在支持编码到所有版本和所有 DXF 往返且没有 ODA 错误。
许多其他安全性和错误修复。
dwg2SVG 和 dwg2ps 现已弃用，请改用新的 dwgplot。
我们现在使用 mmap 作为输入文件

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
A major feature release.

Encoding to all versions and all DXF roundtrips without ODA errors are now supported.
Many other security and bugfixes.
dwg2SVG and dwg2ps are now deprecated, use the new dwgplot instead.
We use now mmap for input files.
Big-endian support.
See https://www.gnu.org/software/libredwg/ and [NEWS](https://github.com/LibreDWG/libredwg/blob/0.15/NEWS)

Here are the compressed sources:
http://ftp.gnu.org/gnu/libredwg/libredwg-0.15.tar.gz (21MB)
http://ftp.gnu.org/gnu/libredwg/libredwg-0.15.tar.xz (11MB)

Here are the GPG detached signatures[*]:
http://ftp.gnu.org/gnu/libredwg/libredwg-0.15.tar.gz.sig
http://ftp.gnu.org/gnu/libredwg/libredwg-0.15.tar.xz.sig

Use a mirror for higher download bandwidth:
https://www.gnu.org/order/ftp.html

Here are for now all the sources and binaries:
https://github.com/LibreDWG/libredwg/releases/tag/0.15

Here are the SHA256 checksums:
```
916801cc25e5a549ce3d64819c5e37d50e326169294783284d4b03a354cf5bee  libredwg-0.15.tar.gz
fa24ad4798fcb68ac3432bc6658f037a58d094bde764fa2ca32d86a25266b48d  libredwg-0.15.tar.xz
d1470a554df855d6adc6423e6e6dc564ff1ac64506d552c34816ce6b454e23da  libredwg-0.15-win64.zip
4d7569af124021fa510cf6c0549922f8f0c0fb202389015ed9e516ce20356c46  libredwg-0.15-win32.zip
```

[*] Use a .sig file to verify that the corresponding file (without the
.sig suffix) is intact. First, be sure to download both the .sig file
and the corresponding tarball. Then, run a command like this:
```
</details>

---
### 📦 [sandboxie-plus/Sandboxie](https://github.com/sandboxie-plus/Sandboxie)
`⭐ Stars: 20,149` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.19.1](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1) (2026-11-21)`

> **简介**：Sandboxie Plus 和 Classic

**💡 核心亮点更新 (中文)**：
![0 5 5](https://user-images.githubusercontent.com/3890945/105014988-575cb680-5a41-11eb-90d5-d942d28184b2.png)

发行说明

Sandboxie-Plus 1.19.1 在 SandMan 中引入了人工智能辅助故障排除。新的“使用 AI 代理进行故障排除”工具库

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
![0 5 5](https://user-images.githubusercontent.com/3890945/105014988-575cb680-5a41-11eb-90d5-d942d28184b2.png)

### Release Notes

Sandboxie-Plus 1.19.1 introduces AI-assisted troubleshooting in SandMan. The new “Troubleshoot with an AI Agent” toolbar button lets you connect an MCP-compatible AI client to investigate a sandbox issue. The feature is off by default and uses a local named pipe with a one-time pairing code. SandMan shows you the exact configuration changes or commands the agent proposes and asks for approval each time. You can review the session history and choose whether to submit an issue report with the agent’s findings and a log of the actions taken.

This release fixes two performance problems. Sandboxed applications that frequently look up localized strings or resources could suffer severe slowdowns, including frame rate drops in games. Those lookups now benefit from Windows’ cached language settings again. Sandboxie also removes a configuration locking bottleneck that forced concurrent process launches to wait on one another.

Sandbox border labels can now appear on any of the four window edges. A dedicated Box Border tab lets you choose the font, position and text orientation. The built-in INI editors gain optional line numbers and Ctrl+G navigation, and the new CustomProcessCommandLine setting lets you conditionally add, remove or replace arguments when launching a sandboxed process.

Version 1.19.1 also restores Windows 7 compatibility after a
```
</details>

---

## <span id="-系统与开发者工具">🛠️ 系统与开发者工具</span>

### 📦 [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)
`⭐ Stars: 4,511` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.5.0](https://github.com/google-gemini/gemini-api-cli/releases/tag/v0.5.0) (2026-11-20)`

> **简介**：Gemini API 的（实验性）CLI

**💡 核心亮点更新 (中文)**：
* 4be8e6663650367bf0b745716da4595fc6137c57 壮举：将“text_normalization”添加到“SpeechConfig”（Gemini API）。
* 07adfc8840c19ee1d36c205910b51351c5204cae feat(environments)：在gemini平台上公开CreateEnvironmentRequest.env
* fbefcda7b1754888b1a688a91e55aec64e35c458 文档（自托管）：将代理版本更新为 antigravity-preview-09-2026

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Changelog
* 6f2da79f0590acb39f3414ed8502f49859d75e4a chore(cli): bump CLI version to v0.5.0
* 4be8e6663650367bf0b745716da4595fc6137c57 feat: Add `text_normalization` to `SpeechConfig` (Gemini API).
* 07adfc8840c19ee1d36c205910b51351c5204cae feat(environments): expose CreateEnvironmentRequest.env on the gemini platform
* fbefcda7b1754888b1a688a91e55aec64e35c458 docs(self-hosted): update agent version to antigravity-preview-09-2026
* d018a0cb5151682c43c3523f2eb9f23a2183f49b fix: update sdk enum
* 55b46fd403cbb4929d2c5fe1422325422ac773a5 feat(sdk): Add tool retrieval and function result schemas in public SDK
* fa3396e9d458b2cc82252c7bec21488627d11889 feat(environments): introduce self-hosted BYOS mode, system_instruction, custom_config, and environment_key in SDKs and CLI
* 489139b877ea034c6fd1c30db0cb7de9ff321b69 feat(cli): onboard generated `voices` command group and add TTS `--style` and `--voice-prompt`
* 07908f93053fee452d649eb6d308952948b3fd53 Update Cloudflare self-hosted sandbox docs with one-click deploy and secrets configuration
* 911b5fc8a1e99950f9c45defd730f1636d46fa33 feat(interactions): expose static file processing options
* 8ba7ea0b19f75ae9a152a0df4bb205eff4cfbb19 feat(cli): make gemini-4-hydrogen the default model
* d01d70c41e186943833dcb2cdd01fe7e2189b170 feat: Add tool search types to the Interactions SDKs
* 2030ff16e8b4e0e815c358e7a5156a9e5bb40191 feat(interactions): add gemini-4-hydrogen to Model enum
* 9785062b83cde661b1b9fe32d4c418838eaf009b feat: Add `
```
</details>

---
### 📦 [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)
`⭐ Stars: 3,022` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.1.11](https://github.com/physicsdolphin/nv-uefi-unlocker/releases/tag/v2.1.11) (2026-11-08)`

> **简介**：适用于 Windows Linux Hackintosh 和所有 EFI 可启动系统 (Rust) 的 UEFI 预驱动程序 NVIDIA GPU 解锁器：SEC2 洗涤器 -> FWSEC/WPR2 -> 签名引导程序 -> V67 四写入负载，回读验证。在大多数 RTX 20 30 40 系列上经过验证。

**💡 核心亮点更新 (中文)**：
- Windows：扫描 DriverStore，从 `.inf` 解析 `DriverVer`，多仓库取最新；
- Linux：`/usr/lib|/lib|/run/current-system` firmware 下 `sort -V` 取最高版本；
- 本地路径 = **badge 模式**：版本钉定豁免（实测依据见下），fwimage+fwsignature 由同一容器天然成对；

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# nv-uefi-unlocker v2.1.11

**v2.1.11 — 制盘下载与 GSP 来源的结构性升级（本地优先）+ TU106 台架五版本 GSP 谱系实测**

## 主要变化 / What's new

### 1. 本地驱动 GSP 成为默认资产来源（badge 模式）/ Local driver GSP is now the default asset source ("badge mode")

多数制盘机都装着 NVIDIA 驱动——驱动仓库里本来就带着分代 GSP 固件（Windows `C:\Windows\System32\DriverStore\FileRepository\nv*inf_amd64_*\gsp_ga10x.bin + gsp_tu10x.bin`；Linux `/usr/lib/firmware/nvidia/<版本>/gsp_*.bin`，NixOS 等另探 `/run/current-system/firmware/`）。**v2.1.11 起 `make-usbroot` 默认优先取本地驱动的 GSP，找不到才回退网络下载**：

- Windows：扫描 DriverStore，从 `.inf` 解析 `DriverVer`，多仓库取最新；
- Linux：`/usr/lib|/lib|/run/current-system` firmware 下 `sort -V` 取最高版本；
- 本地路径 = **badge 模式**：版本钉定豁免（实测依据见下），fwimage+fwsignature 由同一容器天然成对；
- pre-52x 老驱动（单一多代 `gsp.bin`，无 `.fwimage` 段）会被指名拒绝并回退下载链；
- **显式参数**：`-UtilsSource arch|run|cachyos|local`（bash `--utils-source`）可钉定任一通道，`local` = 只用本地驱动 GSP；下载通道的哈希闸语义不变。

**效果**：装了 N 卡驱动的机器上，315 MB 的 nvidia-utils 下载默认消失，只剩 26 MB kernel-source（booter/BL/scrubber 的 BINDATA 内嵌在 `nvlddmkm.sys` 里，不是可拷贝文件，仍走钉定下载）。实测兼容的旧 assets 二进制同样可用（`gsp-sections` 早已存在，无新依赖）。

Most stick-building machines already have the NVIDIA driver installed, and the driver store ships the split GSP firmware ELFs. `make-usbroot` now tries the LOCAL driver's GSP first and falls back to the pinned downloads only when no local store is found: `auto = local DriverStore (badge mode) -> Arch archive -> first-party NVIDIA .run -> CachyOS cache`; pin one route with `-UtilsSource arch|run|cachyos|local`. Local is badge mode (vers
```
</details>

---
### 📦 [Atlas-OS/Atlas](https://github.com/Atlas-OS/Atlas)
`⭐ Stars: 22,348` &nbsp;|&nbsp; `💻 语言: PowerShell` &nbsp;|&nbsp; `🏷️ 最新版本: [0.6.2](https://github.com/Atlas-OS/Atlas/releases/tag/0.6.2) (2026-11-27)`

> **简介**：对 Windows 的开放式轻量级修改，旨在优化性能、隐私和可用性。

**💡 核心亮点更新 (中文)**：
- **准备就绪会自行运行。** Atlas Manager 会检查您的电脑、下载 Atlas 并安装 Windows 和 Microsoft Store 更新，而无需您介入。当更新需要重新启动时，它可以在短暂的倒计时后为您重新启动，并在您登录后继续。
- **更简单的安装。** 您的选择位于一页上，并选择了推荐的答案。 Windows 安全功能会自行打开，并在其开关关闭后继续运行。
- **新默认值。** **关闭省电**和**关闭VBS**默认选择，VBS选项命名需要内存完整性的反作弊。关闭省电功能后，Windows 不再关闭设备以节省电量。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Download **AtlasManager.exe** to install Atlas 0.6.2, update an existing installation or create a Windows ISO.
This release brings a redesigned Atlas Manager that gets your PC ready by itself, along with fixes for install and update failures reported since 0.6.1. Atlas still supports Windows 11 **25H2 and 26H2**.

## Updating from 0.6.1, 0.6.0, 0.5.0 or 0.4.1

Back up your important files, open the new Atlas Manager and choose **Update to Atlas**.
Older versions of Atlas Manager can't install this release and ask you to download this one.
Select **Keep my choices** to carry over your Atlas settings or **Choose again** to review them.
Atlas 0.4.0 and earlier need a fresh Windows installation. [Update guide](https://atlasos.net/docs/upgrade/upgrade/)

## Installing for the first time

Choose **Create an Atlas ISO**, then write it to a USB drive. [Installation guide](https://atlasos.net/docs/install/)

## What's new

- **Get ready runs by itself.** Atlas Manager checks your PC, downloads Atlas and installs Windows and Microsoft Store updates without you stepping in. When an update needs a restart, it can restart for you after a short countdown and carries on after you sign in.
- **A simpler install.** Your choices are on one page with the recommended answers selected. Windows Security opens by itself and moves on once its switches are off.
- **New defaults.** **Turn off power saving** and **Turn off VBS** are selected by default, and the VBS choice names the anti-cheats that nee
```
</details>

---
### 📦 [Icalingua-plus-plus/Icalingua-plus-plus](https://github.com/Icalingua-plus-plus/Icalingua-plus-plus)
`⭐ Stars: 3,379` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.26.10](https://github.com/Icalingua-plus-plus/Icalingua-plus-plus/releases/tag/v2.26.10) (2026-11-15)`

> **简介**：QQ等客户端。 ：电子：

**💡 核心亮点更新 (中文)**：
* 增加 收藏管理功能
* 增加 QQ 闪传功能
* 增加 新的协议

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* 增加 收藏管理功能
* 增加 QQ 闪传功能
* 增加 新的协议
* 修复 milky 私聊房间名字处理异常的问题
* 修复 多图消息的编辑重发只有一张图的问题
* 修复 部分商城表情无法查看的问题
* 优化 夜间模式表现
* 优化 搜索索引的消息总数计算，避免全表 count 占满连接池 by @shenjackyuanjie in https://github.com/Icalingua-plus-plus/Icalingua-plus-plus/pull/843
* 优化 闪传与收藏管理页面交互 by @ttimochan in https://github.com/Icalingua-plus-plus/Icalingua-plus-plus/pull/853

**Full Changelog**: https://github.com/Icalingua-plus-plus/Icalingua-plus-plus/compare/v2.26.8...v2.26.10
```
</details>

---
### 📦 [assimp/assimp](https://github.com/assimp/assimp)
`⭐ Stars: 13,347` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v6.0.6](https://github.com/assimp/assimp/releases/tag/v6.0.6) (2026-11-09)`

> **简介**：官方开放资产导入器库存储库。将 40 多种 3D 文件格式加载到一个统一且干净的数据结构中。

**💡 核心亮点更新 (中文)**：
* 修复俳句上的构建 https://github.com/assimp/assimp/pull/5255
* 减少 JoinVerticesProcess::ProcessMesh() 中的内存消耗 https://github.com/assimp/assimp/pull/5252
* 修复：在 https://github.com/assimp/assimp/pull/5258 中添加对无效输入参数的检查

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* Fix building on Haiku by @Begasus in https://github.com/assimp/assimp/pull/5255
* Reduce memory consumption in JoinVerticesProcess::ProcessMesh() signi… by @ockeymm in https://github.com/assimp/assimp/pull/5252
* Fix: Add check for invalid input argument by @kimkulling in https://github.com/assimp/assimp/pull/5258
* Replace an assert by a error log. by @kimkulling in https://github.com/assimp/assimp/pull/5260
* Extension of skinning data export to GLB/GLTF format by @fvbj in https://github.com/assimp/assimp/pull/5243
* Fix output floating-point values to fbx by @Riv1s-sSsA01 in https://github.com/assimp/assimp/pull/5265
* Update ImproveCacheLocality.cpp by @kimkulling in https://github.com/assimp/assimp/pull/5268
* Update Readme.md by @kimkulling in https://github.com/assimp/assimp/pull/5277
* Deep arsdk bone double free by @kimkulling in https://github.com/assimp/assimp/pull/5291
* Fix Spelling error by @JulianKnodt in https://github.com/assimp/assimp/pull/5295
* use size in order to be compatible with float and double by @sloriot in https://github.com/assimp/assimp/pull/5270
* Fix: Add missing transformation for normalized normals. by @kimkulling in https://github.com/assimp/assimp/pull/5301
* Fix: Implicit Conversion Error by @Ipomoea in https://github.com/assimp/assimp/pull/5271
* Fix add checks for indices by @kimkulling in https://github.com/assimp/assimp/pull/5306
* Update FBXBinaryTokenizer.cpp by @kimkulling in https://github.com/as
```
</details>

---

## <span id="-影音媒体与下载">🎬 影音媒体与下载</span>

### 📦 [mikf/gallery-dl](https://github.com/mikf/gallery-dl)
`⭐ Stars: 20,702` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.32.21](https://github.com/mikf/gallery-dl/releases/tag/v1.32.21) (2026-11-21)`

> **简介**：用于从多个图像托管站点下载图像库和集合的命令行程序

**💡 核心亮点更新 (中文)**：
- **补充**
- [fastpic] 添加 `image` 提取器 ([`gh#9886`](https://github.com/mikf/gallery-dl/issues/9886))
- [topfaps] 添加支持 ([`cb#281`](https://codeberg.org/mikf/gallery-dl/issues/281) [`pr#595`](https://codeberg.org/mikf/gallery-dl/pulls/595))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Active development has moved to [Codeberg](https://codeberg.org/mikf/gallery-dl)\
(see [[Announcement] Moving to Codeberg](https://github.com/mikf/gallery-dl/issues/9374) for details)

https://codeberg.org/mikf/gallery-dl/releases/tag/v1.32.21

-------------------

### Extractors
- **Additions**
  - [fastpic] add `image` extractor ([`gh#9886`](https://github.com/mikf/gallery-dl/issues/9886))
  - [topfaps] add support ([`cb#281`](https://codeberg.org/mikf/gallery-dl/issues/281) [`pr#595`](https://codeberg.org/mikf/gallery-dl/pulls/595))
- **Removals**
  - [E621] remove `e6ai.net`
- **aryion**
  - extract `date_uploaded` metadata ([`cb#632`](https://codeberg.org/mikf/gallery-dl/issues/632))
- **celebforum**
  - fix `KeyError: 'articleSection'` ([`cb#635`](https://codeberg.org/mikf/gallery-dl/issues/635))
  - support `/thread/` URLs, fix `forum` extractor ([`cb#635`](https://codeberg.org/mikf/gallery-dl/issues/635))
- **Danbooru**
  - don't send session cookies with API keys ([`cb#638`](https://codeberg.org/mikf/gallery-dl/issues/638) [`gh#9902`](https://github.com/mikf/gallery-dl/issues/9902))
- **e621**
  - update to new API response layout ([`cb#645`](https://codeberg.org/mikf/gallery-dl/issues/645) [`cb#649`](https://codeberg.org/mikf/gallery-dl/issues/649) [`gh#9895`](https://github.com/mikf/gallery-dl/issues/9895))
  - normalize `v2` API responses & request `mode=extended` ([`pr#647`](https://codeberg.org/mikf/gallery-dl/pulls/647) [`gh#9898`](https:/
```
</details>

---
### 📦 [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager)
`⭐ Stars: 19,656` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.5.2](https://github.com/anefzaoui/misterdownloadmanager/releases/tag/v0.5.2) (2026-11-09)`

> **简介**：isterdownloadmanager：终极开源、无尘室下载管理器，使用纯 Rust 从头编写，适用于 Windows、Mac 和 Linux

**💡 核心亮点更新 (中文)**：
- **Torrent → 文件…**：任何 torrent 的 torrent 文件列表（正在运行、已停止或已完成），带有一个用于选择每个文件的框（也是文件属性中的文件…按钮）。
- **下载列表中的 torrent 两列** ([#357](https://github.com/anefzaoui/misterdownloadmanager/issues/357))：**对等点**（Torrent 在运行时已连接的那些人，播种者和吸血者）和 **分享率**（在 **传输率** 之后，它发送的内容与它占用的内容）。在他们到达那里之前保存的布局。
- 扩展的**此页面上的媒体**可以在其页面之后命名文件：**使用页面标题作为媒体文件名前缀**将页面标题放在文件自己的名称之前。安装时关闭。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**On a Mac?** The `-experimental` files are fresh builds for Mac (Apple Silicon and Intel) that we haven't tried ourselves yet. Want to be among the first? Give them a go and tell us how it went in an [issue](https://github.com/anefzaoui/misterdownloadmanager/issues).

A big fixes release: YouTube and video downloads, crashes and freezes, downloads on slow disks, the Mac helper, plus a Safari extension, far more file types and a few new columns and options.

### Added

- **Torrent → Files…**: the list of a torrent's files for any torrent, running, stopped or finished, with a box to choose each (also a Files… button in File Properties).
- **Two columns for torrents in the download list** ([#357](https://github.com/anefzaoui/misterdownloadmanager/issues/357)): **Peers** (those a torrent has connected while it runs, seeders and leechers alike) and **Share ratio** (what it has sent against what it took), after **Transfer rate**. A layout saved before them gets them there.
- The extension's **Media on this page** can name a file after its page: **Prefix media file names with the page title** puts the page's title before the file's own name. Off as installed.
- **Far more file types taken from the browser by default** ([#382](https://github.com/anefzaoui/misterdownloadmanager/issues/382)): AI models and datasets (GGUF, SAFETENSORS, CKPT, PT, ONNX, PARQUET...), 3D and CAD (GLB, FBX, OBJ, STL, BLEND, STEP...), design and camera RAW files, ebooks, Office files, DAT, disk images and sp
```
</details>

---
### 📦 [Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN)
`⭐ Stars: 3,044` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.8](https://github.com/Kianuni/Erosion-CN/releases/tag/v1.0.8) (2026-11-28)`

> **简介**：iOS / iPadOS 国行 Apple 智能、eSIM 与 MobileGestalt 系统配置工具箱（中英双语 · 防白苹果安全加固版） | Bootloop-Safe iOS / iPadOS MobileGestalt, Apple Intelligence & eSIM Toolbox (EN/ZH)

**💡 核心亮点更新 (中文)**：
- Split file and folder picking into two dedicated menu entries in `FileBrowserView` with automatic container write-access grants and streaming copies without memory spikes.
- Added a collision prompt when destination names already exist: **Keep Both** (auto-numbered renaming with paired SQLite companion sync) or **Replace** (atomic safe swap).
- Added **Select Items… / 选择文件…** in the top-right action menu with **Select All / Deselect All** controls and a bottom action bar supporting **Batch Share / 批量分享**, **Batch Zip / 批量打包**, and **Batch Delete / 批量删除** (with destructive confirmation and per-item failure reporting).

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Erosion-CN v1.0.8 (Build 33)

> [!IMPORTANT]
> **System Compatibility / 系统兼容性提示**  
> - **Supported / 完整支持**：`iOS / iPadOS 27.0 – 27.2.1` and `27.3 beta 1` (`24C503*`).  
> - **Patched / 已封堵**：Apple patched `worse_query` starting in **`iOS 27.3 beta 2` (`24C5049d+`)**. Do **NOT** update past `27.3 beta 1` if you rely on Erosion-CN.

---

### What's New / 更新内容

1. **Dedicated "Import Files" (Multi-Select) & "Import Folder" (Recursive Copy) / 拆分「导入文件（多选）」与「导入文件夹（递归复制）」** *(Thanks to [@leopoldchou](https://github.com/leopoldchou) in [#75](https://github.com/Kianuni/Erosion-CN/issues/75) / 感谢 [@leopoldchou](https://github.com/leopoldchou) 在 [#75](https://github.com/Kianuni/Erosion-CN/issues/75) 提出)*
   - Split file and folder picking into two dedicated menu entries in `FileBrowserView` with automatic container write-access grants and streaming copies without memory spikes.
   - Added a collision prompt when destination names already exist: **Keep Both** (auto-numbered renaming with paired SQLite companion sync) or **Replace** (atomic safe swap).

2. **Multi-Select Mode & Batch Action Bar / 多选模式与底部批量操作栏**
   - Added **Select Items… / 选择文件…** in the top-right action menu with **Select All / Deselect All** controls and a bottom action bar supporting **Batch Share / 批量分享**, **Batch Zip / 批量打包**, and **Batch Delete / 批量删除** (with destructive confirmation and per-item failure reporting).

3. **Destructive Delete Confirmations & Actionable Error Alerts / 删除二次确认弹窗与真实错误提示**
   - Added
```
</details>

---
### 📦 [ziyuanhuishequ/release-downloader](https://github.com/ziyuanhuishequ/release-downloader)
`⭐ Stars: 162` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.6.9](https://github.com/ziyuanhuishequ/release-downloader/releases/tag/v1.6.9) (2026-11-28)`

> **简介**：批量下载 GitHub Release 并自动归档：免安装 exe（Windows/macOS）+ 浏览器扩展（Chrome/Edge/Firefox）。扩展国内免魔法直连 GitHub，下载走 20 条加速线路池 + 多线程分片，实测可破50M/S

**💡 核心亮点更新 (中文)**：
- **新增 Android 分类**：`.apk / .aab / .apks / .xapk`，文件名里带 `android` 的也算；
- **新增 Linux 分类**：`.deb / .rpm / .AppImage / .snap / .flatpak`，
- **补上 win7 / win8 / win10 / win11 的识别**：`xxx-win7-x64-portable.zip` 以前认不出是 Windows；

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 桌面版 1.6.9：安卓、Linux 安装包也能自动认出来了

以前只认 Windows（`.exe/.msi`）和 macOS（`.dmg/.pkg`），
**安卓的 `.apk/.aab`、Linux 的 `.deb/.rpm/.AppImage` 全被当成「其他」**，
混在一个 `Others/` 文件夹里，还得自己挑。

以 [`qianyiai/KuroCat v5.1.3`](https://github.com/qianyiai/KuroCat/releases/tag/v5.1.3) 为例，现在扫描完就是：

```
下载/KuroCat/Windows/KuroCat-v5.1.3-Windows-x64-5.1.3-x64-setup.exe
下载/KuroCat/macOS/KuroCat-v5.1.3-macOS-universal-macos-universal.dmg
下载/KuroCat/Linux/KuroCat-v5.1.3-Linux-x64-linux-amd64.AppImage
下载/KuroCat/Android/KuroCat-Android-v5.1.3-android.apk
```

具体改动：

- **新增 Android 分类**：`.apk / .aab / .apks / .xapk`，文件名里带 `android` 的也算；
- **新增 Linux 分类**：`.deb / .rpm / .AppImage / .snap / .flatpak`，
  以及 `linux / ubuntu / debian / fedora / musl / gnu` 这类命名；
- **补上 win7 / win8 / win10 / win11 的识别**：`xxx-win7-x64-portable.zip` 以前认不出是 Windows；
- 顶部统计改成「Windows N · macOS N · Linux N · 安卓 N · 其他 N」，
  平台角标新增 Linux（琥珀色）和 Android（绿色）；
- 快捷勾选多两个按钮：**仅 Linux**、**仅安卓**；
- 版本号改为只读 `Cargo.toml`：`APP_VERSION` 和 User-Agent 都走 `CARGO_PKG_VERSION`，
  以后不会再出现「代码 1.6.9、exe 属性 1.6.8」这种错位；
- 加了 `classify()` 的回归测试，KuroCat 那 10 个资源 + 常见命名都有断言。

## 同一版浏览器扩展

扩展在 [ext-v1.4.7](https://github.com/ziyuanhuishequ/release-downloader/releases/tag/ext-v1.4.7)：
面板体积不再把 sha256 摘要当大小，归档同样改成「项目名/系统/」，也支持安卓筛选。
桌面版和扩展共用同一套目录习惯，下完都在一起。

## 安装

- **Windows**：下载 `GitHub-Release-Downloader-Desktop-v1.6.9.exe`，双击即用，免安装。
- **macOS**：下载 `GitHub-Release-Downloader-macOS-v1.6.9-universal.zip`（Intel + Apple 芯片通用），
  解压后把 `GitHubReleaseDownloader.app` 拖进「应用程序
```
</details>

---
### 📦 [threerocks/sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video)
`⭐ Stars: 1,322` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.1.0](https://github.com/threerocks/sweety-handdraw-video/releases/tag/v3.1.0) (2026-11-11)`

> **简介**：从主题或文章制作完整手绘讲解视频：按部位描线、逐字书写、VoiceStudio 配音、五项内置制作依赖。

**💡 核心亮点更新 (中文)**：
- **油画**：块面写生的顺序：起稿 → 脸 → 头发 → 五官 → 衣服 → 背景 → 推近深入 → 落款。每笔有自己的压力、含色量和弯度；脸从暗部成片往外长，手离开一块区域时不留洞；轮廓不再是锯齿；最后几笔厚涂亮部。
- **素描**：一笔就是一支铅笔的一条线，石墨叠加变深，不从成品里「取」深浅。先起形，头发先用笔侧铺色调再画发丝，五官早早定下深色；揉擦、提亮时换纸擦笔和橡皮。
- **动漫插画**：草稿 → 线稿（每根线一笔画完，有入笔和出锋）→ 平涂（每块先沿边走一笔，再一条不抬笔的来回路线涂满，背景先整片涂满再画上面的植物）→ 阴影、高光 → 渐变 → 眼睛 → 签名。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# v3.1.0

新增人像绘画实验室（`labs/oil-portrait/`）：给一张人像照片，得到一部「一笔一笔画出来」的过程视频，三种画法：油画、素描、动漫插画。整个流程是一条命令，换用较小的模型来驱动也能得到同样的片子。

手绘口播 Skill 本身（`skills/sweety-handdraw-video/`）与 v3.0.2 相同，安装包只更新了版本号。人像绘画在仓库里运行，不在安装包里。

## 1. 一条命令出片

```bash
python3 labs/oil-portrait/make.py setup                          # 第一次：检查环境，缺人脸关键点环境会自动装
python3 labs/oil-portrait/make.py run 照片.jpg --kind sketch      # oil | sketch | anime | all
python3 labs/oil-portrait/make.py status                         # 每个任务的验收结论和成片路径
```

流程：照片裁成 2:3（以脸为中心）→ 图像模型画线稿、分区图、目标画 → 自动标注五官 → 规划笔画 → 出片 → 配乐 → 封面 → 验收。成片在 `output/paint/`：带音乐的 `film.mp4`、无声版、成品图、目标画、无水印封面和验收报告。

以前要靠人（或驱动工具的模型）看图决定的事，现在都在代码里：

| 以前 | 现在 |
|---|---|
| 看图手写眼睛、嘴、鼻子、脸的坐标 | `annotate.py`：人脸关键点（MediaPipe，单独的环境）加分区图算出来，带合理性检查（左右眼、上下顺序、都在脸内） |
| 按照片改提示词（「按照片补充…」） | 固定的通用提示词 |
| 看生成的图能不能用 | 自动校验：和照片对不对得上（偏了就挪回去）、是不是这张照片、分区图是不是四种纯色；不合格重画，最多 3 次 |
| 选裁剪、签名位置、音乐、手 | 固定规则 |
| 看成片好不好 | `check.py` 九项验收：片长、开场封面、结尾停留、手的移动、漏涂、和目标画的相似度、眼睛标注落在瞳孔上、响度、交付文件 |

给模型的操作手册是 `labs/oil-portrait/RUNBOOK.md`，仓库根目录的 `CLAUDE.md` 指向它。

## 2. 三种画法

- **油画**：块面写生的顺序：起稿 → 脸 → 头发 → 五官 → 衣服 → 背景 → 推近深入 → 落款。每笔有自己的压力、含色量和弯度；脸从暗部成片往外长，手离开一块区域时不留洞；轮廓不再是锯齿；最后几笔厚涂亮部。
- **素描**：一笔就是一支铅笔的一条线，石墨叠加变深，不从成品里「取」深浅。先起形，头发先用笔侧铺色调再画发丝，五官早早定下深色；揉擦、提亮时换纸擦笔和橡皮。
- **动漫插画**：草稿 → 线稿（每根线一笔画完，有入笔和出锋）→ 平涂（每块先沿边走一笔，再一条不抬笔的来回路线涂满，背景先整片涂满再画上面的植物）→ 阴影、高光 → 渐变 → 眼睛 → 签名。

三种都是：开场先显示成品 0.5 秒再淡出到空白画布，结尾镜头缓推、展示成品 6 秒。

## 3. 没有手，只有笔尖

用户转来的网友反馈：「其实没有那只手是更好的……用苹果的笔触来代替，一笔笔画完。」现在默认不再画握笔的手，只显示平板绘画软件那样的笔尖光标：落笔时是笔刷大小的圆圈加当前颜色
```
</details>

---
### 📦 [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee)
`⭐ Stars: 32,680` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.0](https://github.com/KnifeLemon/Filee/releases/tag/v2.5.0) (2026-11-16)`

> **简介**：免费的开源文件转换器。通过拖放功能离线转换 263 格式 — 图像、PDF、Word、Excel、PowerPoint、HWP/HWPX、视频、音频、电子书和档案。无需上传，无需 Office。

**💡 核心亮点更新 (中文)**：
发生了什么变化

<!--更新
级别：必填
zh: 安全修复：防止安装程序权限问题和操纵文档/压缩文件导致内存/磁盘耗尽。
zh: 预设库：浏览并安装其他人共享的预设或分享您自己的预设（设置 → 预设）
ko：Windows ARM64（Snapdragon等）的安装文件和便携式ZIP单独发布。
zh: 新格式：VTF、Ge

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed

<!-- update
level: required
ko: 보안 수정: 설치 프로그램의 권한 문제, 조작된 문서·압축 파일로 메모리·디스크를 고갈시키는 문제를 막았어요
ko: 프리셋 갤러리: 다른 사람이 공유한 프리셋을 둘러보고 설치하거나 내 프리셋을 공유해요 (설정 → 프리셋)
ko: Windows ARM64(Snapdragon 등)용 설치 파일과 포터블 ZIP이 따로 나와요
ko: 새 형식: VTF, Gerber, JSON Canvas, G-code, Wisenet .nov, KuGou .krc, .nupkg·.apks·.aab, GIMP .xcf, Paint.NET .pdn, .ani, .xm, .osm, .ino·.pde 등
ko: 새 언어: 몽골어
ko: 변환한 뒤 원본을 휴지통으로 옮기는 옵션, 압축 정도를 매번 고르기, PDF/A 프리셋, PDF·동영상을 여러 개로 나누기
ko: 소리 파일 자르기와 아이폰 벨소리(M4R), 동영상 합치기에 음악 넣기, 이미지 도넛에 PDF 합치기
ko: 폴더를 다시 ZIP으로 묶고, 포터블 모드, 다운로드 프록시, Filee Connect(휴대폰과 주고받기)가 생겼어요
ko: HWPX 줄바꿈, PPTX 제목 위치, Word 표 스타일, PDF/A 링크 등 여러 문제를 고쳤어요
en: Security fixes: the installer no longer lets other programs abuse its admin rights, and crafted documents and archives can no longer exhaust memory or disk
en: Preset gallery: browse and install presets other people shared, or share your own (Settings → Presets)
en: Native Windows on ARM64 Setup and Portable ZIP
en: New formats: VTF, Gerber, JSON Canvas, G-code, Wisenet .nov, KuGou .krc, .nupkg/.apks/.aab, GIMP .xcf, Paint.NET .pdn, .ani, .xm, .osm, .ino/.pde and more
en: New language: Mongolian
en: Move the original to the Trash after converting, choose the compression each time, a PDF/A preset, and splitting PDFs and videos into parts
en: Cut sounds and make iPhone ringtones (M4R), music under Merge videos, and Merge PDF on the images donut
en: Folders zip again, plus portable mode, a proxy for Filee's downloa
```
</details>

---
### 📦 [paulrosen/abcjs](https://github.com/paulrosen/abcjs)
`⭐ Stars: 2,381` &nbsp;|&nbsp; `💻 语言: HTML` &nbsp;|&nbsp; `🏷️ 最新版本: [v6.7.3](https://github.com/paulrosen/abcjs/releases/tag/v6.7.3) (2026-11-18)`

> **简介**：用于渲染 abc 乐谱的 javascript

**💡 核心亮点更新 (中文)**：
错误修复

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
bug fixes
```
</details>

---
### 📦 [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV)
`⭐ Stars: 26,287` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.24.0](https://github.com/LibreSpark/LibreTV/releases/tag/v2.24.0) (2026-11-18)`

> **简介**：一分钟搭建影视站，支持Docker等部署方式

**💡 核心亮点更新 (中文)**：
获取方式

Docker（多架构 linux/amd64 / linux/arm64）

```bash
docker pull docker.io/bestzwei/libretv:2.24.0
docker pull ghcr.io/librespark/libretv:2.24.0
```

两个 registry 的镜像内容一致（同一组 digest），`latest` 也指向本版本。

免 Docker（下方附件，Node 18+）

```bash
sha256sum -c SHA2

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 获取方式

### Docker（多架构 linux/amd64 / linux/arm64）

```bash
docker pull docker.io/bestzwei/libretv:2.24.0
docker pull ghcr.io/librespark/libretv:2.24.0
```

两个 registry 的镜像内容一致（同一组 digest），`latest` 也指向本版本。

### 免 Docker（下方附件，Node 18+）

```bash
sha256sum -c SHA256SUMS
tar -xzf libretv-2.24.0-standalone.tar.gz -C libretv
cd libretv && PASSWORD=your-password PORT=8080 node server.js
```

预构建包与 CPU 架构无关（x86_64 / arm64 / armv7），环境变量与 Docker 部署一致。

> 镜像由 docker-publish 工作流在同一 tag 上构建，刚发布时可能还要 5–10 分钟才可拉取。

## 变更

完整对比：https://github.com/LibreSpark/LibreTV/compare/v2.23.2...v2.24.0
```
</details>

---
### 📦 [dyang886/Game-Cheats-Manager](https://github.com/dyang886/Game-Cheats-Manager)
`⭐ Stars: 17,140` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.5](https://github.com/dyang886/Game-Cheats-Manager/releases/tag/v2.5.5) (2026-11-14)`

> **简介**：轻松下载和管理单人游戏秘籍，方便您

**💡 核心亮点更新 (中文)**：
- 在“设置”中添加了“优化下载路由”选项，默认情况下处于启用状态，可通过 Cloudflare IP 选择优化中国的下载速度
- 优化并行下载逻辑
- 删除了“仅使用 IPv4 进行网络连接”选项

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Patch Update

### English
- Added an `Optimize download routes` option in Settings, on by default, to optimize download speed in China with Cloudflare ip selection
- Optimized parallel download logic
- Removed `Use IPv4 only for network connections` option
- The app is now signed with certificate

### 简体中文
- 设置中新增 `优化下载线路` 选项，默认开启，旨在提升国内下载速度，使用 Cloudflare ip 优选
- 移除了 `网络连接仅使用 IPv4` 选项
- 优化并行下载逻辑
- 软件现在添加了签名证书
```
</details>

---
### 📦 [DIYgod/RSSHub](https://github.com/DIYgod/RSSHub)
`⭐ Stars: 47,463` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2026.11.30-8798.ge5108a1](https://github.com/DIYgod/RSSHub/releases/tag/v2026.11.30-8798.ge5108a1) (2026-11-30)`

> **简介**：🧡 一切都是RSSible

**💡 核心亮点更新 (中文)**：
-ghcr.io/diygod/rsshub:e5108a139727a08ac8fdb45a349b824bbc104fa8
- ghcr.io/diygod/rsshub:chromium-bundled-e5108a139727a08ac8fdb45a349b824bbc104fa8
-diygod/rsshub:e5108a139727a08ac8fdb45a349b824bbc104fa8

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Source commit: e5108a139727a08ac8fdb45a349b824bbc104fa8

Published multi-platform images:
- ghcr.io/diygod/rsshub:e5108a139727a08ac8fdb45a349b824bbc104fa8
- ghcr.io/diygod/rsshub:chromium-bundled-e5108a139727a08ac8fdb45a349b824bbc104fa8
- diygod/rsshub:e5108a139727a08ac8fdb45a349b824bbc104fa8
- diygod/rsshub:chromium-bundled-e5108a139727a08ac8fdb45a349b824bbc104fa8

Use these commit-specific image tags to reproduce this release. Daily Docker tags may be updated by subsequent builds.
```
</details>

---
### 📦 [amir1376/ab-download-manager](https://github.com/amir1376/ab-download-manager)
`⭐ Stars: 19,631` &nbsp;|&nbsp; `💻 语言: Kotlin` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.11.4](https://github.com/amir1376/ab-download-manager/releases/tag/v1.11.4) (2026-11-03)`

> **简介**：下载管理器可加快您的下载速度

**💡 核心亮点更新 (中文)**：
- 修复了深色主题上的二维码渲染问题。
- 更新翻译
- 提高了读取多个二维码的速度。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 1.11.4

A hotfix for [v1.11.3](https://github.com/amir1376/ab-download-manager/releases/v1.11.3)

### Fixed

- Fixed QR code rendering on dark themes.

### Improved

- Updated translations
- Improved the speed of reading multiple QR codes.

## 1.11.3

### Added

- Added a Network section to the desktop settings page

### Fixed

- Fixed incorrect category icon names being saved to storage. If you notice any mismatched category icons, right-click
  the category and select **Reset to Defaults**

### Improved

- Updated translations
- Improved the QR Code scanner UI/UX on Android (#1516)
- Improved QR Code sharing, allowing users to share multiple download credentials across multiple QR Codes (#1520)
```
</details>

---
### 📦 [gyroflow/gyroflow](https://github.com/gyroflow/gyroflow)
`⭐ Stars: 9,789` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.7.1](https://github.com/gyroflow/gyroflow/releases/tag/v1.7.1) (2026-11-20)`

> **简介**：使用陀螺仪数据进行视频稳定

**💡 核心亮点更新 (中文)**：
- **Canon Cinema RAW Light (.crm) 播放** - CRM 剪辑现在可以直接在 Gyroflow 中打开和播放，不再需要可播放的副本。第一次打开（Win​​dows x64、macOS、Linux x64）时会下载 Canon RAW SDK。与 BRAW 一样，无法在应用程序中渲染它们：导出项目文件并使用视频编辑器插件之一
- 在“高级”中添加了“默认 CLI 行为”：Gyroflow 对其启动的文件执行的操作，例如从“打开方式”菜单或将它们拖放到其图标上时。它可以渲染它们（像以前一样），在应用程序中打开它们，或将它们添加到渲染队列中。带有任何选项（例如“-f”）的命令行不受影响
- GoPro HERO4 Black/Silver：现在会从剪辑的视野（宽或中）中自动选择镜头配置文件，以与外部运动数据一起使用。 HERO3 文件现在被识别为 GoPro（通过

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### ✨ Improvements
- **Canon Cinema RAW Light (.crm) playback** - CRM clips now open and play directly in Gyroflow, a playable copy is no longer needed. The Canon RAW SDK is downloaded the first time you open one (Windows x64, macOS, Linux x64). As with BRAW, rendering them in the app isn't available: export a project file and use one of the video editor plugins
- Added "Default CLI behavior" in `Advanced`: what Gyroflow does with the files it's started with, e.g. from the "Open with" menu or when they're dropped on its icon. It can render them (as before), open them in the app, or add them to the render queue. A command line with any option (e.g. `-f`) isn't affected
- GoPro HERO4 Black/Silver: the lens profile is now selected automatically from the clip's field of view (Wide or Medium), for use with external motion data. HERO3 files are now recognized as GoPro (by @anton-belkin)
- GMFlow (AI): stability fixes on some GPUs, and less time spent tuning for the GPU

### 🐛 Bug fixes
- Fixed the horizon drifting with horizon lock in clips with a lot of motion, e.g. aerobatic flights, FPV and skiing (regression in 1.7.0) (#1287)
- Fixed a tilted horizon with horizon lock on cameras with a large gyro bias, e.g. some Sony a7 IV (#1298)
- Fixed the picture jumping a few frames before the end of a trim range (or after its start), also in the rendered video
- Fixed rendering to a network drive (SMB) on macOS (#1291)
- Fixed the preview being very pixelated (stuck at 32x32 px
```
</details>

---
### 📦 [lyswhut/lx-music-desktop](https://github.com/lyswhut/lx-music-desktop)
`⭐ Stars: 55,829` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.12.7](https://github.com/lyswhut/lx-music-desktop/releases/tag/v2.12.7) (2026-11-28)`

> **简介**：一个基于 Electron 的音乐软件

**💡 核心亮点更新 (中文)**：
- 修复无法打开 kg 歌单的问题
- 修复打开某些 kg 歌单时歌曲丢失的问题
- 修复某些歌词时间标签解析错误的问题 (#2855,

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
目前新项目 Any Listen 的桌面版、Web 版已实现 LX Music 的大部分功能，并额外支持 WebDAV 歌曲播放、WebDAV 数据同步、独立播放列表等功能。
以后的开发精力将主要集中在新项目上，之前大家在 LX Music 提的功能我们也会考虑在新项目中添加。
对于日常使用 LX Music 的人可以试试迁移到 Any Listen，若遇到任何问题可以发 issue 反馈。
Any Listen 的项目地址为 https://github.com/any-listen/any-listen

### 修复

- 修复无法打开 kg 歌单的问题
- 修复打开某些 kg 歌单时歌曲丢失的问题
- 修复某些歌词时间标签解析错误的问题 (#2855, @qjwh)
- 修复 wy 歌单无法加载的问题


### 安装包快捷链接

- Windows x64: [lx-music-desktop-v2.12.7-x64-Setup.exe](https://github.com/lyswhut/lx-music-desktop/releases/download/v2.12.7/lx-music-desktop-v2.12.7-x64-Setup.exe)
- MacOS arm64: [lx-music-desktop-2.12.7-arm64.dmg](https://github.com/lyswhut/lx-music-desktop/releases/download/v2.12.7/lx-music-desktop-2.12.7-arm64.dmg)
- Linux amd64 deb: [lx-music-desktop_2.12.7_amd64.deb](https://github.com/lyswhut/lx-music-desktop/releases/download/v2.12.7/lx-music-desktop_2.12.7_amd64.deb)

### File MD5

```
FAFCEABB5633A109C536A5684A9272D5  lx-music-desktop-v2.12.7-arm64-Setup.exe
836E70902C54217C95F6DC4479E4F436  lx-music-desktop-v2.12.7-x64-Setup.exe
1C4D1BE19C61BA149507C5413AF88018  lx-music-desktop-v2.12.7-win_arm64-green.7z
8018636C250D8345413DC5125849530A  lx-music-desktop-v2.12.7-win_x64-green.7z
7BCB462955B0F2EAFACC81E63F51E607  lx-music-desktop-v2.12.7-win7_x64-Setup.exe
591286C798861BAD54B65717DE7BDFE6  lx-music-desktop-v2.12.7-win7_x64-green.7z
1DD98EE4345CFEE673CF65D3D5319A91  lx-music-desktop-v2.12.7-win7_x86-green.7z

MD5 (lx-music-desktop-2.12.7-arm64.dmg) = 3fe7e8a6754c08cf2
```
</details>

---
### 📦 [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)
`⭐ Stars: 211,752` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [2026.11.23](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.11.23) (2026-11-23)`

> **简介**：功能丰富的命令行音频/视频下载器

**💡 核心亮点更新 (中文)**：
- **实用程序**
- `find_xpath_attr`：[支持属性值中的引号](https://github.com/yt-dlp/yt-dlp/commit/1507b26936b46d8613b3df197184a1fa1530afac) ([#17857](https://github.com/yt-dlp/yt-dlp/issues/17857)) 作者：[doe1080](https://github.com/doe1080)
- **arte**：[修复字幕提取](https://github.com/yt-dlp/yt-dlp/commit/49b0a3fc79cc2a430abc7880855906346484685d) ([#17675](https://github.com/yt-dlp/yt-dlp/issues/17675)) [BlackBadPinguin](https://github.com/BlackBadPinguin)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
[![Installation](https://img.shields.io/badge/-Which%20file%20to%20download%3F-white.svg?style=for-the-badge)](https://github.com/yt-dlp/yt-dlp#installation "Installation instructions") [![Discord](https://img.shields.io/discord/807245652072857610?color=blue&labelColor=555555&label=&logo=discord&style=for-the-badge)](https://discord.gg/H5MNcFW63r "Discord") [![Donate](https://img.shields.io/badge/_-Donate-red.svg?logo=githubsponsors&labelColor=555555&style=for-the-badge)](https://github.com/yt-dlp/yt-dlp/blob/master/Maintainers.md#maintainers "Donate") [![Documentation](https://img.shields.io/badge/-Docs-brightgreen.svg?style=for-the-badge&logo=GitBook&labelColor=555555)](https://github.com/yt-dlp/yt-dlp/tree/2026.11.23#readme "Documentation") [![Nightly](https://img.shields.io/badge/Nightly%20builds-purple.svg?style=for-the-badge)](https://github.com/yt-dlp/yt-dlp-nightly-builds/releases/latest "Nightly builds") [![Master](https://img.shields.io/badge/Master%20builds-lightblue.svg?style=for-the-badge)](https://github.com/yt-dlp/yt-dlp-master-builds/releases/latest "Master builds")

#### A description of the various files is in the [README](https://github.com/yt-dlp/yt-dlp#release-files)

The zipimport Unix executable and release tarball contain code licensed under ISC and MIT. The PyInstaller-bundled executables are subject to these and other licenses, all of which are compiled in [THIRD_PARTY_LICENSES.txt](https://github.com/yt-dlp/yt-dlp/blob/6f73a8d1664a58cdef8c25f01ffb5a
```
</details>

---
### 📦 [obsproject/obs-studio](https://github.com/obsproject/obs-studio)
`⭐ Stars: 80,273` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [33.0.3](https://github.com/obsproject/obs-studio/releases/tag/33.0.3) (2026-11-22)`

> **简介**：OBS Studio - 用于直播和屏幕录制的免费开源软件

**💡 核心亮点更新 (中文)**：
- 修复了 Windows 33.0.2 中某些较旧 CPU 的崩溃问题 [R1CH/Warchamp7]
* 修复了 macOS 屏幕捕获在基于 Intel 的系统上不工作的问题 [jcm93]
* 修复了混合 MP4 不按时间分割的问题 [Johnsoac671]

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
33.0.3 Hotfix Changes
---------------------

- Fixed a crash on Windows in 33.0.2 with certain older CPUs [R1CH/Warchamp7]


33.0.2 Hotfix Changes
---------------------

* Fixed macOS Screen Capture not working on Intel-based systems [jcm93]
* Fixed Hybrid MP4 not splitting by time [Johnsoac671]
* Fixed frequent audio dropouts on Decklink output [CyBeRoni]
* Fixed a potential crash when right-clicking a spinbox in certain places [Warchamp7]
* Fixed a crash during shutdown when a native device dialog is still open [prgmitchell]
* Fixed YouTube AutoStop being mistakenly set to the AutoStart value [fcolona]
* Fixed a crash when source properties change while a subdialog such as Font selection is open [prgmitchell]
* Fixed a crash related to browser source memory allocation on Linux [tytan652/WizardCM]
* Fixed a bug where controller inputs in browser sources no longer worked when OBS lost focus on Windows & macOS [WizardCM]
* Fixed a crash on macOS when a browser source would request Bluetooth access [tytan652/WizardCM]
* Fixed a potential crash when a browser source would request a Passkey [tytan652/WizardCM]
* Enable WebGPU support on Windows for browser sources [WizardCM]
* Fixed a potential crash when initializing the virtual cam [notr1ch]
* Fixed a potential crash when unloading the virtual cam [notr1ch]
* Fixed a potential crash related to vertex buffers [notr1ch]
* Fixed repeated log entries sometimes not being truncated [exeldro]
* Fixed a browser
```
</details>

---
### 📦 [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)
`⭐ Stars: 5,663` &nbsp;|&nbsp; `💻 语言: CSS` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.2.0](https://github.com/jerrykuku/luci-theme-argon/releases/tag/v3.2.0) (2026-11-24)`

> **简介**：Argon 是一个干净整洁的 OpenWrt LuCI 主题，允许用户使用图像或视频自定义其登录界面。   它还支持明暗模式自动和手动切换。

**💡 核心亮点更新 (中文)**：
* feat(ui): 背景图片来自 https://github.com/jerrykuku/luci-theme-argon/pull/744

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 更新内容

- 后台页面可使用图片或视频壁纸，并可单独切换毛玻璃效果。默认保留原有后台外观。
- 登录页只加载所需样式，在线壁纸在后台刷新。图片源不可用时，自动回到上传的本地图片或视频。
- 改善小屏无线详情、侧栏键盘导航、强制颜色模式和自定义主题色的文字对比度。升级后浏览器会获取新版主题脚本和样式。
- Unsplash 与 Wallhaven 分别保存密钥。原先使用 Unsplash 的配置会自动迁移。归属不明的旧密钥保留在本地 `legacy_wallpaper_api_key`，Wallhaven 标签源使用 `wallhaven_api_key`。

## What changed

- Use image or video wallpapers on admin pages and toggle the glass effect independently. Existing admin layouts keep their default appearance.
- Load only the styles needed for sign-in and refresh online wallpapers in the background. Failed image requests fall back to an uploaded image or video.
- Improve narrow-screen wireless details, keyboard navigation, forced colors and text contrast with custom theme colors. Browsers refresh Argon scripts and styles after upgrades.
- Store Unsplash and Wallhaven keys separately. Existing Unsplash configurations migrate automatically. Unassigned keys stay local in `legacy_wallpaper_api_key`. Tagged Wallhaven sources use `wallhaven_api_key`.

从 v3.1.0 及以上版本，可在 **系统 → Argon 主题设置 → 主题更新** 中检查并安装本版。

From v3.1.0 or later, open **System → Argon Config → Theme updates** to check for and install this release.

[中文安装说明](https://github.com/jerrykuku/luci-theme-argon/blob/v3.2.0/README_ZH.md#安装) · [English installation guide](https://github.com/jerrykuku/luci-theme-argon/blob/v3.2.0/README.md#install)


## What's Changed
* feat(ui): background image by @Sn0wo2 in https://github.com/jerrykuku/luci-theme-argon/pull/744

## New Contributors
* @Sn0wo2
```
</details>

---
### 📦 [LibreELEC/LibreELEC.tv](https://github.com/LibreELEC/LibreELEC.tv)
`⭐ Stars: 2,879` &nbsp;|&nbsp; `💻 语言: Makefile` &nbsp;|&nbsp; `🏷️ 最新版本: [12.95.1](https://github.com/LibreELEC/LibreELEC.tv/releases/tag/12.95.1) (2026-11-14)`

> **简介**：刚好够 KODI 运行的操作系统

**💡 核心亮点更新 (中文)**：
该版本未提供详细更新说明。

---
### 📦 [agalwood/Motrix](https://github.com/agalwood/Motrix)
`⭐ Stars: 58,989` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.4.8](https://github.com/agalwood/Motrix/releases/tag/v2.4.8) (2026-11-27)`

> **简介**：功能齐全的下载管理器。

**💡 核心亮点更新 (中文)**：
* 修复（synology）：通过 https://github.com/agalwood/Motrix/pull/2568 避免 DSM 目录身份中的birthtimeNs ctime 回退
* 修复（最终确定）：在 https://github.com/agalwood/Motrix/pull/2570 中最终确定之前规范化符号链接的桌面 saveDir
* 修复（引擎）：在 https://github.com/agalwood/Motrix/pull/2572 中触发无法访问的路由错误的自动 DNS 回退

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Motrix 2.4.8

English | [简体中文](https://github.com/agalwood/Motrix/blob/main/docs/release-notes/2.4.8.zh-CN.md)

## Changes since 2.4.7

- **Bundled aria2 1.37.0-motrix.27 (#2421, #2575)**: Clear aria2's in-memory `DNSCache` immediately when `async-dns` changes via `aria2.changeGlobalOption`, and skip non-UP network interfaces (`IfOperStatusUp` / `IFF_UP`) as well as non-routable IPv6 addresses in `checkAddrconfig()` while preserving valid ULA and global unicast IPv6.
- **Auto DNS fallback on unreachable route errors (#2421, #2572)**: Trigger automatic system DNS fallback in `auto` mode when downloads hit unreachable route failures (Windows `WSAENETUNREACH` / `WSAEHOSTUNREACH` and POSIX `Network is unreachable` / `No route to host`) and surface them as `NetworkError`.
- **Direct magnet metadata rebind & finalization (#2569, #2571)**: Resolve real torrent names and output paths immediately after `followedBy` metadata transitions on direct magnet downloads, preventing tasks from staying stuck on their `infoHash` title or failing finalization.
- **Synology DSM 7 directory identity (#2557, #2568)**: Avoid falling back to `ctime` when `birthtimeNs` is unavailable on Synology DSM 7 filesystems, fixing spurious `Task download directory changed` errors during pause or removal.
- **Symlinked desktop save directories (#2562, #2570)**: Canonicalize symlinked desktop `saveDir` paths before finalization so tasks saving through symbolic links complete cleanly.
- **Failed media temp direct
```
</details>

---
### 📦 [subhra74/xdm](https://github.com/subhra74/xdm)
`⭐ Stars: 8,903` &nbsp;|&nbsp; `💻 语言: Kotlin` &nbsp;|&nbsp; `🏷️ 最新版本: [9.0.12](https://github.com/subhra74/xdm/releases/tag/9.0.12) (2026-11-22)`

> **简介**：自 2013 年以来，快速、可靠的下载加速器和视频下载器

**💡 核心亮点更新 (中文)**：
下载

|安装人员 |笔记|
|---|---|
| [xdm-9.0.12-x64.msi](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-9.0.12-x64.msi) |对于 Windows x64 (Windows 10/11) |
| [xdm-9.0.12-arm64.msi](https://github.com/subhra74/xdm/releases/downl

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Downloads

| Installer | Notes |
|---|---|
| [xdm-9.0.12-x64.msi](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-9.0.12-x64.msi) | For Windows x64 (Windows 10/11) |
| [xdm-9.0.12-arm64.msi](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-9.0.12-arm64.msi) | For Windows ARM (Windows 10/11) |
| [xdmsetup-9.0.12.msi](https://github.com/subhra74/xdm/releases/download/9.0.12/xdmsetup-9.0.12.msi) | Same as the x64 MSI; for XDM 8 (Microsoft Store) update notices |
| [xdm-app-9.0.12-linux-x64.flatpak](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-app-9.0.12-linux-x64.flatpak) | For any Linux x64 (Flatpak bundle; runtime installs from Flathub) |
| [xdm-app-9.0.12-linux-arm64.flatpak](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-app-9.0.12-linux-arm64.flatpak) | For any Linux ARM (Flatpak bundle; runtime installs from Flathub) |
| [xdm-app_9.0.12_amd64.deb](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-app_9.0.12_amd64.deb) | For Debian / Ubuntu / Linux Mint x64 |
| [xdm-app_9.0.12_arm64.deb](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-app_9.0.12_arm64.deb) | For Debian / Ubuntu / Linux Mint ARM |
| [xdm-app-9.0.12-1.x86_64.rpm](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-app-9.0.12-1.x86_64.rpm) | For Fedora / RHEL / openSUSE x64 |
| [xdm-app-9.0.12-1.aarch64.rpm](https://github.com/subhra74/xdm/releases/download/9.0.12/xdm-app-9.0.12-1.aarch64.rpm) | For Fedora / RHEL / openS
```
</details>

---

## <span id="-效率办公与创作">📝 效率办公与创作</span>

### 📦 [s1dashu/quiet-md](https://github.com/s1dashu/quiet-md)
`⭐ Stars: 3,219` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.0](https://github.com/s1dashu/quiet-md/releases/tag/v0.2.0) (2026-11-27)`

> **简介**：适用于 macOS、Windows 和 Linux 的超快本机笔记应用程序和富文本编辑器。使用 Rust + GPUI 构建。本地优先且设计精美。

**💡 核心亮点更新 (中文)**：
- **文件夹就是最上层**：不再有单独的主页，侧栏按顶层文件夹分组，每组的标题可以折叠，标题的「…」里有批量管理、在访达中显示和从侧栏移除。用「添加文件夹」加入的文件夹就地使用，和默认文件夹并列。「我的文档」和「本机文件」不再单独列出：单独打开的 Markdown 文件在自己的窗口里编辑，以前列在「本机文件」里的文件留在原处不动，以前打开过的「本机文件夹」升级后自动成为顶层文件夹。页面和文件夹可以拖到、或用「移动到」移到另一个顶层文件夹，图片、链接和版本历史一起带过去，可以撤销。
- **收藏并入置顶**：已收藏的文档升级后变成置顶，菜单里只留「置顶」（字体列表的收藏不变）。
- **标题栏**：文档页右上角是 + · 搜索 · …，文件夹页是 + · 显示 · 搜索 · …，「+」、「搜索」和「…」在每一页的位置都一样。设置和回收站的侧栏顶部有「返回」。文件夹页的列表可以点表头按任意一列排序、再点切换升降序，侧栏跟着同样的排序。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Quiet.md 0.2.0

## 中文

这次更新去掉了单独的主页，侧栏按顶层文件夹分组；数据库正式开放；新增专注、打字机和段落聚焦三种写作模式、只缩放正文的放大缩小，以及命令行工具 `quiet` 和「连接 Agent」。整个界面换成了统一的一套组件，深色模式也更清晰。

- **文件夹就是最上层**：不再有单独的主页，侧栏按顶层文件夹分组，每组的标题可以折叠，标题的「…」里有批量管理、在访达中显示和从侧栏移除。用「添加文件夹」加入的文件夹就地使用，和默认文件夹并列。「我的文档」和「本机文件」不再单独列出：单独打开的 Markdown 文件在自己的窗口里编辑，以前列在「本机文件」里的文件留在原处不动，以前打开过的「本机文件夹」升级后自动成为顶层文件夹。页面和文件夹可以拖到、或用「移动到」移到另一个顶层文件夹，图片、链接和版本历史一起带过去，可以撤销。
- **收藏并入置顶**：已收藏的文档升级后变成置顶，菜单里只留「置顶」（字体列表的收藏不变）。
- **标题栏**：文档页右上角是 + · 搜索 · …，文件夹页是 + · 显示 · 搜索 · …，「+」、「搜索」和「…」在每一页的位置都一样。设置和回收站的侧栏顶部有「返回」。文件夹页的列表可以点表头按任意一列排序、再点切换升降序，侧栏跟着同样的排序。
- **数据库**：这个版本正式开放。可以从新建菜单、`/` 菜单新建，或从 CSV 新建；有文本、单选、多选、日期、数字、公式、查找引用、关联等字段，可以筛选、排序、分组、按条件填色，行高可选「适应内容」。「笔记」列的每个单元格是文档库里的一篇真实笔记，放在表格旁边的「<表名> · 笔记」文件夹里。
- **写作模式**：都在文档的「…」菜单里。「专注模式」（⌘.，Windows 和 Linux 上是 Ctrl+Shift+Enter，Esc 退出）让窗口里只留下文档；「打字机模式」（⌘⇧T）让正在写的一行停在窗口中间，查找跳转和调整窗口大小时也保持居中；「段落聚焦」（⌘⇧F）让正在写的段落保持清晰，其余变淡。
- **正文缩放**：「显示」菜单里的放大 / 缩小 / 实际大小（⌘+ / ⌘− / ⌘0，Windows 和 Linux 上用 Ctrl）只缩放笔记正文，侧栏和标题栏不变，标题、表格、代码和公式一起缩放。设置 › 外观 › 正文字号除了预设也可以自定义字号；「文档大纲」开关可以隐藏正文旁的标题目录。
- **命令行和 Agent**：新增命令行工具 `quiet`，可以在终端里列出、搜索、阅读和编辑文档，也能查询和修改数据库，随应用一起安装。`quiet folders add|remove` 增删侧栏里的文件夹（应用开着时几秒内跟着变），`quiet open 文档#块` 在应用里打开文档并定位到那个块（`quietmd://` 链接，只用来打开），还能置顶、创建副本。设置 › 连接 Agent 给出安装 skill 的命令（`npx skills add s1dashu/quiet-md`）和一段提示词，让 Claude Code、Codex 等 Agent 自己配置好；macOS 上点「安装命令行工具」把 `quiet` 放进 `~/.local/bin`，Windows 安装程序默认把它加入 PATH。`quiet` 每天发送一次匿名使用计数（运行次数、失败次数和命令名，不含文档、标题或参数），见下面的「匿名使用统计」。
- **匿名使用统计**：应用和 `quiet` 每天各发送一次匿名计数（应用打开了几次、各命令
```
</details>

---
### 📦 [Trulsaa/obsidian-icloud-contacts](https://github.com/Trulsaa/obsidian-icloud-contacts)
`⭐ Stars: 35` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [0.4.22](https://github.com/Trulsaa/obsidian-icloud-contacts/releases/tag/0.4.22) (2026-11-01)`

> **简介**：Obsidian 插件，可从 iCloud 导入联系人并管理每个联系人的注释。

**💡 核心亮点更新 (中文)**：
该版本未提供详细更新说明。

---
### 📦 [ufebri/ray-vault-sync](https://github.com/ufebri/ray-vault-sync)
`⭐ Stars: 4` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [1.4.0](https://github.com/ufebri/ray-vault-sync/releases/tag/1.4.0) (2026-11-08)`

> **简介**：为您的 Obsidian 保管库轻松、免费、跨设备 GitHub 同步。

**💡 核心亮点更新 (中文)**：
* 壮举：通过 https://github.com/ufebri/ray-vault-sync/pull/12 强化同步并添加新鲜度状态

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* feat: harden sync and add freshness status by @ufebri in https://github.com/ufebri/ray-vault-sync/pull/12


**Full Changelog**: https://github.com/ufebri/ray-vault-sync/compare/1.3.0...1.4.0
```
</details>

---
### 📦 [huami1314/GestaltX](https://github.com/huami1314/GestaltX)
`⭐ Stars: 9,157` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.1.1](https://github.com/huami1314/GestaltX/releases/tag/v1.1.1) (2026-11-13)`

> **简介**：适用于 iOS 27.x 的 MobileGestalt 编辑器，具有区域代码调整、设备预设、备份功能。

**💡 核心亮点更新 (中文)**：
- 应用程序音频库：用自定义音频替换通知声音。列表中未显示的应用程序可以使用捕获指南来获取其通知声音路径。
- 配对和设备连接：用于获取所需路径。
- 不区分大小写的缓存 UUID 比较 (#131)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
English | [简体中文](https://github.com/huamidev/GestaltX/blob/main/CHANGELOG_ZH-CN.md)

Build `11140102`.

### Added

- App Audio Library: replace notification sounds with custom audio. Apps not shown in the list can use the capture guide to obtain their notification-sound paths.
- Pairing & Device Connection: used to obtain required paths.

### Changed

- Case-insensitive cache UUID comparison (#131)
- Reject trailing text in date fields (#132)
- Share-inbox fallback (#133)
- Validate backup metadata filenames (#134)
- Reduce cache descriptor string-scan allocations (#135)
- Reuse one preview snapshot for field search (#136)
- Preserve field edits over layout presets (#137)
- Preserve existing plist keys when editing fields (#138)
- Reduce allocations in exact plist comparisons (#139)
- Traverse document differences once (#140)
- Fix Face ID failing after enabling Apple Intelligence (#128)
- Add missing localization for #128 (#146)
- Pairing paths are migrated when a reinstall moves the app data container.

### Fixed

- Fix pairing failure in side-loaded release builds.
- Add the missing Face ID recovery localization strings.
- Fix audio file selection in side-loaded builds.
- Refresh captured sounds immediately and cache the app audio list.
- Show LocalDevVPN guidance and stop capture when the tunnel does not connect.
```
</details>

---
### 📦 [RongleCat/grok-bot-anywhere](https://github.com/RongleCat/grok-bot-anywhere)
`⭐ Stars: 84` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.5](https://github.com/RongleCat/grok-bot-anywhere/releases/tag/v0.1.5) (2026-11-13)`

> **简介**：Grok Bot Anywhere：带有 macOS 原生 Composer 和动态微信共享目的地的 Electron 桌面客户端

**💡 核心亮点更新 (中文)**：
- 设置 → 常规 支持添加多个 Grok Bot 账号，每个账号可勾选/取消勾选。
- 勾选账号的 Bot 会合并到主界面侧栏；多个勾选账号时先按账号分组，再在账号内应用原来的「分组模式」。
- 只有一个勾选账号时保持原来的单账号结构，不显示账号头。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Grok Bot Anywhere 0.1.5 更新说明

状态：Current。发布日期：2026-11-13。

0.1.5 是一次结构性更新：GBA 开始支持多个 Grok Bot 账号；微信分享菜单增加「保存到本地」；CLI 改为通过本机 API 复用 GBA 多账号，旧的静态凭据 CLI 已被替换。

## 下载

| 平台 | 文件 |
| --- | --- |
| macOS Apple Silicon（M1–M4） | `Grok Bot Anywhere-0.1.5-arm64.dmg` |
| macOS Intel | `Grok Bot Anywhere-0.1.5.dmg` |
| Windows 10/11 x64 | `Grok Bot Anywhere-0.1.5-win.zip` |

macOS 两个 DMG 由 CI 做 Developer ID 签名、公证和 stapler。Windows zip 仍未签名；SmartScreen/SAC 可能拦截，需要自行解除锁定或用你的证书签名。

## 多账号

- 设置 → 常规 支持添加多个 Grok Bot 账号，每个账号可勾选/取消勾选。
- 勾选账号的 Bot 会合并到主界面侧栏；多个勾选账号时先按账号分组，再在账号内应用原来的「分组模式」。
- 只有一个勾选账号时保持原来的单账号结构，不显示账号头。
- 每个账号的凭据单独加密保存在 `accounts/<id>.enc`；旧单账号 `account.enc` 会在首次成功连接后迁移。
- 分享菜单、收件箱、通知、Explorer 菜单、原生伴侣、深链和发送路由都带账号作用域；单个账号断开或移除不会影响其他账号。
- 同名 Bot/分组按账号隔离，不再跨账号互相隐藏。

## 微信「保存到本地」

- 设置 → 分享菜单新增「保存到本地」开关。
- 开启后微信分享菜单多一项「保存到本地」；支持默认位置或每次打开目录选择器，选择器默认从上次目录开始。
- 单文件直接保存，多文件放进时间戳子目录，纯文字存 `.txt`，同名文件自动加序号，不覆盖。
- 只对微信转发生效；不创建 receipt、不进入发送记录、不投递 Bot。
- 开启保存后 Bot 菜单槽上限为 11，保存项占第 12 行。
- 受 macOS 分享扩展限制，Finder 里也可能出现该入口；从 Finder 点击会被拒绝。该限制需要在后续版本用前台 App 动态启停进一步收紧。

## CLI 与本地 API

- 新增本地 API：主进程监听本机 socket，CLI 通过 `userData/local-api.token` 鉴权，不保存明文凭据。
- 新增 `gba` 命令行；`grok-bot` 现在是 `gba` 的别名，旧的 0.3.0 静态 CLI 与 `profiles/default.json` 已移除。
- 当前开放 38 个方法：账号、Bot、recipient、收件、发送/等待、runtime、分享菜单、设置等；详见 `docs/subsystems/local-api.md`。
- Skill 仅保留 gba 内容；Agent 调用时使用 `gba` 或 `grok-bot`，并始终加 `--json`。
- 交互式 zsh 里 `gba` 可能被 Git 别名 `git branch --all` 抢占；用 `grok-bot`
```
</details>

---
### 📦 [JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab)
`⭐ Stars: 2,055` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [spektralab-v2.4.2](https://github.com/JamesQiu2005/SpektraLab/releases/tag/spektralab-v2.4.2) (2026-11-18)`

> **简介**：SpektraLab — macOS 电影和打印模拟器。 SwiftUI 应用程序 + Metal/C++ 渲染引擎，链接进来，运行时没有 Python。 andreavolpato/spektrafilm 的一个分支。

**💡 核心亮点更新 (中文)**：
- **macOS 14 Sonoma 或更高版本**：SpektraLab 现在可以在 macOS 14 以及 15 及更高版本上运行。在 macOS 14 上，有一些小问题不存在：库存条不会将选定的胶片或纸张滚动到视图中，并且单击文本字段不会结束其编辑（Return、Esc 或 Tab 会结束）。
- **LibRaw 作为可选的 RAW 解码器**：**设置 › 开发 › RAW 解码器** 提供 **Apple (macOS)**（默认值和每个早期版本所使用的），或 **LibRaw**（开源解码器）。 LibRaw 可以读取 macOS 无法读取的某些相机，并且它的颜色和高光与 Apple 的不同，因此同一张照片在大约相同的曝光度下会产生不同的效果。它在自己的进程中运行，因此触发它的文件无法使应用程序崩溃；它无法读取的文件由 Apple 解码。使用 LibRaw，macOS 自己的镜头校正不可用（镜头数据库和文件自己的配置文件仍然可用）。切换对打开的画面重新进行冲洗；使用 Apple 解码器开发的内容会被保留，并在您切换回来时恢复。
- **许可证**：LibRaw 在 LGPL-2.1 下未经修改地在应用程序内的单独帮助程序中使用。它的通知位于磁盘映像的 **Licenses** 文件夹中，自述文件说明了如何从源代码重建帮助程序。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
SpektraLab 2.4.2 for the Mac: compatibility and stability.

- **macOS 14 Sonoma or later**: SpektraLab now runs on macOS 14 as well as 15 and later. On macOS 14 a few small things are not there: the stock strip does not scroll a chosen film or paper into view, and a click away from a text field does not end its editing (Return, Esc or Tab does).
- **LibRaw as an optional RAW decoder**: **Settings › Develop › RAW decoder** offers **Apple (macOS)**, the default and what every earlier version used, or **LibRaw**, an open-source decoder. LibRaw reads some cameras macOS does not, and its colour and highlights differ from Apple's, so the same photograph develops differently, at about the same exposure. It runs in a process of its own, so a file that trips it cannot take the app down; a file it cannot read is decoded by Apple's. With LibRaw, macOS's own lens correction is not available (the lens database's and a file's own profiles still are). Switching develops the open pictures again; what was developed with Apple's decoder is kept and comes back when you switch back.
- **Licences**: LibRaw is used, unmodified, under the LGPL-2.1, in a separate helper inside the app. Its notices are in the disk image's **Licenses** folder, and the README says how to rebuild the helper from source.

**Download:** `SpektraLab-2.4.2-universal.dmg`, one download for Apple silicon and Intel Macs (macOS 14 or later). Signed with Developer ID and notarised by Apple.
SHA-256 `02f0e258177ae43c158d93b82a2ba
```
</details>

---
### 📦 [xiaoyang111222/cn-math-taxonomy](https://github.com/xiaoyang111222/cn-math-taxonomy)
`⭐ Stars: 9,636` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v2026.11.27](https://github.com/xiaoyang111222/cn-math-taxonomy/releases/tag/v2026.11.27) (2026-11-28)`

> **简介**：中小学 11 学科知识图谱数据集（JSON）：4,234 知识点、6,671 条先修关系、17,104 道题；对齐国家课程标准与人教版/统编版教材，含沪教版等版本映射。CC BY-NC 4.0。

**💡 核心亮点更新 (中文)**：
- 小学数学新增 10 个知识点（cnm_p286–cnm_p295：整时半时、读钟面、数墙、组算式、20 以内加减法表的整理、长短高矮的比较、20 以内数的顺序、幻方、树状算图与正推逆推、自然数），每个点配 4 道题
- 沪教版小学数学落点 185 → 195，新增 10 点全部落点
- 先修边 6,681 → 6,700

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
本版数据规模：11 个学科 · 4,231 个知识点 · 17,071 道题 · 6,700 条先修关系 · 沪教版映射落点 195 个

本版变化（相对 v2026.11.26）

- 小学数学新增 10 个知识点（cnm_p286–cnm_p295：整时半时、读钟面、数墙、组算式、20 以内加减法表的整理、长短高矮的比较、20 以内数的顺序、幻方、树状算图与正推逆推、自然数），每个点配 4 道题
- 沪教版小学数学落点 185 → 195，新增 10 点全部落点
- 先修边 6,681 → 6,700

使用说明

- 下载下方数据包即为 data/ 全量：知识点、题库（按学科）、先修关系、课程标准、版本映射；包内附《数据说明.md》（版本、文件清单、字段文档指路）
- 注意：mappings/ 里 hujiao-math.json 是现行沪教映射，hujiao_math.json 是早期草稿，勿用错；_second_pass/、_qbatches/ 是核验留档，可忽略
- 许可：CC BY-NC 4.0（非商业免费，商业使用需授权）
- 数据包 sha256：4f2db5a4aac219ce32adc970e8882d0233f9afd89b6f8fff948bd29b1864e048
```
</details>

---
### 📦 [robbietilton/Compositor](https://github.com/robbietilton/Compositor)
`⭐ Stars: 18,945` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.8.1](https://github.com/robbietilton/Compositor/releases/tag/v1.8.1) (2026-11-28)`

> **简介**：适用于 Mac 的 Photoshop 替代品

**💡 核心亮点更新 (中文)**：
- 灯光模式优化：色阶、曲线和 Camera Raw 中的图形更亮，滑块末端更清晰，以及您可以看到的面板标题
- 更清晰的 MCP 设置，文本大小一致
- 当合成器移动或更新时，克劳德连接更可靠

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- Light mode polish: lighter graphs in Levels, Curves and Camera Raw, clearer slider ends, and panel headers you can see
- Cleaner MCP settings with consistent text sizes
- More reliable Claude connection when Compositor has moved or been updated
```
</details>

---
### 📦 [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop)
`⭐ Stars: 64,218` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v32.7.4](https://github.com/jgraph/drawio-desktop/releases/tag/v32.7.4) (2026-11-17)`

> **简介**：Draw.io 的官方电子版本

**💡 核心亮点更新 (中文)**：
- 使用电子44.11.3
- 修复了从命令行导出 HTML 失败或挂在非常大的图表上的问题
- 一旦 PNG 或 PDF 文件中嵌入的图表长于应用程序可以容纳的最长文本，就停止读取该图表，而不是先解压缩所有内容

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Release Notes for 32.7.4

[Windows Installer](https://github.com/jgraph/drawio-desktop/releases/download/v32.7.4/draw.io-32.7.4-windows-installer.exe)
[Windows No Installer (zip)](https://github.com/jgraph/drawio-desktop/releases/download/v32.7.4/draw.io-32.7.4-windows.zip)
[macOS - Universal](https://github.com/jgraph/drawio-desktop/releases/download/v32.7.4/draw.io-universal-32.7.4.dmg)
Linux - [deb](https://github.com/jgraph/drawio-desktop/releases/download/v32.7.4/drawio-amd64-32.7.4.deb), [AppImage](https://github.com/jgraph/drawio-desktop/releases/download/v32.7.4/drawio-x86_64-32.7.4.AppImage) or [rpm](https://github.com/jgraph/drawio-desktop/releases/download/v32.7.4/drawio-x86_64-32.7.4.rpm)

**ChangeLog:**

- Uses electron 44.11.3
- Fixes HTML export from the command line failing or hanging on very large diagrams
- Stops reading a diagram embedded in a PNG or PDF file once it is longer than the longest text the app can hold, instead of decompressing all of it first
- Command line PDF exports with --width or --height now contain the diagram, fitted to that size, instead of an empty page [jgraph/drawio-desktop#2162]
- Command line PDF and SVG exports fill in %pagecount% [jgraph/drawio-desktop#2601]
- Command line exports no longer wait forever for an image whose server never answers: an image that makes no progress for 15 seconds is left out and the export completes
- Links in exported SVG and PDF files keep only safe link types, and PDF exports no l
```
</details>

---
### 📦 [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)
`⭐ Stars: 97,746` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.5.0](https://github.com/Stirling-Tools/Stirling-PDF/releases/tag/v3.5.0) (2026-11-22)`

> **简介**：GitHub 上排名第一的 PDF 应用程序，可让您在任何地方的任何设备上编辑 PDF

**💡 核心亮点更新 (中文)**：
Stirling Office Convert 现已取代我们 docker 容器中的 Libreoffice！ 
随着速度的提高和更好的质量转换，这也意味着我们的码头工人的尺寸将减半！  感谢所有向我们发送示例文件的人，请k

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Stirling Office Convert has now replaced Libreoffice in our docker containers! 
Along with speed increases and better quality conversions it also means our docker going forward in 3.5.1 will be half the size!  Thank you to everyone who sent us example files, and please keep reporting any conversions that don't look right! We are hoping to get this perfect!

We have also made a big fix for desktop users whose documents were reloading a few seconds after upload, Thank you to everyone who reported this and great to see people using the new feedback button! (In bottom right) 

With the Office Convert change (outside of the tools getting the toggle removed)
- Compress now uses Office Convert
- HTML to PDF supports zoom again
- New admin setting to cap how many Office conversions run at once and queue
- Damaged Office, ebook and HTML files now give a clear "could not be read" message instead of an error

Other changes are:
- Faster desktop PDF operations, with the PDF engine now pre-installed in the app
- Performance improvements across the viewer, file list etc
- JPDFium and other dependency updates causing various bug fixes and improvements 

We also fixed some bugs including:
- Desktop documents reloading themselves and losing progress shortly after being opened
- Filled form fields showing their value twice in the viewer
- Form values being invisible in dark mode
- Thumbnail sidebar getting stuck on "Loading..." after applying changes

Note (breaking chang
```
</details>

---
### 📦 [halo-dev/halo](https://github.com/halo-dev/halo)
`⭐ Stars: 40,443` &nbsp;|&nbsp; `💻 语言: Java` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.27.3](https://github.com/halo-dev/halo/releases/tag/v2.27.3) (2026-11-13)`

> **简介**：Halo 是一款强大易用的开源建站工具，从个人博客、知识库，到企业官网、在线商城，Halo 都能助您轻松实现，一站式满足您的多样化建站需求。

**💡 核心亮点更新 (中文)**：
- 自动清理不再使用的邮箱验证、邮箱登录、安全确认及密码重置通知订阅，避免历史记录长期累积 by  in #10490
- 修复了已知安全问题
- 修复导入或创建文章时作者为空可能导致发布超时的问题 by  in #10457

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**此版本包含安全更新，建议所有用户尽快升级。**

## 功能优化

- 自动清理不再使用的邮箱验证、邮箱登录、安全确认及密码重置通知订阅，避免历史记录长期累积 by @ruibaby in #10490

## 问题修复

- 修复了已知安全问题
- 修复导入或创建文章时作者为空可能导致发布超时的问题 by @ruibaby in #10457
- 修复控制台和用户中心中复选框选中后仍显示灰色边框的问题 by @ruibaby in #10475
- 修复主题端评论列表按创建时间排序时请求失败的问题 by @ruibaby in #10476
- 修复系统初始化中断后无法继续完成的问题，支持重新进入初始化页面继续执行 by @ruibaby in #10488

## 依赖更新

- 升级 Thymeleaf 至 3.1.6.RELEASE by @ruibaby in #10462
- 更新部分前端依赖 by @ruibaby in #10450

**Full Changelog**: https://github.com/halo-dev/halo/compare/v2.27.2...v2.27.3
```
</details>

---
### 📦 [emoacht/Monitorian](https://github.com/emoacht/Monitorian)
`⭐ Stars: 4,838` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [4.16.15-Installer](https://github.com/emoacht/Monitorian/releases/tag/4.16.15-Installer) (2026-11-29)`

> **简介**：轻松调节多台显示器亮度的 Windows 桌面工具

**💡 核心亮点更新 (中文)**：
- 探头暴露输出技术

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- Expose output technology for probe
```
</details>

---
### 📦 [YerongAI/Office-Tool](https://github.com/YerongAI/Office-Tool)
`⭐ Stars: 14,841` &nbsp;|&nbsp; `💻 语言: PowerShell` &nbsp;|&nbsp; `🏷️ 最新版本: [v11.9.15.0](https://github.com/YerongAI/Office-Tool/releases/tag/v11.9.15.0) (2026-11-11)`

> **简介**：Office Tool Plus 本地化项目。

**💡 核心亮点更新 (中文)**：
- 修复了在 Windows 10 中最大化或恢复时应用程序窗口闪烁的问题。
- 修复了应用程序无法在 Windows 11 21H2 上启动的问题。第1144章
- 修复了帮助文档的错误链接。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Change log

- Fixed an issue where application window would flicker when being maximized or restored in Windows 10.
- Fixed an issue where application cannot launch on Windows 11 21H2. #1144
- Fixed an incorrect link to the help documentation.

### Deploy

- Supports detecting the Windows editions, which serves as a basis for checking the Office version number.
- Fixed an issue where the Office data failed to load when the application data is null.

### Toolbox

- Optimized the log output when removing Office.

## Translation

it-it: @bovirus
ru-ru: @iDolmatov 
ko-kr: @VenusGirl
```
</details>

---
### 📦 [TDesktop-x64/tdesktop](https://github.com/TDesktop-x64/tdesktop)
`⭐ Stars: 3,038` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.2.13](https://github.com/TDesktop-x64/tdesktop/releases/tag/v1.2.13) (2026-11-14)`

> **简介**：64Gram（非官方 Telegram 桌面）

**💡 核心亮点更新 (中文)**：
* **Windows:** 将 `%APPDATA%\Telegram Desktop` 重命名为 `%APPDATA%\64Gram`
* **macOS:** 将 `~/Library/Application Support/Telegram Desktop` 重命名为 `~/Library/Application Support/64Gram`
* **Linux：** 无需执行任何操作（数据路径已于 2022 年迁移回）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
v1.2.13 (TDesktop v7.4.4)

1. [Fix] Built-in updater
2. [Change] Rename binary and application data path to 64Gram (FINALLY!)

**NOTE:**
Due to changes in the built-in updater, you **MUST** manually reinstall 64Gram this time to receive future auto-updates.

Additionally, the application data path has changed. 
To keep your login session and settings without logging in again, 
please **completely quit 64Gram first**, 
then rename the parent data folder before launching the new version:

* **Windows:** Rename `%APPDATA%\Telegram Desktop` to `%APPDATA%\64Gram`
* **macOS:** Rename `~/Library/Application Support/Telegram Desktop` to `~/Library/Application Support/64Gram`
* **Linux:** No action required (the data path was already migrated back in 2022).
```
</details>

---
### 📦 [microsoft/vscode](https://github.com/microsoft/vscode)
`⭐ Stars: 195,870` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [1.148.0](https://github.com/microsoft/vscode/releases/tag/1.148.0) (2026-11-25)`

> **简介**：视觉工作室代码

**💡 核心亮点更新 (中文)**：
https://code.visualstudio.com/updates/v1_148

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
https://code.visualstudio.com/updates/v1_148
```
</details>

---

## <span id="-网络与代理技术">🌐 网络与代理技术</span>

### 📦 [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)
`⭐ Stars: 38,961` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.0](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.0) (2026-11-19)`

> **简介**：网络范围内的广告和跟踪器阻止 DNS 服务器

**💡 核心亮点更新 (中文)**：
自9月下旬发布AdGuard Home v1.0测试版以来，我们收集了反馈并采取了相应行动。该产品在测试版本中在内部和外观方面都进行了重大修改。稳定版增加了鳍

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Since the beta of AdGuard Home v1.0 was released in late September, we collected feedback and acted accordingly. The product has gone through major overhaul both under the hood and appearance-wise in the beta versions. The stable release adds the fine-tuning that users asked for. Today, we are releasing AdGuard Home v1.0.

## A redesign you don’t have to relearn

The web interface for AdGuard Home has been completely updated to look cleaner, more modern, and fully aligned with the rest of the AdGuard ecosystem. Avoiding overall layout changes was intentional — we didn’t wish for you to stress out while relearning where every button is. We refreshed the visual style while preserving the familiar logic. We wrote extensively about it in our [article on the beta version](https://adguard-dns.io/en/blog/adguard-home-v1-0-beta.html), it is worth a look if you need more information. 

![New dashboard](https://cdn.adtidy.org/content/release_notes/dns/home-v1-0-beta/dashboard.png)

But this overhaul goes deeper than looks. The new frontend shares the backend’s strict optimization philosophy. Rebuilt with fine-grained reactivity, it is now significantly lighter and faster. This update also resolves memory consumption issues linked to the old interface, making AdGuard Home run smoothly on low-power devices, and introduces a fully responsive mobile UI.

![Before and after](https://cdn.adtidy.org/content/release_notes/dns/home-v1-0-beta/adguard_home_before_after.png)

## New re
```
</details>

---
### 📦 [SagerNet/sing-box](https://github.com/SagerNet/sing-box)
`⭐ Stars: 40,460` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.14.6](https://github.com/SagerNet/sing-box/releases/tag/v1.14.6) (2026-11-28)`

> **简介**：通用代理平台

**💡 核心亮点更新 (中文)**：
* 修复和改进

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## :memo: Release Notes

* Fixes and improvements
```
</details>

---
### 📦 [sub-store-org/Sub-Store](https://github.com/sub-store-org/Sub-Store)
`⭐ Stars: 11,016` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [2.44.35](https://github.com/sub-store-org/Sub-Store/releases/tag/2.44.35) (2026-11-29)`

> **简介**：QX、Loon、Surge、Stash、Egern 和 Shadowrocket 的高级订阅管理器！

**💡 核心亮点更新 (中文)**：
* feat: Loon VLESS、VMess 和 Trojan 新增 gRPC ([08b272c](https://github.com/sub-store-org/Sub-Store/commit/08b272c))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## <small>2.44.35 (2026-11-29)</small>

* feat: Loon VLESS、VMess 和 Trojan 新增 gRPC ([08b272c](https://github.com/sub-store-org/Sub-Store/commit/08b272c))
```
</details>

---
### 📦 [233boy/Xray](https://github.com/233boy/Xray)
`⭐ Stars: 2,860` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.37](https://github.com/233boy/Xray/releases/tag/v1.37) (2026-11-02)`

> **简介**：最好用的 Xray 一键安装脚本 & 管理脚本

**💡 核心亮点更新 (中文)**：
更新
```
xray up sh
```

变化

默认添加 Hysteria2 协议


关注我们

网站: https://233boy.com

群组: https://t.me/tg233boy

频道: https://t.me/tg2333

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 更新
```
xray up sh
```

## 变化

默认添加 Hysteria2 协议


## 关注我们

网站: https://233boy.com

群组: https://t.me/tg233boy

频道: https://t.me/tg2333
```
</details>

---
### 📦 [enfein/mieru](https://github.com/enfein/mieru)
`⭐ Stars: 2,839` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.40.0](https://github.com/enfein/mieru/releases/tag/v3.40.0) (2026-11-23)`

> **简介**：mieru is a socks5 / HTTP / HTTPS proxy to bypass censorship. 見える是一款 socks5 / HTTP / HTTPS 网络代理翻墙工具。

**💡 核心亮点更新 (中文)**：
1.支持在mieru API中解析socks5 UDP关联中的FQDN。
2. 允许在socks5 UDP 关联中发送空负载。
3.添加TCP代理协议的服务器认证DEBUG日志。
4.mita服务器阻止新客户端使用UDP pro打开会话请求

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
1. Support parsing FQDN in socks5 UDP associate in mieru API.
2. Allow sending empty payload in socks5 UDP associate.
3. Add server authentication DEBUG log for TCP proxy protocol.
4. mita server blocks new client open session request with UDP proxy protocol when under pressure (issue #334).
5. Fix a vulnerability that allows a client to bypass a private IP check in egress traffic.
6. Fix an issue that client open session can stuck with UDP proxy protocol (bug #329).
7. Fix a race condition in Mita server's per-user metrics.

---

1. 在 mieru API 中支持解析 socks5 UDP associate 中的 FQDN。
2. 允许在 socks5 UDP associate 中发送空载荷。
3. 为 TCP 代理协议添加服务器认证的 DEBUG 日志。
4. mita 服务器在高负载压力下会阻止使用 UDP 代理协议的客户端建立新会话请求。
5. 修复客户端在出站流量中可以绕过私有 IP 检查的漏洞。
6. 修复使用 UDP 代理协议时客户端建立会话可能卡住的问题。
7. 修复 mita 服务器按用户统计指标中的竞态条件。
```
</details>

---
### 📦 [v2rayA/v2rayA](https://github.com/v2rayA/v2rayA)
`⭐ Stars: 15,917` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.16](https://github.com/v2rayA/v2rayA/releases/tag/v2.5.16) (2026-11-18)`

> **简介**：一个基于 Xray 的核心的 Web 客户端，在 Linux、Windows 和 macOS 上具有全局透明代理。

**💡 核心亮点更新 (中文)**：
* build(docker)：通过 https://github.com/v2rayA/v2rayA/pull/2124 在镜像中安装发行版的 Alpine 包
* 壮举：在 https://github.com/v2rayA/v2rayA/pull/2058 中添加按订阅更新策略和恢复
* 修复：通过 https://github.com/v2rayA/v2rayA/pull/2140 到达 Docker 内部环回的核心代理端口

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* chore(deps): bump axios to 0.34.0 and set request headers in place by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2122
* ci: link the loong64 binaries statically against musl by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2125
* ci: install the Linux packages before uploading them by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2123
* ci: give development builds a package version dpkg and pacman accept by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2126
* build(docker): install the release's Alpine package in the image by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2124
* feat: add per-subscription update policies and recovery by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2058
* fix: reach the core's proxy ports on loopback inside Docker by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2140
* feat(gui): add an Iran rule set to the RoutingA templates by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2142
* feat: sort nodes by latency and select the ones that failed the test by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2141
* feat: expose native proxy-group balancing strategies by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2071
* feat(subscription): 为每个订阅增加节点解析 DNS by @nan0in in https://github.com/v2rayA/v2rayA/pull/2111
* feat: add global node check mode and custom target URL by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2130

## New Contributors
* @nan0in made their first co
```
</details>

---
### 📦 [HyNetworks/hysteria](https://github.com/HyNetworks/hysteria)
`⭐ Stars: 23,245` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [app/v2.14.0](https://github.com/HyNetworks/hysteria/releases/tag/app/v2.14.0) (2026-11-15)`

> **简介**：Hysteria 是一款功能强大、速度快如闪电且抗审查的开源代理软件

**💡 核心亮点更新 (中文)**：
- 将 [ACL](https://hysteria.network/docs/advanced/ACL/) 切换到基于 [expr](https://expr-lang.org/) 的新引擎
- 规则现在是表达式，使用“acl.rules”或“acl.rulesFile”设置。除了目的地和协议之外，它们还可以匹配客户端的身份验证 ID 和地址，例如通过不同的出站路由每个用户
- 添加了“hysteria acl test”以[检查请求将使用哪个规则和出站](https://hysteria.network/docs/advanced/ACL/#testing-rules)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- Switched [ACL](https://hysteria.network/docs/advanced/ACL/) to a new engine based on [expr](https://expr-lang.org/)
    - Rules are now expressions, set with `acl.rules` or `acl.rulesFile`. Besides the destination and protocol, they can match on the client's authentication ID and address, e.g. to route each user through a different outbound
    - Added `hysteria acl test` to [check which rule and outbound a request would use](https://hysteria.network/docs/advanced/ACL/#testing-rules)
    - The [legacy syntax](https://hysteria.network/docs/advanced/ACL/#legacy-syntax) (`acl.file` and `acl.inline`) still works. Legacy rules can be [mixed into `acl.rules`](https://hysteria.network/docs/advanced/ACL/#mixing-legacy-rules-into-rules), or converted with [`hysteria acl translate`](https://hysteria.network/docs/advanced/ACL/#converting-legacy-rules)
    - Fixed legacy port ranges starting at 0 (e.g. `udp/0-100`) matching every port
- Improved UDP forwarding performance by reducing per-packet overhead (about 30% more packets per second for small-packet upload)
- Updated quic-go to v0.65.0

---

- [ACL](https://hysteria.network/zh/docs/advanced/ACL/) 改用基于 [expr](https://expr-lang.org/) 的全新引擎
    - 规则现在以表达式的形式编写，通过 `acl.rules` 或 `acl.rulesFile` 设置。除目标地址和协议外，还可以根据客户端的验证 ID 和地址进行匹配，例如让不同用户走不同出站
    - 新增 `hysteria acl test`，用于[测试某个请求会使用哪条规则和哪个出站](https://hysteria.network/zh/docs/advanced/ACL/#testing-rules)
    - [旧版语法](https://hysteria.network/zh/docs/advanced/ACL/#legacy-syntax)（`acl.fi
```
</details>

---
### 📦 [Anankke/SSPanel-UIM](https://github.com/Anankke/SSPanel-UIM)
`⭐ Stars: 10,445` &nbsp;|&nbsp; `💻 语言: PHP` &nbsp;|&nbsp; `🏷️ 最新版本: [26.3.0](https://github.com/Anankke/SSPanel-UIM/releases/tag/26.3.0) (2026-11-13)`

> **简介**：多用途代理服务管理系统

**💡 核心亮点更新 (中文)**：
- amd64 和 arm64 的官方镜像“ghcr.io/anankke/sspanel-uim”，带有 Compose 部署，请参阅“docker/README.md”
- 迁移在第一次失败时停止，并在下次运行时恢复
- `xcat Migration` 因参数缺失或未知而退出 2

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Upgrade from 26.2.0 with `bash update.sh release 26.3.0 2025073100`. No schema change.

### Added

- Official image `ghcr.io/anankke/sspanel-uim` for amd64 and arm64, with a Compose deployment, see `docker/README.md`

### Changed

- Migrations stop at the first failure and resume from it on the next run
- `xcat Migration` exits 2 on a missing or unknown argument
- Admin balance edits are recorded as adjustments with a note

### Fixed

- HTTP 500 when saving a user in the admin panel
- Balance and traffic accounting under concurrent requests
- Sorting and ban end time in the admin log tables
```
</details>

---
### 📦 [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)
`⭐ Stars: 21,143` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [202611292204](https://github.com/Loyalsoldier/v2ray-rules-dat/releases/tag/202611292204) (2026-11-29)`

> **简介**：🦄 🎃 👻 V2Ray 路由规则文件加强版，可代替 V2Ray 官方 geoip.dat 和 geosite.dat，适用于 V2Ray、Xray-core、mihomo(Clash-Meta)、hysteria、Trojan-Go 和 leaf。Enhanced edition of V2Ray rules dat files, applicable to V2Ray, Xray-core, mihomo(Clash-Meta), hysteria, Trojan-Go and leaf.

**💡 核心亮点更新 (中文)**：
该版本未提供详细更新说明。

---
### 📦 [Openwrt-Passwall/openwrt-passwall](https://github.com/Openwrt-Passwall/openwrt-passwall)
`⭐ Stars: 10,037` &nbsp;|&nbsp; `💻 语言: Lua` &nbsp;|&nbsp; `🏷️ 最新版本: [26.11.23-1](https://github.com/Openwrt-Passwall/openwrt-passwall/releases/tag/26.11.23-1) (2026-11-23)`

> **简介**：暂无项目描述

**💡 核心亮点更新 (中文)**：
* 请按照 [openwrt-passwall-build](https://github.com/moetayuko/openwrt-passwall-build) 仓库的说明，将其提供的软件源添加到设备中，然后直接使用包管理器安装。
* 从 [SourceForge](https://sourceforge.net/projects/openwrt-passwall-build/files/) 下载预构建的软件包。
* 将文件上传到您的设备，使用 Shell 命令进行安装。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
![](https://img.shields.io/github/downloads/Openwrt-Passwall/openwrt-passwall/26.11.23-1/total?style=flat-square)
## :mega: 获取其他软件包 / How to Get Other Packages

### 方式 1：添加软件源 / Method 1: Add Software Source
 * 请按照 [openwrt-passwall-build](https://github.com/moetayuko/openwrt-passwall-build) 仓库的说明，将其提供的软件源添加到设备中，然后直接使用包管理器安装。
  Follow the instructions in the [openwrt-passwall-build](https://github.com/moetayuko/openwrt-passwall-build) repository to add the provided software source to your device, then install directly using the package manager.

### 方式 2：手动下载并安装 / Method 2: Manual Download and Install

* 从 [SourceForge](https://sourceforge.net/projects/openwrt-passwall-build/files/) 下载预构建的软件包。
  Download prebuilt packages from [SourceForge](https://sourceforge.net/projects/openwrt-passwall-build/files/).

* 将文件上传到您的设备，使用 Shell 命令进行安装。
  Upload files to your device, install it with shell command.

ipk
```
opkg install /path/to/package.ipk
```
apk
```
apk add --allow-untrusted /path/to/package.apk
```

:warning: 请将 /path/to/package 替换为实际下载的软件包路径。
- Replace /path/to/package with the actual path of the downloaded packages.

---
## :rocket: 配套固件与工具 / Firmwares & Tools

### :fire: [OpenWrtAction](https://github.com/smallprogram/OpenWrtAction) —— 集成 Passwall 的 CI 固件 / Ready-to-use firmware with Passwall
* 集成官方 OpenWrt 25.12、ImmortalWrt 25.12、Lean (Snapshot) 固件，支持 x86、R2S、R2C、R4S、R5S、R5C、H66K、H68K、H69K、R66S、R68S 等设备，刷入即用。
  Firmware built on official OpenWrt 25.12, ImmortalWrt 25.12
```
</details>

---
### 📦 [netchx/netch](https://github.com/netchx/netch)
`⭐ Stars: 17,940` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [2.1.4](https://github.com/netchx/netch/releases/tag/2.1.4) (2026-11-30)`

> **简介**：一个简单的代理客户端

**💡 核心亮点更新 (中文)**：
- 应用内更新会保留比发行包更新的本地内核，包括 sing-box 对应的 `libcronet.dll`。如果无法比较版本，更新器会列出受影响的内核，并在安装随包版本前征求确认。
- 下载页会在检测或更新 pcap2socks 前检查抓包驱动和 Visual C++ v14（x64）运行库。缺少依赖时显示安装入口和重新检测按钮，批量更新仍可处理其他内核。
- In-app updates preserve local cores that are newer than the bundled versions, including the matching `libcronet.dll` for sing-box. When versions cannot be compared, the updater lists the affected cores and asks before installing the bundled versions.

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 中文更新日志

- 应用内更新会保留比发行包更新的本地内核，包括 sing-box 对应的 `libcronet.dll`。如果无法比较版本，更新器会列出受影响的内核，并在安装随包版本前征求确认。
- 下载页会在检测或更新 pcap2socks 前检查抓包驱动和 Visual C++ v14（x64）运行库。缺少依赖时显示安装入口和重新检测按钮，批量更新仍可处理其他内核。

## English Changelog

- In-app updates preserve local cores that are newer than the bundled versions, including the matching `libcronet.dll` for sing-box. When versions cannot be compared, the updater lists the affected cores and asks before installing the bundled versions.
- Downloads checks the packet capture driver and the Visual C++ v14 (x64) runtime before probing or updating pcap2socks. When dependencies are missing, it shows installation links and a recheck button. Bulk updates can still process other cores.

## 下载与启动 / Download & Launch

- **自带框架版（推荐）**：下载 `Netch-2.1.4-winui-x64-self-contained.7z`，内置 `.NET 10` 与 Windows App SDK 运行时。
- **系统框架版（更轻量）**：下载 `Netch-2.1.4-winui-x64-framework-dependent.7z`，内置 Windows App SDK，需系统已安装 [.NET 10 Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)。

1. 两个版本均为单文件便携包，请完整解压并保留压缩包内的目录结构（包括 `bin/`、`mode/`、`logging/`、`data/` 与 `licenses/`）。
2. 右键 `Netch.App.exe`，选择“以管理员身份运行”。

- **Self-contained (recommended)**: Download `Netch-2.1.4-winui-x64-self-contained.7z` with bundled `.NET 10` and Windows App SDK runtimes.
- **Framework-dependent (lightweight)**: Download `Netch-2.1.4-winui-x64-framework-dependent.7z` with the Windows App SDK bundled. It requires [.NET 10 Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)
```
</details>

---

## 🛑 建议清理 / 放弃维护项目

<details>
<summary>⚠️ 点击展开已放弃维护或超过 1 年停更的仓库清单 (140 个)</summary>

| 仓库名称 | Stars | 状态说明 | 操作建议 |
| :--- | :---: | :--- | :---: |
| [remotely-save/remotely-save](https://github.com/remotely-save/remotely-save) | 8,367 | 超过 749 天无代码提交 | [进入取消 Star](https://github.com/remotely-save/remotely-save) |
| [nexu-io/nexu](https://github.com/nexu-io/nexu) | 3,299 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/nexu-io/nexu) |
| [cityflow-project/CityFlow](https://github.com/cityflow-project/CityFlow) | 1,036 | 超过 467 天无代码提交 | [进入取消 Star](https://github.com/cityflow-project/CityFlow) |
| [facebookresearch/demucs](https://github.com/facebookresearch/demucs) | 10,431 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/facebookresearch/demucs) |
| [fufankeji/DeepSeek-OCR-Web](https://github.com/fufankeji/DeepSeek-OCR-Web) | 570 | 超过 398 天无代码提交 | [进入取消 Star](https://github.com/fufankeji/DeepSeek-OCR-Web) |
| [JimmyLv/awesome-nano-banana](https://github.com/JimmyLv/awesome-nano-banana) | 8,786 | 超过 447 天无代码提交 | [进入取消 Star](https://github.com/JimmyLv/awesome-nano-banana) |
| [btjawa/BiliTools](https://github.com/btjawa/BiliTools) | 4,972 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/btjawa/BiliTools) |
| [ehang-io/nps](https://github.com/ehang-io/nps) | 34,256 | 超过 914 天无代码提交 | [进入取消 Star](https://github.com/ehang-io/nps) |
| [kkangert/kspider](https://github.com/kkangert/kspider) | 1,261 | 超过 833 天无代码提交 | [进入取消 Star](https://github.com/kkangert/kspider) |
| [xenova/whisper-web](https://github.com/xenova/whisper-web) | 3,343 | 超过 789 天无代码提交 | [进入取消 Star](https://github.com/xenova/whisper-web) |
| [shadowsocks/luci-app-shadowsocks](https://github.com/shadowsocks/luci-app-shadowsocks) | 1,147 | 超过 1281 天无代码提交 | [进入取消 Star](https://github.com/shadowsocks/luci-app-shadowsocks) |
| [sinaptik-ai/pandas-ai](https://github.com/sinaptik-ai/pandas-ai) | 23,969 | 超过 397 天无代码提交 | [进入取消 Star](https://github.com/sinaptik-ai/pandas-ai) |
| [adithya-s-k/marker-api](https://github.com/adithya-s-k/marker-api) | 979 | 超过 775 天无代码提交 | [进入取消 Star](https://github.com/adithya-s-k/marker-api) |
| [yuchannslv5/warpflare](https://github.com/yuchannslv5/warpflare) | 334 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/yuchannslv5/warpflare) |
| [vvbbnn00/WARP-Clash-API](https://github.com/vvbbnn00/WARP-Clash-API) | 8,788 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/vvbbnn00/WARP-Clash-API) |
| [chika0801/hysteria-install](https://github.com/chika0801/hysteria-install) | 178 | 超过 878 天无代码提交 | [进入取消 Star](https://github.com/chika0801/hysteria-install) |
| [bohanwood/debi](https://github.com/bohanwood/debi) | 1,769 | 超过 368 天无代码提交 | [进入取消 Star](https://github.com/bohanwood/debi) |
| [yeahwu/InstallOS](https://github.com/yeahwu/InstallOS) | 86 | 超过 1635 天无代码提交 | [进入取消 Star](https://github.com/yeahwu/InstallOS) |
| [bulianglin/psub](https://github.com/bulianglin/psub) | 1,755 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/bulianglin/psub) |
| [chatchat-space/Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) | 38,710 | 超过 385 天无代码提交 | [进入取消 Star](https://github.com/chatchat-space/Langchain-Chatchat) |
| [lizongying/my-tv](https://github.com/lizongying/my-tv) | 31,958 | 超过 893 天无代码提交 | [进入取消 Star](https://github.com/lizongying/my-tv) |
| [joevess/IPTV](https://github.com/joevess/IPTV) | 10,276 | 超过 698 天无代码提交 | [进入取消 Star](https://github.com/joevess/IPTV) |
| [lecepin/WeChatVideoDownloader](https://github.com/lecepin/WeChatVideoDownloader) | 4,656 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/lecepin/WeChatVideoDownloader) |
| [hiroi-sora/Umi-OCR](https://github.com/hiroi-sora/Umi-OCR) | 49,107 | 超过 374 天无代码提交 | [进入取消 Star](https://github.com/hiroi-sora/Umi-OCR) |
| [linexjlin/GPTs](https://github.com/linexjlin/GPTs) | 32,012 | 超过 794 天无代码提交 | [进入取消 Star](https://github.com/linexjlin/GPTs) |
| [imDazui/Tvlist-awesome-m3u-m3u8](https://github.com/imDazui/Tvlist-awesome-m3u-m3u8) | 30,496 | 超过 380 天无代码提交 | [进入取消 Star](https://github.com/imDazui/Tvlist-awesome-m3u-m3u8) |
| [lxfater/Awesome-GPTs](https://github.com/lxfater/Awesome-GPTs) | 1,154 | 超过 1104 天无代码提交 | [进入取消 Star](https://github.com/lxfater/Awesome-GPTs) |
| [ClashDotNetFramework/experimental-clash](https://github.com/ClashDotNetFramework/experimental-clash) | 239 | 超过 1819 天无代码提交 | [进入取消 Star](https://github.com/ClashDotNetFramework/experimental-clash) |
| [zzzgydi/clash-verge](https://github.com/zzzgydi/clash-verge) | 21,824 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/zzzgydi/clash-verge) |
| [ddgth/cf2dns](https://github.com/ddgth/cf2dns) | 5,216 | 超过 693 天无代码提交 | [进入取消 Star](https://github.com/ddgth/cf2dns) |
| [zizifn/edgetunnel](https://github.com/zizifn/edgetunnel) | 9,353 | 超过 733 天无代码提交 | [进入取消 Star](https://github.com/zizifn/edgetunnel) |
| [missuo/Hysteria2](https://github.com/missuo/Hysteria2) | 204 | 超过 823 天无代码提交 | [进入取消 Star](https://github.com/missuo/Hysteria2) |
| [Misaka-blog/hysteria-install](https://github.com/Misaka-blog/hysteria-install) | 632 | 超过 955 天无代码提交 | [进入取消 Star](https://github.com/Misaka-blog/hysteria-install) |
| [MatsuriDayo/nekoray](https://github.com/MatsuriDayo/nekoray) | 15,204 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/MatsuriDayo/nekoray) |
| [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | 28,810 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/blackmatrix7/ios_rule_script) |
| [FranzKafkaYu/x-ui](https://github.com/FranzKafkaYu/x-ui) | 8,408 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/FranzKafkaYu/x-ui) |
| [rwv/chinese-dos-games](https://github.com/rwv/chinese-dos-games) | 10,366 | 超过 844 天无代码提交 | [进入取消 Star](https://github.com/rwv/chinese-dos-games) |
| [getumbrel/llama-gpt](https://github.com/getumbrel/llama-gpt) | 10,926 | 超过 950 天无代码提交 | [进入取消 Star](https://github.com/getumbrel/llama-gpt) |
| [WangWenBin2017/OpenWrt-SSRPLUS](https://github.com/WangWenBin2017/OpenWrt-SSRPLUS) | 560 | 超过 637 天无代码提交 | [进入取消 Star](https://github.com/WangWenBin2017/OpenWrt-SSRPLUS) |
| [prompt-engineering/click-prompt](https://github.com/prompt-engineering/click-prompt) | 2,384 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/prompt-engineering/click-prompt) |
| [AutodeskAILab/Building-GAN](https://github.com/AutodeskAILab/Building-GAN) | 101 | 超过 1640 天无代码提交 | [进入取消 Star](https://github.com/AutodeskAILab/Building-GAN) |
| [novicezk/midjourney-proxy](https://github.com/novicezk/midjourney-proxy) | 5,375 | 超过 484 天无代码提交 | [进入取消 Star](https://github.com/novicezk/midjourney-proxy) |
| [adams549659584/go-proxy-bingai](https://github.com/adams549659584/go-proxy-bingai) | 8,379 | 超过 985 天无代码提交 | [进入取消 Star](https://github.com/adams549659584/go-proxy-bingai) |
| [tryptech/obs-zoom-and-follow](https://github.com/tryptech/obs-zoom-and-follow) | 440 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/tryptech/obs-zoom-and-follow) |
| [XingangPan/DragGAN](https://github.com/XingangPan/DragGAN) | 35,831 | 超过 925 天无代码提交 | [进入取消 Star](https://github.com/XingangPan/DragGAN) |
| [lewangdev/faster-whisper-youtube](https://github.com/lewangdev/faster-whisper-youtube) | 557 | 超过 1198 天无代码提交 | [进入取消 Star](https://github.com/lewangdev/faster-whisper-youtube) |
| [artidoro/qlora](https://github.com/artidoro/qlora) | 11,077 | 超过 902 天无代码提交 | [进入取消 Star](https://github.com/artidoro/qlora) |
| [langgenius/webapp-conversation](https://github.com/langgenius/webapp-conversation) | 1,095 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/langgenius/webapp-conversation) |
| [3andne/restls](https://github.com/3andne/restls) | 379 | 超过 1121 天无代码提交 | [进入取消 Star](https://github.com/3andne/restls) |
| [jtsang4/claude-to-chatgpt](https://github.com/jtsang4/claude-to-chatgpt) | 1,298 | 超过 834 天无代码提交 | [进入取消 Star](https://github.com/jtsang4/claude-to-chatgpt) |
| [yorunning/clash-conf](https://github.com/yorunning/clash-conf) | 104 | 超过 866 天无代码提交 | [进入取消 Star](https://github.com/yorunning/clash-conf) |
| [svc-develop-team/so-vits-svc](https://github.com/svc-develop-team/so-vits-svc) | 28,021 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/svc-develop-team/so-vits-svc) |
| [xiaye13579/BBLL](https://github.com/xiaye13579/BBLL) | 17,526 | 超过 640 天无代码提交 | [进入取消 Star](https://github.com/xiaye13579/BBLL) |
| [camenduru/MiniGPT-4-colab](https://github.com/camenduru/MiniGPT-4-colab) | 120 | 超过 1218 天无代码提交 | [进入取消 Star](https://github.com/camenduru/MiniGPT-4-colab) |
| [Vision-CAIR/MiniGPT-4](https://github.com/Vision-CAIR/MiniGPT-4) | 25,549 | 超过 819 天无代码提交 | [进入取消 Star](https://github.com/Vision-CAIR/MiniGPT-4) |
| [acheong08/ChatGPT](https://github.com/acheong08/ChatGPT) | 28,024 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/acheong08/ChatGPT) |
| [microsoft/JARVIS](https://github.com/microsoft/JARVIS) | 25,809 | 超过 488 天无代码提交 | [进入取消 Star](https://github.com/microsoft/JARVIS) |
| [choephix/auto-gpt-webui](https://github.com/choephix/auto-gpt-webui) | 116 | 超过 986 天无代码提交 | [进入取消 Star](https://github.com/choephix/auto-gpt-webui) |
| [facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything) | 55,202 | 超过 802 天无代码提交 | [进入取消 Star](https://github.com/facebookresearch/segment-anything) |
| [zai-org/ChatGLM-6B](https://github.com/zai-org/ChatGLM-6B) | 40,830 | 超过 886 天无代码提交 | [进入取消 Star](https://github.com/zai-org/ChatGLM-6B) |
| [ihciah/shadow-tls](https://github.com/ihciah/shadow-tls) | 2,678 | 超过 583 天无代码提交 | [进入取消 Star](https://github.com/ihciah/shadow-tls) |
| [jxbbb/ADAPT](https://github.com/jxbbb/ADAPT) | 421 | 超过 902 天无代码提交 | [进入取消 Star](https://github.com/jxbbb/ADAPT) |
| [mayooear/ai-pdf-chatbot-langchain](https://github.com/mayooear/ai-pdf-chatbot-langchain) | 16,568 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/mayooear/ai-pdf-chatbot-langchain) |
| [lencx/ChatGPT](https://github.com/lencx/ChatGPT) | 54,686 | 超过 822 天无代码提交 | [进入取消 Star](https://github.com/lencx/ChatGPT) |
| [nekohasekai/SagerNet](https://github.com/nekohasekai/SagerNet) | 56 | 超过 1785 天无代码提交 | [进入取消 Star](https://github.com/nekohasekai/SagerNet) |
| [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) | 7,601 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/P3TERX/Actions-OpenWrt) |
| [R86S/R86S-QuickInstaller](https://github.com/R86S/R86S-QuickInstaller) | 64 | 超过 1206 天无代码提交 | [进入取消 Star](https://github.com/R86S/R86S-QuickInstaller) |
| [WeNeedHome/SummaryOfLoanSuspension](https://github.com/WeNeedHome/SummaryOfLoanSuspension) | 20,308 | 超过 870 天无代码提交 | [进入取消 Star](https://github.com/WeNeedHome/SummaryOfLoanSuspension) |
| [zanzhz1101/LingMaxDNS](https://github.com/zanzhz1101/LingMaxDNS) | 23 | 超过 1601 天无代码提交 | [进入取消 Star](https://github.com/zanzhz1101/LingMaxDNS) |
| [IrineSistiana/mosdns-cn](https://github.com/IrineSistiana/mosdns-cn) | 324 | 超过 1642 天无代码提交 | [进入取消 Star](https://github.com/IrineSistiana/mosdns-cn) |
| [chika0801/Xray-install](https://github.com/chika0801/Xray-install) | 271 | 超过 1094 天无代码提交 | [进入取消 Star](https://github.com/chika0801/Xray-install) |
| [scutan90/DeepLearning-500-questions](https://github.com/scutan90/DeepLearning-500-questions) | 57,734 | 超过 886 天无代码提交 | [进入取消 Star](https://github.com/scutan90/DeepLearning-500-questions) |
| [Chikage0o0/Linux-NetSpeed](https://github.com/Chikage0o0/Linux-NetSpeed) | 3,731 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/Chikage0o0/Linux-NetSpeed) |
| [KFERMercer/OpenWrt-CI](https://github.com/KFERMercer/OpenWrt-CI) | 1,403 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/KFERMercer/OpenWrt-CI) |
| [qTox/qTox](https://github.com/qTox/qTox) | 4,971 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/qTox/qTox) |
| [quericy/one-key-ikev2-vpn](https://github.com/quericy/one-key-ikev2-vpn) | 2,104 | 超过 2205 天无代码提交 | [进入取消 Star](https://github.com/quericy/one-key-ikev2-vpn) |
| [riverscn/openwrt-iptvhelper](https://github.com/riverscn/openwrt-iptvhelper) | 371 | 超过 1921 天无代码提交 | [进入取消 Star](https://github.com/riverscn/openwrt-iptvhelper) |
| [frainzy1477/luci-app-clash](https://github.com/frainzy1477/luci-app-clash) | 1,619 | 超过 1711 天无代码提交 | [进入取消 Star](https://github.com/frainzy1477/luci-app-clash) |
| [Sanster/IOPaint](https://github.com/Sanster/IOPaint) | 23,285 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/Sanster/IOPaint) |
| [LANDrop/LANDrop](https://github.com/LANDrop/LANDrop) | 5,997 | 超过 838 天无代码提交 | [进入取消 Star](https://github.com/LANDrop/LANDrop) |
| [saveweb/review-2021](https://github.com/saveweb/review-2021) | 755 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/saveweb/review-2021) |
| [iranee/qnap-aliyunpan-webdav](https://github.com/iranee/qnap-aliyunpan-webdav) | 273 | 超过 1513 天无代码提交 | [进入取消 Star](https://github.com/iranee/qnap-aliyunpan-webdav) |
| [haoel/haoel.github.io](https://github.com/haoel/haoel.github.io) | 13,088 | 超过 1298 天无代码提交 | [进入取消 Star](https://github.com/haoel/haoel.github.io) |
| [tindy2013/stairspeedtest-reborn](https://github.com/tindy2013/stairspeedtest-reborn) | 3,817 | 超过 1270 天无代码提交 | [进入取消 Star](https://github.com/tindy2013/stairspeedtest-reborn) |
| [P3TERX/warp.sh](https://github.com/P3TERX/warp.sh) | 3,913 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/P3TERX/warp.sh) |
| [TheMRLL/WinXray](https://github.com/TheMRLL/WinXray) | 2,782 | 超过 1007 天无代码提交 | [进入取消 Star](https://github.com/TheMRLL/WinXray) |
| [Mikubill/cowtransfer-uploader](https://github.com/Mikubill/cowtransfer-uploader) | 447 | 超过 1754 天无代码提交 | [进入取消 Star](https://github.com/Mikubill/cowtransfer-uploader) |
| [281677160/build-actions](https://github.com/281677160/build-actions) | 388 | 超过 489 天无代码提交 | [进入取消 Star](https://github.com/281677160/build-actions) |
| [vaxilu/x-ui](https://github.com/vaxilu/x-ui) | 19,063 | 超过 832 天无代码提交 | [进入取消 Star](https://github.com/vaxilu/x-ui) |
| [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 37,778 | 超过 845 天无代码提交 | [进入取消 Star](https://github.com/xinntao/Real-ESRGAN) |
| [zu1k/proxypool](https://github.com/zu1k/proxypool) | 4,038 | 超过 1329 天无代码提交 | [进入取消 Star](https://github.com/zu1k/proxypool) |
| [TachibanaYoshino/AnimeGAN](https://github.com/TachibanaYoshino/AnimeGAN) | 4,613 | 超过 1579 天无代码提交 | [进入取消 Star](https://github.com/TachibanaYoshino/AnimeGAN) |
| [yuanzhoulvpi2017/tiny_python](https://github.com/yuanzhoulvpi2017/tiny_python) | 173 | 超过 1394 天无代码提交 | [进入取消 Star](https://github.com/yuanzhoulvpi2017/tiny_python) |
| [haiibo/OpenWrt](https://github.com/haiibo/OpenWrt) | 3,161 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/haiibo/OpenWrt) |
| [VergilGao/openwrt-packages](https://github.com/VergilGao/openwrt-packages) | 11 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/VergilGao/openwrt-packages) |
| [VergilGao/openwrt-compiler](https://github.com/VergilGao/openwrt-compiler) | 13 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/VergilGao/openwrt-compiler) |
| [OpenELEC/OpenELEC.tv](https://github.com/OpenELEC/OpenELEC.tv) | 1,621 | 超过 3376 天无代码提交 | [进入取消 Star](https://github.com/OpenELEC/OpenELEC.tv) |
| [github/copilot-docs](https://github.com/github/copilot-docs) | 23,140 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/github/copilot-docs) |
| [Kiougar/luci-wrtbwmon](https://github.com/Kiougar/luci-wrtbwmon) | 355 | 超过 1893 天无代码提交 | [进入取消 Star](https://github.com/Kiougar/luci-wrtbwmon) |
| [EtherDream/jsproxy](https://github.com/EtherDream/jsproxy) | 9,312 | 超过 973 天无代码提交 | [进入取消 Star](https://github.com/EtherDream/jsproxy) |
| [cheat-engine/cheat-engine](https://github.com/cheat-engine/cheat-engine) | 19,544 | 超过 590 天无代码提交 | [进入取消 Star](https://github.com/cheat-engine/cheat-engine) |
| [ffffffff0x/Dork-Admin](https://github.com/ffffffff0x/Dork-Admin) | 1,912 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/ffffffff0x/Dork-Admin) |
| [ffffffff0x/Digital-Privacy](https://github.com/ffffffff0x/Digital-Privacy) | 4,933 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/ffffffff0x/Digital-Privacy) |
| [Autodesk/civilconnection](https://github.com/Autodesk/civilconnection) | 122 | 超过 1459 天无代码提交 | [进入取消 Star](https://github.com/Autodesk/civilconnection) |
| [0xHJK/CleanApps](https://github.com/0xHJK/CleanApps) | 165 | 超过 1925 天无代码提交 | [进入取消 Star](https://github.com/0xHJK/CleanApps) |
| [KANIKIG/Multi-EasyGost](https://github.com/KANIKIG/Multi-EasyGost) | 1,939 | 超过 973 天无代码提交 | [进入取消 Star](https://github.com/KANIKIG/Multi-EasyGost) |
| [Kurokosama/AutoBuild-OpenWRT](https://github.com/Kurokosama/AutoBuild-OpenWRT) | 88 | 超过 1612 天无代码提交 | [进入取消 Star](https://github.com/Kurokosama/AutoBuild-OpenWRT) |
| [differentrain/DeletionTool](https://github.com/differentrain/DeletionTool) | 94 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/differentrain/DeletionTool) |
| [hideuvpn/android-google-play-store](https://github.com/hideuvpn/android-google-play-store) | 3,717 | 超过 1594 天无代码提交 | [进入取消 Star](https://github.com/hideuvpn/android-google-play-store) |
| [XJP-GIT/AntiZhaPian](https://github.com/XJP-GIT/AntiZhaPian) | 3,160 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/XJP-GIT/AntiZhaPian) |
| [jerrykuku/luci-app-ttnode](https://github.com/jerrykuku/luci-app-ttnode) | 89 | 超过 1770 天无代码提交 | [进入取消 Star](https://github.com/jerrykuku/luci-app-ttnode) |
| [KevinSHIT/NaiveSharp](https://github.com/KevinSHIT/NaiveSharp) | 97 | 超过 2215 天无代码提交 | [进入取消 Star](https://github.com/KevinSHIT/NaiveSharp) |
| [prasmussen/gdrive](https://github.com/prasmussen/gdrive) | 8,938 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/prasmussen/gdrive) |
| [tostercx/GTAO_Booster_PoC](https://github.com/tostercx/GTAO_Booster_PoC) | 2,861 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/tostercx/GTAO_Booster_PoC) |
| [ilxp/luci-app-ikoolproxy](https://github.com/ilxp/luci-app-ikoolproxy) | 502 | 超过 625 天无代码提交 | [进入取消 Star](https://github.com/ilxp/luci-app-ikoolproxy) |
| [kiddin9/luci-app-dnsfilter](https://github.com/kiddin9/luci-app-dnsfilter) | 123 | 超过 659 天无代码提交 | [进入取消 Star](https://github.com/kiddin9/luci-app-dnsfilter) |
| [h31105/deployX.sh](https://github.com/h31105/deployX.sh) | 416 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/h31105/deployX.sh) |
| [jerrykuku/openwrt-package](https://github.com/jerrykuku/openwrt-package) | 147 | 超过 1122 天无代码提交 | [进入取消 Star](https://github.com/jerrykuku/openwrt-package) |
| [frainzy1477/luci-app-trojan](https://github.com/frainzy1477/luci-app-trojan) | 120 | 超过 2029 天无代码提交 | [进入取消 Star](https://github.com/frainzy1477/luci-app-trojan) |
| [atrandys/xray](https://github.com/atrandys/xray) | 88 | 超过 1737 天无代码提交 | [进入取消 Star](https://github.com/atrandys/xray) |
| [v2board/v2board](https://github.com/v2board/v2board) | 5,066 | 超过 986 天无代码提交 | [进入取消 Star](https://github.com/v2board/v2board) |
| [ShadowsocksR-Live/iShadowsocksR](https://github.com/ShadowsocksR-Live/iShadowsocksR) | 601 | 超过 944 天无代码提交 | [进入取消 Star](https://github.com/ShadowsocksR-Live/iShadowsocksR) |
| [SuperNG6/Aria2-Trackers](https://github.com/SuperNG6/Aria2-Trackers) | 308 | 超过 2136 天无代码提交 | [进入取消 Star](https://github.com/SuperNG6/Aria2-Trackers) |
| [kakaruoterl/vless_install](https://github.com/kakaruoterl/vless_install) | 29 | 超过 2293 天无代码提交 | [进入取消 Star](https://github.com/kakaruoterl/vless_install) |
| [stupidloud/nanopi-openwrt](https://github.com/stupidloud/nanopi-openwrt) | 5,503 | 超过 957 天无代码提交 | [进入取消 Star](https://github.com/stupidloud/nanopi-openwrt) |
| [atrandys/trojan](https://github.com/atrandys/trojan) | 1,054 | 超过 1326 天无代码提交 | [进入取消 Star](https://github.com/atrandys/trojan) |
| [programthink/zhao](https://github.com/programthink/zhao) | 14,179 | 超过 1946 天无代码提交 | [进入取消 Star](https://github.com/programthink/zhao) |
| [RPRX/v2ray-vless](https://github.com/RPRX/v2ray-vless) | 389 | 超过 1372 天无代码提交 | [进入取消 Star](https://github.com/RPRX/v2ray-vless) |
| [h2y/Shadowrocket-ADBlock-Rules](https://github.com/h2y/Shadowrocket-ADBlock-Rules) | 16,733 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/h2y/Shadowrocket-ADBlock-Rules) |
| [p4gefau1t/trojan-go](https://github.com/p4gefau1t/trojan-go) | 8,381 | 超过 869 天无代码提交 | [进入取消 Star](https://github.com/p4gefau1t/trojan-go) |
| [Jrohy/trojan](https://github.com/Jrohy/trojan) | 5,620 | 超过 959 天无代码提交 | [进入取消 Star](https://github.com/Jrohy/trojan) |
| [mellow-io/mellow](https://github.com/mellow-io/mellow) | 3,534 | 超过 1450 天无代码提交 | [进入取消 Star](https://github.com/mellow-io/mellow) |
| [Dawneng/luci-theme-atmaterial](https://github.com/Dawneng/luci-theme-atmaterial) | 11 | 超过 1502 天无代码提交 | [进入取消 Star](https://github.com/Dawneng/luci-theme-atmaterial) |
| [trojan-gfw/igniter](https://github.com/trojan-gfw/igniter) | 3,272 | 超过 1099 天无代码提交 | [进入取消 Star](https://github.com/trojan-gfw/igniter) |
| [openwrt-develop/luci-theme-atmaterial](https://github.com/openwrt-develop/luci-theme-atmaterial) | 68 | 超过 2447 天无代码提交 | [进入取消 Star](https://github.com/openwrt-develop/luci-theme-atmaterial) |
| [trojan-gfw/trojan-quickstart](https://github.com/trojan-gfw/trojan-quickstart) | 243 | 超过 2048 天无代码提交 | [进入取消 Star](https://github.com/trojan-gfw/trojan-quickstart) |
| [FunctionClub/ZBench](https://github.com/FunctionClub/ZBench) | 1,169 | 超过 2079 天无代码提交 | [进入取消 Star](https://github.com/FunctionClub/ZBench) |
| [veekxt/v2ray-template](https://github.com/veekxt/v2ray-template) | 747 | 超过 2291 天无代码提交 | [进入取消 Star](https://github.com/veekxt/v2ray-template) |
| [HMBSbige/ShadowsocksR-Windows](https://github.com/HMBSbige/ShadowsocksR-Windows) | 6,883 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/HMBSbige/ShadowsocksR-Windows) |
| [trojan-gfw/trojan](https://github.com/trojan-gfw/trojan) | 19,750 | 超过 831 天无代码提交 | [进入取消 Star](https://github.com/trojan-gfw/trojan) |
</details>
