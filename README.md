# 📡 Starred 项目雷达看板
> 🖥️ **交互式管理看板 (shadcn/ui)**：[👉 点击进入在线雷达看板 (https://stephenchou888.github.io/my-stars-digest/)](https://stephenchou888.github.io/my-stars-digest/)

> **生成时间**：`2026-12-07` ｜ **关注项目总数**：`500` ｜ **本期更新**：`151` ｜ **弃坑预警**：`141`

| 统计指标 | 数量 | 状态提示 |
| :--- | :---: | :--- |
| 🌟 总关注库 | **500** | [进入 shadcn 在线看板管理](https://stephenchou888.github.io/my-stars-digest/) |
| 🚀 近期有更新 | **151** | 涵盖 6 个分类 |
| 🛑 建议清理/弃坑 | **141** | 建议取消 Star 保持关注列表整洁 |

---
## 🧭 领域分类速览导航

- [🤖 AI 与智能体生态 (91)](#-AI-与智能体生态)
- [📦 实用开源精选 (9)](#-实用开源精选)
- [🛠️ 系统与开发者工具 (7)](#-系统与开发者工具)
- [📝 效率办公与创作 (15)](#-效率办公与创作)
- [🎬 影音媒体与下载 (19)](#-影音媒体与下载)
- [🌐 网络与代理技术 (10)](#-网络与代理技术)

---

## <span id="-AI-与智能体生态">🤖 AI 与智能体生态</span>

### 📦 [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)
`⭐ Stars: 16,870` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) (2026-11-11)`

> **简介**：Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。

**💡 核心亮点更新 (中文)**：
- 四层逐级展开：卡片 → 概览和地图 → 时间线（一行一镜）→ 单镜文件，最后才是完整数据。一条 3 分钟口播读到概览约 2k token，完整数据约 19 万 token。
- 每个文件开头写着自己的 token 数；看到的和推断的分开写，时间线里推断的键名带 `~`。
- 字段有 JSON Schema（`rea_video/reel.schema.json`）。`rea-video reel out/ref --check` 检查一个目录是否合格，`reel.read()` 读出结构化数据。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 视频拆解标准包 Reel，报告重写，音效单独分离

这一版定下了视频拆解的标准包格式：拆片包（Reel）。拆一条视频现在得到两样东西：给人看的报告（HTML / PDF），和给模型、下游项目读的拆片包。格式介绍和规范见 [docs/reel.md](https://github.com/JuneYaooo/rea-video/blob/v0.1.0/docs/reel.md)。

**拆片包 Reel**
- 四层逐级展开：卡片 → 概览和地图 → 时间线（一行一镜）→ 单镜文件，最后才是完整数据。一条 3 分钟口播读到概览约 2k token，完整数据约 19 万 token。
- 每个文件开头写着自己的 token 数；看到的和推断的分开写，时间线里推断的键名带 `~`。
- 字段有 JSON Schema（`rea_video/reel.schema.json`）。`rea-video reel out/ref --check` 检查一个目录是否合格，`reel.read()` 读出结构化数据。
- 拆解时自动生成；旧的输出目录用 `rea-video reel out/ref` 补出来。

**给人看的报告**
- 从上往下：一句话结论 → 核心看点（开头怎么抓人、能火的几处做法，写明第几秒）→ 画面 / 包装 / 声音三层 → 叙事线 → 分镜表 → 照着复刻的步骤和每步细节 → 参考细节。每样信息只出现一次。
- 分镜表每镜分「画面里看得到的」和「工具推断的制作方式」。
- 判断依据写明是谁看的：工具测量、看图模型、AI 助手看图复核、用户纠正。
- `rea-video pdf out/ref` 用本机 Chrome 打印成 PDF；正文折叠内容展开，时间轴、逐镜取证这类查阅数据保持折叠。

**复刻方案**
- 每个 AI 生成单元写明要喂什么：首帧、尾帧、参考图、参考视频，各自从哪来、为什么要。首尾帧和参考素材不能放进同一个请求的模型（如 Seedance 2.x），每个单元只选一种：要保住商品和人物长相时用参考图，只锁构图时用首尾帧。
- Seedance 2.0 的能力补全：一次能出多个镜头，参考图 9 张、参考视频和音频各 3 段，时长 4–15 秒。默认按它规划，不再换成 2.5。能力地图新增 `exclusive_inputs` 字段。
- 同一段成片在片中用了两次（开头先放预告、结尾完整放）时，只生成一次，剪辑时放到两处。
- 拍摄场次和生成单元优先按看图认出的场景分组，特写和中景不会因为颜色不同被拆开。

**声音**
- 音效单独分离：新增对白 / 音乐 / 音效三轨分离（BandIt v2），音效从音效轨上找，不再在混音里找突然变响的点，人声的爆破音和配乐的鼓点不会再算成音效。在混了 12 个已知音效的 60 秒口播上，找到的从 1 个变成 8 个。
- 听起来一样的音效合并成一种，写明用了几次、在哪几秒；每种能直接试听，试听片段听不到人声和配乐。
- 只列卡在字幕、贴纸、切镜上的后期音效；画面自带的环境声、动作声不算。

**判断**
- 只有 AI 助手看图复核、没有看图模型时，复核的判断可以跳出工具的前两名（融合结果要正是复核选的类别，且这一镜没有 24→30 这类帧率证据）。相机拍真实手机屏幕的画面不会再停在「3D / 代码渲染」。
- 30fps 文件里每隔一帧重复，不再当成 24fps 素材的证据（那是画面几乎不动）。
- 复核时列出每镜后期加的字幕，画面里拍到的手机界面、包装上的字不再算成字
```
</details>

---
### 📦 [andrewngcanton-gif/MCP-SuperAssistant-G](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G)
`⭐ Stars: 584` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.8](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G/releases/tag/v0.2.8) (2026-12-07)`

> **简介**：通过 MCP 将 Gemini Web 和 Google AI Studio 转变为本地编码代理 — 自动读取/编辑本地项目、运行命令和循环工具调用。增强型 MCP SuperAssistant 分支，支持 WebCodex 和 RTK。

**💡 核心亮点更新 (中文)**：
**完整变更日志**：https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G/compare/v0.2.7...v0.2.8

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**Full Changelog**: https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G/compare/v0.2.7...v0.2.8
```
</details>

---
### 📦 [krillinai/OpenCreator](https://github.com/krillinai/OpenCreator)
`⭐ Stars: 14,929` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.3.5](https://github.com/krillinai/OpenCreator/releases/tag/v3.3.5) (2026-12-07)`

> **简介**：前身为 KrillinAI，适用于 120 多种语言的视频翻译和配音工具。由 Codex 提供支持的面向创作者的开源 AI 工作区。视频下载、视频翻译、创建视频、图像、音频，并在一个地方使用 Agent 进行编辑。适用于 YouTube、TikTok、Instagram 等社交媒体。

**💡 核心亮点更新 (中文)**：
- 改进了初始转录请求遇到网络错误时的恢复。 OpenCreator 在重新提交之前会检查原始请求。
- 当当前运行时不支持配置的本地提供程序时，通过选择可用的本地提供程序来改进本地转录设置。
- 改进了视频配音计时和字幕对齐。任务进度现在区分语音生成、定时调整、对齐和视频渲染。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# OpenCreator v3.3.5

## What's New

- Improved recovery when the initial transcription request encounters a network error. OpenCreator checks the original request before resubmitting it.
- Improved local transcription setup by selecting an available local provider when the configured local provider is not supported by the current Runtime.
- Improved video dubbing timing and subtitle alignment. Task progress now distinguishes speech generation, timing adjustments, alignment, and video rendering.
- Added more specific Auto Clips guidance when platform captions are unavailable and fallback transcription is rate-limited, lacks credits, is still being verified, or finds no usable speech.
- Removed the new-project entry points for Stick Figure Animation. Existing projects and their outputs remain accessible.

## OpenCreator Desktop

| Platform | Installer |
| --- | --- |
| macOS Apple Silicon | [OpenCreator-3.3.5-mac-arm64.dmg](https://github.com/krillinai/OpenCreator/releases/download/v3.3.5/OpenCreator-3.3.5-mac-arm64.dmg) |
| macOS Intel | [OpenCreator-3.3.5-mac-x64.dmg](https://github.com/krillinai/OpenCreator/releases/download/v3.3.5/OpenCreator-3.3.5-mac-x64.dmg) |
| Windows x64 | [OpenCreator-3.3.5-win-x64.exe](https://github.com/krillinai/OpenCreator/releases/download/v3.3.5/OpenCreator-3.3.5-win-x64.exe) |

## KrillinAI Server

| Platform | Server Binary |
| --- | --- |
| macOS Apple Silicon | [KrillinAI-Server-3.3.5-mac-arm64.tar.gz](https://github.com/krillinai/OpenCrea
```
</details>

---
### 📦 [Hao0321/Editkin](https://github.com/Hao0321/Editkin)
`⭐ Stars: 1,264` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.34.3](https://github.com/Hao0321/Editkin/releases/tag/v0.34.3) (2026-12-05)`

> **简介**：Editkin 的社区资源，这是一款本地优先的视频编辑器，具有可编辑的时间线和结构化的 AI 命令

**💡 核心亮点更新 (中文)**：
- **Windows**：下載 `Editkin_0.34.3_windows_x64-setup.exe` 執行。沒有數位簽章，SmartScreen 出現時點「其他資訊」→「仍要執行」。已裝 0.34.2、0.34.1、0.34.0、0.33.0、0.32.0、0.31.0、0.30.0 或 0.17.0 的人直接執行新安裝檔，設定、AI 旁白和語音辨識模型都會保留。
- **從 0.34.2、0.34.1、0.34.0 或 0.33.0 在 Editkin 裡更新**：設定 › 更新 →「現在更新」，Editkin 會自己從 GitHub 下載這版、核對 SHA-256，不經過瀏覽器。這版放上 GitHub 之後才看得到這個更新，所以這一步在發佈前沒辦法實際按過；遇到問題就直接下載上面的安裝檔。
- **macOS**（需要 macOS 12.5 以上，Intel 與 Apple 晶片通用）：下載 `Editkin_0.34.3_universal.dmg`，把 Editkin 拖到「應用程式」再打開。還沒有 Apple 公證，第一次會被擋：

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**Editkin 0.34.3（Windows x64／macOS，未簽章）**

重點：從「挑一個樣子」選好再開剪，不會再一開始就失敗

- **Windows**：下載 `Editkin_0.34.3_windows_x64-setup.exe` 執行。沒有數位簽章，SmartScreen 出現時點「其他資訊」→「仍要執行」。已裝 0.34.2、0.34.1、0.34.0、0.33.0、0.32.0、0.31.0、0.30.0 或 0.17.0 的人直接執行新安裝檔，設定、AI 旁白和語音辨識模型都會保留。
- **從 0.34.2、0.34.1、0.34.0 或 0.33.0 在 Editkin 裡更新**：設定 › 更新 →「現在更新」，Editkin 會自己從 GitHub 下載這版、核對 SHA-256，不經過瀏覽器。這版放上 GitHub 之後才看得到這個更新，所以這一步在發佈前沒辦法實際按過；遇到問題就直接下載上面的安裝檔。
- **macOS**（需要 macOS 12.5 以上，Intel 與 Apple 晶片通用）：下載 `Editkin_0.34.3_universal.dmg`，把 Editkin 拖到「應用程式」再打開。還沒有 Apple 公證，第一次會被擋：
  - **macOS 15 Sequoia 以後**：跳出「未打開「Editkin」」時按「完成」→ 打開「系統設定 → 隱私權與安全性」，捲到最下面按「強制打開」→ 輸入密碼 → 再開一次 Editkin，選「強制打開」。
  - macOS 12～14：在「應用程式」裡對 Editkin 按右鍵 →「打開」。
  - 還是打不開，或顯示「已損毀」：照附件 `MAC_INSTALL.md` 第 4 節（有圖、五種語言）。請不要關掉整台 Mac 的 Gatekeeper。
- 安裝時如果 Editkin、Claude Code 或 Codex 還開著，安裝程式會說明是哪個程式占用，請你關掉再按「重試」。

**這版修了什麼**
- **從樣子圖庫開剪一定失敗**：0.34.0 起，在開始畫面或「自動剪輯」視窗「挑一個樣子」之後按開剪，每次都失敗，引擎根本沒有開始剪（問題報告裡的錯誤代碼是 ENGINE_TASK_MAKE_VIDEO_CORE_INPUT_INVALID）。原因是 App 把你選的主題和模板交給引擎時，電腦端的檢查還不認得這兩項，整個請求就被擋下。現在主題和模板會照常交給引擎，剪出來的片用的是你選的主題和模板。沒有挑樣子的剪法沒有改。

**之前從樣子圖庫開剪失敗的人**：請更新到這版，再按一次開剪。還是失敗的話，到「設定 › 回報問題」按「複製報告」，貼給我們（Discord 或 Line 都可以）。報告不含影片、專案內容和帳號名稱。

**已知限制**
- 開著「畫面編輯」調光暈時，偶爾要等約 3 秒畫面才更新（實測 p95 約 2.7 秒，0.33.0 約 0.35 秒）。不會再卡住不動，但比 0.33.0 慢，之後的版本會修。
- 其他功能、修正和已知限制都和 0.34.2、0.34.1、0.34.0 一樣，請看那幾版的發佈說明。

SHA-256
- Windows `Editkin_0.34.3_windows_x64-setup.exe`：`ae9721b1da8572b43046c1ba46f94191be6018dd9e3a5cc1c4c7384ebcca523a`
- macOS `Editkin_0.34.3_unive
```
</details>

---
### 📦 [AmyraxVPN-Main/Amyrax-Panel](https://github.com/AmyraxVPN-Main/Amyrax-Panel)
`⭐ Stars: 65` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.12.1](https://github.com/AmyraxVPN-Main/Amyrax-Panel/releases/tag/v1.12.1) (2026-11-30)`

> **简介**：多协议 VPN 面板，具有用户管理、流量配额、智能订阅和现代波斯语界面。

**💡 核心亮点更新 (中文)**：
- 自动检测 single-box 1.11 与 1.12+ 客户端并提供匹配的 DNS 和路由模式。
- 限制默认单盒配置文件大小，以防止大型节点列表上的移动 TUN 内存耗尽。
- 删除运营商中间件丢弃的 TCP Fast Open 标志，并排除不受支持的 Cloudflare HTTPUpgrade 预设。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Improved sing-box mobile/desktop connection reliability and Iran carrier compatibility.

- Detect sing-box 1.11 vs 1.12+ clients automatically and serve the matching DNS and routing schema.
- Cap default sing-box profile size to prevent mobile TUN memory exhaustion on large node lists.
- Remove TCP Fast Open flags dropped by carrier middleboxes and exclude unsupported Cloudflare HTTPUpgrade presets.
- Validated end-to-end auto-select traffic with both sing-box 1.11.15 and 1.12.9.
```
</details>

---
### 📦 [maitrungduc1410/NativeScreen](https://github.com/maitrungduc1410/NativeScreen)
`⭐ Stars: 43` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.13](https://github.com/maitrungduc1410/NativeScreen/releases/tag/v1.0.13) (2026-12-06)`

> **简介**：适用于 macOS 和 Windows 的免费开源屏幕录像机和演示视频编辑器。自动缩放、平滑光标、字幕和多轨时间轴。

**💡 核心亮点更新 (中文)**：
**完整变更日志**：https://github.com/maitrungduc1410/NativeScreen/compare/v1.0.12...v1.0.13

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**Full Changelog**: https://github.com/maitrungduc1410/NativeScreen/compare/v1.0.12...v1.0.13
```
</details>

---
### 📦 [getopenscreen/openscreen](https://github.com/getopenscreen/openscreen)
`⭐ Stars: 8,986` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) (2026-11-23)`

> **简介**：录制您的屏幕，发送演示。免费开源、GPU 加速、无水印、无需订阅。 Windows、macOS、Linux。积极维护。

**💡 核心亮点更新 (中文)**：
* 修复（linux）：通过 https://github.com/getopenscreen/openscreen/pull/1538 中的版本 1 ScreenCast 门户进行录制
* feat(timeline): 显示每个速度区域的输出持续时间 https://github.com/getopenscreen/openscreen/pull/1557
* 壮举（编辑器）：通过 https://github.com/getopenscreen/openscreen/pull/1389 将像素 X / Y / 宽度 / 高度字段添加到裁剪中

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
If OpenScreen saves you time, a star on the repo helps others find it.
## What's Changed
* fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
* feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
* feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
* docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
* fix(update): keep a per-user Windows install per user when an all-users one exists by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1566
* docs(testing): fix the update feed recipe and the Windows Help menu checks by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1567
* fix(recording): warn about macOS Presenter Overlay camera conflicts by @songoao25 in https://github.com/getopenscreen/openscreen/pull/1388
* fix: Notes restore, MCP camera choice, editor Save Diagnostics by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1570
* fix(release): push release refs with the PAT, not the checkout's token by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1560
* fix(hud): keep the Wayland HUD and camera preview in place by @EtienneLescot in https://github.com/getopenscre
```
</details>

---
### 📦 [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)
`⭐ Stars: 20,239` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.57.0](https://github.com/tangency-labs/solidcraft/releases/tag/v0.57.0) (2026-12-06)`

> **简介**：SolidCraft：一个用纯 Rust 构建的开源参数化 3D CAD 应用程序。通过 MCP 实现桌面、Web 和自动化。

**💡 核心亮点更新 (中文)**：
- **零件、装配体和工程图作为自己的文件。** 设计可以保留为一个**统一设计**（`.sc`，仍然是默认设置，保留所有内容），也可以是 **链接设计**：`.scprt` 文件中的零件、`.scasm` 文件中的装配体以及相互链接的 `.scdwg` 文件中的工程图。两者自由搭配，外延只是一个标签。 **文件 › 新零件**、**新装配体** 和 **新工程图文件** 开始一个； **另存为零件文件**将组件移动到其自己的“.scprt”中并将其链接到同一位置，而**拆分为零件文件**对设计顶部的每个组件执行此操作。绘图模板另存为“.scdwgt”（“.scdwg”模板仍然打开）。每种类型都可以通过文件管理器在 SolidCraft 中打开，并带有自己的图标。
- **3D 注释。** **检查 › 测量 › 添加注释**，或视图右键菜单中的 **在此处添加注释**，将注释固定到模型上的点。在其标注处输入；双击进行编辑，删除将其删除，每一项都是一个撤消步骤。
- **更快的圆角。** 编辑圆角或倒角会为其预览构建一次圆角，而“确定”则采用预览的圆角而不是再次构建它：在报告的样条曲线设计上，编辑圆角（预览，然后“确定”）需要 2.2 秒，而不是 0.56.0 中的 8.8 秒，而“确定”几乎是即时的（0.17 秒而不是 4.5 秒）。样条边缘上的倒圆及其之后的检查工作量较少（圆角速度快 7% 到 17%，检查速度快 16% 到 35%，相同实体），较早圆角上的圆角检查速度更快，轮缘圆角并排测量其导轨之后的实体检查，以及小圆角与大圆角相遇的拐角的构建速度大约快 30%。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
SolidCraft is open-source parametric 3D CAD in Rust: sketch, constrain, extrude, and change a
parameter to watch the timeline rebuild. [Documentation](https://docs.solidcraft.io/)
· [try it in the browser](https://solidcraft.io/app) ·
[contributing](https://github.com/bherbruck/solidcraft/blob/main/CONTRIBUTING.md) ·
[issues](https://github.com/bherbruck/solidcraft/issues). AI agents can model with it over MCP:
`solidcraft-cli mcp` ([how](https://docs.solidcraft.io/guide/mcp.html)).

**What's new** in SolidCraft 0.57.0 is listed below, and the
[roadmap detail](https://github.com/bherbruck/solidcraft/blob/main/docs/roadmap-detail.md#known-limitations) lists
the known limitations. Designs from every earlier version open in this one.

<details>
<summary>Download and installation, compatibility and migration</summary>

**New app ID.** The app ID is now `io.tangencylabs.solidcraft` (it was `ai.storyteller.solidcraft`): `flatpak update` offers to replace the old app, the
`.deb`, `.rpm` and AppImage remove the old menu entry, and settings stay. On macOS the bundle ID
changed too, so macOS asks once more for the permissions it had granted.

**Old names.** The zip container is the default save format. Want plain JSON? Use
**File ▸ Save As JSON…** or `--save design.json`. Designs saved by earlier versions, including
`.solvecraft` files, still open; the `solvecraft-cli` command, `SOLVECRAFT_*` variables and the
`.solvecraft` file association are gone. Details:
[compatibility notes](http
```
</details>

---
### 📦 [Chisiki1/muse-agent-operations-kit](https://github.com/Chisiki1/muse-agent-operations-kit)
`⭐ Stars: 293` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.0.0](https://github.com/Chisiki1/muse-agent-operations-kit/releases/tag/v2.0.0) (2026-12-05)`

> **简介**：用于个人 AI 代理操作 (Muse) 的采用套件，以及两个通用技能文档 - 缺陷发现以及缺陷修复和验证循环。仅提供日语和英语的设计和程序。

**💡 核心亮点更新 (中文)**：
- 自己改善システムの全面見直し（両方向の監査）を行い、公開側の記述を処分後の実態へ一致させた。判定は「定期の場で回る」書き方を改め、資産に触れた作業の場で即時に行い、週次・月次は期限超過の棚卸し（漏れ検出）と強制トリアージに限る形へ統一
- 台帳の役割分担を明記した。台帳は複数とし、登録と状態の正本／判定と予定日の正本を分け、同じ内容を相互に転記しない。採用のように状態管理の正本が移った台帳は、履歴として凍結する形を明記
- 効果測定に分類（測定中／機会待ち／方法の記述なし）を導入し、未測定分を分類して管理する形へ変更。実行記録は保持期間のある仕組みではなく永続する記録面に残し、「記録がない」ことと「実行されていない」ことを別の所見として分ける原則を追加

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Version 2.0 — 2026-12-05

- 自己改善システムの全面見直し（両方向の監査）を行い、公開側の記述を処分後の実態へ一致させた。判定は「定期の場で回る」書き方を改め、資産に触れた作業の場で即時に行い、週次・月次は期限超過の棚卸し（漏れ検出）と強制トリアージに限る形へ統一
- 台帳の役割分担を明記した。台帳は複数とし、登録と状態の正本／判定と予定日の正本を分け、同じ内容を相互に転記しない。採用のように状態管理の正本が移った台帳は、履歴として凍結する形を明記
- 効果測定に分類（測定中／機会待ち／方法の記述なし）を導入し、未測定分を分類して管理する形へ変更。実行記録は保持期間のある仕組みではなく永続する記録面に残し、「記録がない」ことと「実行されていない」ことを別の所見として分ける原則を追加
- 死活の判定は対象の実体側の証跡で行い、取得できない場合は「測れていない」と明示する形へ変更
- 宣言台帳を新設した。会話で述べた対策・決定・教訓は、発生時点で台帳の行として持ち、実ファイルへの書き込みと読み戻し確認でだけ「閉じた」になる
- 指摘の受け付け台帳を新設した。本人の指摘・訂正を受けた時点で台帳の項目として記録し、処分（事例としての登録／恒常指示・スキル・仕様への反映／その場の修正のみで閉じる理由）が付くまで開いたままにする。処分には、作った判断点の名前・その発火点・次に測る機会の3点を必須とする
- 変更・終了の場での処分（退役・移行・記録面の処分までを、その変更の完了条件に含める）を追加し、定義や記録だけを残置しない形にした
- 発見の導出を、前提の機械抽出と固定文法の問い生成へ転換した。枠・観点は優先づけの索引へ位置づけ直し、完全性は前提の総数・処分済み数・未処分の一覧で数える
- 監督の照合項目（共有資源への負荷の一報、節目での次段準備の点検、閉鎖の受付照合、行単位の帰属を命じないこと、外部調査の並行発射、開始証跡が戻るまで開始と報告しないこと）を新設
- 評価の計器を目的関数の2軸（直った対象そのもの／そこまでの時間）へ一本化し、失敗のたびに文章を足す代謝を止める形にした。外部報告の中継の規律（照合が完了するまでは観測事実と「分類は照合中」までしか言い切らない）を追加
- 不具合系スキル文書を更新した。「不具合発見」には不具合の定義ゲート（機構として根本原因が実コードとオフライン再現で確定し、修正方針が決まったものだけを不具合として登録し、未特定は特定待ちへ分離する）と前提ベースの導出を、「不具合修正と検証のループ」には4工程の棲み分けの統合定義と移行点の照合、未裁定の失敗の扱い（証跡つき仮分類で継続し、裁定は節目に集約する）を追加
- READMEに英語の入口（English summary）を設けた
```
</details>

---
### 📦 [scenario-labs/skills](https://github.com/scenario-labs/skills)
`⭐ Stars: 4,870` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [skills-v0.63.1](https://github.com/scenario-labs/skills/releases/tag/skills-v0.63.1) (2026-12-06)`

> **简介**：从任何 AI 代理处获取可立即投入生产的图像、视频、音频和 3D：通过场景 MCP 以及驱动 Blender、Maya、ZBrush、Unreal 和 Unity 的专家团队，选择正确的模型、购买前定价并保持角色和品牌一致的技能。

**💡 核心亮点更新 (中文)**：
* **scenario-gemini-omni:** 通往 Gemini Omni 1.2 成员的路线 ([#466](https://github.com/scenario-labs/skills/issues/466)) ([8260ff5](https://github.com/scenario-labs/skills/commit/8260ff5b4ff75269221797ceec9a61013d3fdbb0))
* **scenario-kinetic-film：** 缩小三个渲染指导差距 ([#490](https://github.com/scenario-labs/skills/issues/490)) ([0df5fd9](https://github.com/scenario-labs/skills/commit/0df5fd933c0abb67bf9b89c98d68d5d4fdfd50bf))
* **scenario-kinetic-music-video:** 在 linux 锁中取消拉动 av 18.1.0 ([#469](https://github.com/scenario-labs/skills/issues/469)) ([b1354d7](https://github.com/scenario-labs/skills/commit/b1354d7893b63bc0667f6b4bcae0f0ee1eaac99d))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [0.63.1](https://github.com/scenario-labs/skills/compare/skills-v0.63.0...skills-v0.63.1) (2026-12-06)


### Bug Fixes

* **scenario-gemini-omni:** route to Gemini Omni 1.2 members ([#466](https://github.com/scenario-labs/skills/issues/466)) ([8260ff5](https://github.com/scenario-labs/skills/commit/8260ff5b4ff75269221797ceec9a61013d3fdbb0))
* **scenario-kinetic-film:** close three render guidance gaps ([#490](https://github.com/scenario-labs/skills/issues/490)) ([0df5fd9](https://github.com/scenario-labs/skills/commit/0df5fd933c0abb67bf9b89c98d68d5d4fdfd50bf))
* **scenario-kinetic-music-video:** unpin yanked av 18.1.0 in the linux lock ([#469](https://github.com/scenario-labs/skills/issues/469)) ([b1354d7](https://github.com/scenario-labs/skills/commit/b1354d7893b63bc0667f6b4bcae0f0ee1eaac99d))
* **scenario-text-overlay:** support Arabic RTL shaping and bidi layout ([#501](https://github.com/scenario-labs/skills/issues/501)) ([276ccda](https://github.com/scenario-labs/skills/commit/276ccda5d2fd738a0640c0751cdcb19312d65a6a))
* **scenario-video-editing:** drop the retired Wan reframe member ([9caf879](https://github.com/scenario-labs/skills/commit/9caf879176ee3ceb14cf43e12a49adb761d03efe))
* **scenario-wan:** route to Wan 3.0 and skip deprecated members ([#465](https://github.com/scenario-labs/skills/issues/465)) ([9caf879](https://github.com/scenario-labs/skills/commit/9caf879176ee3ceb14cf43e12a49adb761d03efe))
* **scenario-workflows:** read the prompt cap from the model sc
```
</details>

---
### 📦 [tailscale/tailcat](https://github.com/tailscale/tailcat)
`⭐ Stars: 12,214` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) (2026-11-23)`

> **简介**：类似于 netcat，但通过 Tailscale 的数据平面，没有 Tailscale 的控制平面

**💡 核心亮点更新 (中文)**：
- `tailcatserve` 采用诸如 `5555:10.2.200.213:5555` 之类的端口映射将服务端口代理到服务器网络上的主机，或将 `8080:80` 代理到本地主机上的不同端口，而不是始终使用本地主机上的相同端口。这会暴露一个 LAN 服务，而不会像“退出节点”那样暴露整个网络。目标可以是由系统解析器解析的主机名，例如“5555:android.lan:5555”。 ([#128](https://github.com/tailscale/tailcat/pull/128); [#132](https://github.com/tailscale/tailcat/pull/132) 中的主机名 [](https://github.com/breken-ai))
- `tailcatserve` 可以代理到本地 Unix 域套接字。以“/”或“unix:”开头的服务参数命名套接字；单独给出，如 `tailcatserve /run/git-annex/socket` 中，它需要连接到每个未提供服务的端口，因此客户端不需要端口号，并且作为映射目标，如 `8022:/run/app.sock` 中，它只需要该端口。如果套接字不存在，服务器将拒绝启动。 （[#93]（https://github.com/tailscale/tailcat/issues/93），由[]（https://github.com/matrss）请求；[#104]（https://github.com/tailscale/tailcat/pull/104）由[]（https://github.com/atirna）请求）
- `tailcatserve --log` 将访问日志写入 stderr：当客户端被 `--allow` 允许或拒绝时的行，以及当其每个 TCP 连接或 UDP 流打开和关闭时的行，以及客户端的公钥、到达的端口和服务或退出节点目的地，以及路径是直接还是通过 DERP。它与“--verbose”分开。 （[#39]（https://github.com/tailscale/tailcat/issues/39）；[#99]（https://github.com/tailscale/tailcat/pull/99）由[]（https://github.com/sksingh2005），UDP在[#196]（https://github.com/tailscale/tailcat/pull/196）；也感谢[](https://github.com/avionicharshit-byte) 和 [](https://github.com/SriVishnu230707) 用于 [#127](https://github.com/tailscale/tailcat/pull/127) 和 [#137](https://github.com/tailscale/tailcat/pull/137))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Release notes

### Breaking Go API change

- `Server.AllowedClients` and `Server.AddAllowedClient` are replaced by the `Server.AllowClient` hook, a `func(key.NodePublic) bool` asked about each client as it connects, so a program embedding tailcat can decide at runtime, for example from a database, instead of listing every key up front. A nil hook allows all clients. The hook runs without any server lock held, so it may block and may call other `Server` methods. For a list of keys, the new `KeySet` type's `Contains` method is a ready-made hook: `s.AllowClient = allow.Contains`. The new `Server.DisconnectClient` drops a connected client; it does not reset the client's connections, which stall instead. The `--allow` flag is unchanged. ([#134](https://github.com/tailscale/tailcat/pull/134); see also [#119](https://github.com/tailscale/tailcat/issues/119) and [#120](https://github.com/tailscale/tailcat/pull/120) by [@jormenjanssen](https://github.com/jormenjanssen), and [#124](https://github.com/tailscale/tailcat/issues/124) and [#125](https://github.com/tailscale/tailcat/pull/125) by [@ybaelli](https://github.com/ybaelli))

### New features

- `tailcat serve` takes port mappings like `5555:10.2.200.213:5555` to proxy a served port to a host on the server's network, or `8080:80` to a different port on localhost, instead of always the same port on localhost. This exposes one LAN service without the whole network that `exit-node` would. Targets may be hostnames, such as `
```
</details>

---
### 📦 [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go)
`⭐ Stars: 2,860` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.15](https://github.com/Nwflower/Reims-Go/releases/tag/v0.2.15) (2026-12-05)`

> **简介**：Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速的 macOS 虚拟机

**💡 核心亮点更新 (中文)**：
- `reims-go-v0.2.15-windows-amd64.exe`：单文件，免安装。双击打开界面，带子命令即在终端运行（如 `reims-go vm list`）；
- `reims-go-v0.2.15-windows-amd64.zip`：较小的下载，解压后得到相同的 EXE。
- `SHA256SUMS.txt` 包含 EXE 和 ZIP 的 SHA256。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
[中文](#cn-v0.2.15) | [English](#en-v0.2.15)

### 下载

- `reims-go-v0.2.15-windows-amd64.exe`：单文件，免安装。双击打开界面，带子命令即在终端运行（如 `reims-go vm list`）；
- `reims-go-v0.2.15-windows-amd64.zip`：较小的下载，解压后得到相同的 EXE。
- `SHA256SUMS.txt` 包含 EXE 和 ZIP 的 SHA256。

首次安装与使用说明见官网的 [快速开始](https://reims.dev/docs/quick-start)。

<h3 id="cn-v0.2.15">问题修复</h3>

- 插件退出或长时间不再调用后，宿主替它抬起按住的输入时若释放失败会自动重试，不再让修饰键一直卡在客体里。释放期间插件新按下的键不会被误抬起，也不会从宿主记录中丢失。 — [@Nwflower](https://github.com/Nwflower)
- 主运行时发布仓库无法访问时，自动从 `Nwflower/Reims-Go` 检查可用运行时。 — [@Nwflower](https://github.com/Nwflower)

<h3 id="en-v0.2.15">Bug Fixes</h3>

- When the host lifts input a plugin left held and that release fails, it now retries instead of leaving a modifier stuck in the guest. A key the plugin pressed while a release was in flight is no longer lifted by mistake or dropped from the host's record. — [@Nwflower](https://github.com/Nwflower)
- Check `Nwflower/Reims-Go` for available runtimes when the primary runtime release repository is unavailable. — [@Nwflower](https://github.com/Nwflower)

### 已知限制

- 没有代码签名，第一次运行时 Windows SmartScreen 会拦截，需要点「更多信息」→「仍要运行」。

### 许可证

Reims-Go 自身代码采用 Apache-2.0 许可证。运行时组件按各自的 GPL/LGPL 许可证分发，对应源码与许可证文本随运行时 Release 一起提供。

本应用不包含、也不分发任何 Apple 系统文件；macOS 安装包由你的电脑直接从 Apple 服务器下载。macOS 的软件许可只允许在 Apple 硬件上运行 macOS 虚拟机，使用前请自行确认合规。

完整更新日志见 [CHANGELOG.md](https://github.com/Nwflower/Reims-Go/blob/main/CHANGELOG.md) · 完整提交对比：[v0.2.14...v0.2.15](https://github.com/Nwflower/Reims-Go/compare/v0.2.14...v0.2.15)。
```
</details>

---
### 📦 [zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop)
`⭐ Stars: 2,325` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.8.0](https://github.com/zheznanohana/nekodrop/releases/tag/v2.8.0) (2026-12-07)`

> **简介**：用笔记本自带无线网卡在 Windows 上原生收发 AirDrop（Intel、Realtek RTL8852CE、MediaTek MT7902），Wi-Fi 照常上网，无需 USB 网卡、虚拟机或 Mac ｜ AirDrop on Windows with your laptop's built-in Wi-Fi card (Intel, Realtek RTL8852CE, MediaTek MT7902) — no dongle, no VM, no Mac

**💡 核心亮点更新 (中文)**：
- **新增四项权限**：蓝牙、Wi-Fi（查看和切换网络）、连接这台电脑上的其他程序、读取剪贴板文字。蓝牙和 nekodrop 自带的协议用的是同一类能力：扫描和广播、GATT 连接读写、GATT 服务端、RFCOMM 收发。安装前照常逐项列出。 / **Four more permissions**: Bluetooth, Wi-Fi (see and switch networks), connecting to other programs on this PC, and reading clipboard text. Bluetooth covers what nekodrop's own protocols use: scans and advertisements, GATT as client and server, and RFCOMM. Each permission is listed before you install, as before.
- **装好以后也能逐项关掉**：*设置 → 插件* 里，每个第三方模块下面有一张权限卡片，互联网、蓝牙、Wi-Fi、通知、打开链接和剪贴板都可以单独开关。 / **Turn them off later**: in *Settings → Plugins* each third-party module has a card with switches for the internet, Bluetooth, Wi-Fi, notifications, web links and the clipboard.
- **修复模块读不到你要发送的文件**：模块以前打不开桌面、下载等位置的文件。现在只对正在发送的文件开放只读权限，发送结束就收回。 / **Modules can read the files you send**: they could not open files on the desktop, in Downloads and so on. Each file being sent is now opened to the module, read only, until the send ends.

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
> [!WARNING]
> **免责声明 / Disclaimer**
> 安装和使用 nekodrop 涉及替换或接管无线网卡驱动及系统网络组件，存在导致 Wi-Fi 异常、驱动冲突或其他系统问题的风险。**强烈建议在安装或升级前先创建 Windows 系统还原点**（开始菜单搜索「创建还原点」→ 为系统盘启用保护 → 点击「创建」），并妥善备份重要数据。本软件按「现状」提供，不作任何明示或暗示担保，因安装或使用本软件产生的风险及损失需自行承担。
>
> Installing or using nekodrop replaces or takes over your Wi-Fi card driver and system networking components, which carries a risk of Wi-Fi issues, driver conflicts, or other system problems. **It is strongly recommended to create a Windows System Restore Point before installing or upgrading** (Start menu → "Create a restore point" → enable protection for your system drive → "Create") and back up important data. This software is provided "as is", without warranty of any kind; you use it at your own risk.

> 新的稳定版，替代 `v2.7.6`，包含 `v2.7.7`–`v2.7.13` 的全部改动，主要内容列在下面，细节见 [CHANGELOG.md](https://github.com/zheznanohana/nekodrop/blob/main/CHANGELOG.md)。/ New **Stable**, superseding `v2.7.6`, with everything from `v2.7.7`–`v2.7.13`. The main changes are below; details are in CHANGELOG.md.

**第三方模块能做的事更多，由你决定 / Third-party modules can do more, and you decide**
- **新增四项权限**：蓝牙、Wi-Fi（查看和切换网络）、连接这台电脑上的其他程序、读取剪贴板文字。蓝牙和 nekodrop 自带的协议用的是同一类能力：扫描和广播、GATT 连接读写、GATT 服务端、RFCOMM 收发。安装前照常逐项列出。 / **Four more permissions**: Bluetooth, Wi-Fi (see and switch networks), connecting to other programs on this PC, and reading clipboard text. Bluetooth covers what nekodrop's own protocols use: scans and advertisements, GATT as client and server, and RFCOMM. Each permission is list
```
</details>

---
### 📦 [google/agentmesh](https://github.com/google/agentmesh)
`⭐ Stars: 1,895` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.0](https://github.com/google/agentmesh/releases/tag/v0.3.0) (2026-11-27)`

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
`⭐ Stars: 420` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.3.0](https://github.com/Haruhi764/OmniCAD-Skill/releases/tag/v1.3.0) (2026-12-02)`

> **简介**：针对可编辑 DXF、AutoCAD DWG 和 PDF 的证据驱动 2D CAD 绘图和质量检查

**💡 核心亮点更新 (中文)**：
- OmniGB 提供五类制图配置，OQA 可检查尺寸链、标注、图框和已声明的工艺连接。项目仍需人工确认适用条款、工程参数和专业签认。
- 尺寸与引线排布能检查填充区、孔洞和延伸线冲突，保留实际尺寸和见证点。已归档的密集尺寸样本中，尺寸线冲突从 8 处降至 0，9 个实测值保持一致。
- 支持毫米、厘米、米、英寸和英尺五种模型单位，支持 HATCH、MULTILEADER、ELLIPSE 和 SPLINE 等可编辑图元。可从支持的矢量 PDF 提取图形和文字并进行对照。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 工程可靠性与智能标注升级

- OmniGB 提供五类制图配置，OQA 可检查尺寸链、标注、图框和已声明的工艺连接。项目仍需人工确认适用条款、工程参数和专业签认。
- 尺寸与引线排布能检查填充区、孔洞和延伸线冲突，保留实际尺寸和见证点。已归档的密集尺寸样本中，尺寸线冲突从 8 处降至 0，9 个实测值保持一致。
- 支持毫米、厘米、米、英寸和英尺五种模型单位，支持 HATCH、MULTILEADER、ELLIPSE 和 SPLINE 等可编辑图元。可从支持的矢量 PDF 提取图形和文字并进行对照。
- AutoCAD 2023 使用一张包含 2,059 个模型实体的既有办公图，验证 DWG 保存重开、八类实体可逆编辑抽验、DXF 回读及 A1 重打。该样本的工程单位与固定出图比例仍待项目核实。
- 本次更新涉及历史反馈 #2–#7。AutoCAD 2024/2027 和多版本同机仍待相关环境复测。LT 交换流程为实验性，原生 COM 限 Windows 完整版 AutoCAD。macOS 离线和第三方 Agent 尚未实机联调。复杂 PDF 的裁剪、透明及可选内容存在限制。

下载安装 ZIP 或独立 Wheel，用随附 `SHA256SUMS.txt` 核对文件。在独立 Python 3.10+ 环境安装，运行 `python -m omnicad doctor --workspace .` 检查环境。保留旧版本环境及 Skill 路径以便回滚。[安装及兼容性](https://github.com/Haruhi764/OmniCAD-Skill/blob/v1.3.0/references/drafting-v13.md)

## Engineering Reliability & Intelligent Dimensioning Update

- Five OmniGB drafting profiles bring dimension-chain, annotation, sheet and declared process-link checks into OQA. Standard applicability, engineering inputs and professional sign-off remain project review items.
- Dimension and leader layout checks filled hatch areas, openings and extension-line conflicts while preserving measurements and witnesses. In a recorded dense-dimension fixture, eight dimension-line conflicts dropped to zero and all nine measurements were preserved.
- Draft in millimetres, centimetres, metres, inches or feet with editable entities including HATCH, MULTILEADER, ELLIPSE and SPLINE. Extract and compare vector paths and text from supported PDFs.
- Full AutoCAD 2023 verified r
```
</details>

---
### 📦 [jub0t/Concat](https://github.com/jub0t/Concat)
`⭐ Stars: 25,154` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.13](https://github.com/jub0t/Concat/releases/tag/v0.2.13) (2026-11-27)`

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
`⭐ Stars: 95,708` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.9.8](https://github.com/Egonex-AI/Understand-Anything/releases/tag/v2.9.8) (2026-11-15)`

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
`⭐ Stars: 841` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.9](https://github.com/SAOS-3624/dsh-see-now/releases/tag/v0.2.9) (2026-11-25)`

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
`⭐ Stars: 5,688` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.91.0](https://github.com/bowenliang123/dsh-context/releases/tag/v0.91.0) (2026-12-05)`

> **简介**：DeepSeek Harness officially recommended - a context insight plugin, for context composition, evolution and Multi-Agent collaboration. DeepSeek Harness官方推荐的上下文洞察插件，透视上下文组成与演进，以及多Agent 协作与通讯。

**💡 核心亮点更新 (中文)**：
- **会话面板工具提示，围绕步骤重建**
- 将鼠标悬停在上下文卡中的条形现在会在面板旁边浮动一张紧凑的卡，而不是覆盖图表；它停留在视口内并且不再移动该行。
- 每张卡牌都以本地化的回合和步骤（例如，“第 2 轮·第 3 步”）、步骤的标记增量以及每个类别的细分开头。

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

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c95fcba2-6f8e-4aa3-9dff-c659deba38e9" />


### Features

- **Session panel tooltips, rebuilt around the step**
  - Hovering a bar in the Context card now floats a compact card beside the panel instead of covering the chart; it stays inside the viewport and no longer moves the row.
  - Each card leads with the localized turn and step (for example, `第 2 轮 · 第 3 步`), the step's token delta, and the per-category breakdown.
  - It previews what the step actually carried: the turn-opening user message (only on its first step), up to three tool or skill inputs with their tags and short text, and the assistant reply — with a skeleton while the brief loads and `+N` for hidden inputs.
  - Row heights are steady, so moving between steps does not make the card jump.

- **The Context card reads its recent window**
  - The Session panel's increment chart keeps the latest 20 steps while the full timeline stays in the Context tab, so opening a long session no longer folds its complete history for the card.
  - Increment bars now also render
```
</details>

---
### 📦 [microsoft/markitdown](https://github.com/microsoft/markitdown)
`⭐ Stars: 200,172` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.10](https://github.com/microsoft/markitdown/releases/tag/v0.1.10) (2026-12-03)`

> **简介**：用于将文件和 Office 文档转换为 Markdown 的 Python 工具。

**💡 核心亮点更新 (中文)**：
* feat(doc-intel)：通过 https://github.com/microsoft/markitdown/pull/1913 公开模型、功能、查询字段和结构化输出
* 在 https://github.com/microsoft/markitdown/pull/2845 中的自述文件中阐明托管服务要求
* 在 https://github.com/microsoft/markitdown/pull/2846 中显式设置默认 SpeechRecognition 端点

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* feat(doc-intel): expose models, features, query fields, and structured output by @chienyuanchang in https://github.com/microsoft/markitdown/pull/1913
* Clarify hosted service requirements in README by @afourney in https://github.com/microsoft/markitdown/pull/2845
* Explicitly set default SpeechRecognition endpoint by @afourney in https://github.com/microsoft/markitdown/pull/2846
* fix: match ExifTool directories case-insensitively on Windows by @Yasser-Ameur in https://github.com/microsoft/markitdown/pull/2837
* Add configurable archive expansion limits by @afourney in https://github.com/microsoft/markitdown/pull/2947
* Add configurable OCR image and PDF rendering limits by @afourney in https://github.com/microsoft/markitdown/pull/2948
* Cleanup and consolidate tests. by @afourney in https://github.com/microsoft/markitdown/pull/2950
* Add configurable resource limits to PDF conversion by @afourney in https://github.com/microsoft/markitdown/pull/2951
* Update the CU dep to >= 1.2.0b3 for YAML frontmatter by @afourney in https://github.com/microsoft/markitdown/pull/2957

## New Contributors
* @Yasser-Ameur made their first contribution in https://github.com/microsoft/markitdown/pull/2837

**Full Changelog**: https://github.com/microsoft/markitdown/compare/v0.1.9...v0.1.10
```
</details>

---
### 📦 [tt-a1i/archify](https://github.com/tt-a1i/archify)
`⭐ Stars: 104,778` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.3.5](https://github.com/tt-a1i/archify/releases/tag/v3.3.5) (2026-12-06)`

> **简介**：将任何想法、计划或代码库转化为交互式图表或一页答案：10 种图表类型、架构诊断、故事视频和 PR 演练。克劳德代码、法典、光标等的特工技能。

**💡 核心亮点更新 (中文)**：
* 发布：通过 https://github.com/tt-a1i/archify/pull/1551 发布 v3.3.4 稳定更新清单
* feat(seo)：添加经过源验证的开源代理技能选择器来比较 https://github.com/tt-a1i/archify/pull/1582 中的页面
* feat(seo)：添加经过源验证的开源代理技能选择器来比较 https://github.com/tt-a1i/archify/pull/1583 中的页面

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* release: publish v3.3.4 stable update manifest by @tt-a1i in https://github.com/tt-a1i/archify/pull/1551
* chore: sync dev with main and start v3.3.5-dev.1 cycle by @tt-a1i in https://github.com/tt-a1i/archify/pull/1552
* feat(seo): add source-verified open-source agent-skill chooser to compare pages by @tt-a1i in https://github.com/tt-a1i/archify/pull/1582
* feat(seo): add source-verified open-source agent-skill chooser to compare pages by @tt-a1i in https://github.com/tt-a1i/archify/pull/1583
* feat(website): search contributor cards by name and link them from the homepage by @tt-a1i in https://github.com/tt-a1i/archify/pull/1584
* feat(website): search contributor cards by name and link them from the homepage (main) by @tt-a1i in https://github.com/tt-a1i/archify/pull/1585
* feat(website): add a Contributors nav section and make the author card searchable by @tt-a1i in https://github.com/tt-a1i/archify/pull/1586
* feat(website): add a Contributors nav section and make the author card searchable (main) by @tt-a1i in https://github.com/tt-a1i/archify/pull/1587
* feat(renderers,explainer,code-analysis): planarize 10-family layouts, verify one-turn repairs, and support shadow DOM export by @tt-a1i in https://github.com/tt-a1i/archify/pull/1588
* feat(skill): poll the update manifest from archify.si (main) by @tt-a1i in https://github.com/tt-a1i/archify/pull/1590
* feat(skill): poll the update manifest from archify.si by @tt-a1i in https://github.com/tt-a1i/
```
</details>

---
### 📦 [nexu-io/open-design](https://github.com/nexu-io/open-design)
`⭐ Stars: 111,365` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [open-design-v0.27.3](https://github.com/nexu-io/open-design/releases/tag/open-design-v0.27.3) (2026-12-02)`

> **简介**：第一个协作式人工智能设计代理工作区。本地优先和开源。与您的团队和 AI 代理一起创建动作、原型、网站、应用程序、仪表板、演示文稿、图像和视频。在一个工作区中共享工作、交换反馈并进行迭代。

**💡 核心亮点更新 (中文)**：
- **选择器中有更多云图像模型。** 图像选择器显示所有九种受支持的云图像模型，包括 Seedream 5.5、Seedream 5.0 Flash 和 GPT Image 2.6 Flare 和 Sunburst。当您按名称请求模型时，代理还会查找工作区的云目录。 [#9593](https://github.com/nexu-io/open-design/pull/9593) · [#9645](https://github.com/nexu-io/open-design/pull/9645)
- **更多云视频选择和更清晰的持续时间限制。** Seedance 2.5、Seedance 2.5 Flash 和 Wan 2.7 在可用于您的工作区时出现在云目录中。提交请求之前，开放设计会检查所选模型的支持持续时间。 [#9572](https://github.com/nexu-io/open-design/pull/9572) · [#9669](https://github.com/nexu-io/open-design/pull/9669)
- **从 GitHub 复制动议摘要。** 浏览英文和中文动议库中的 40 条参考资料，然后复制一份动议摘要，为代理提供一个起点。 [#9465](https://github.com/nexu-io/open-design/pull/9465)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### 🌟 Codename: *More Cloud Models, Smoother Desktop*

Open Design 0.27.3 expands the Cloud image and video catalog, restores previews in the design library, and addresses desktop issues when signing in or quitting.

## 🔥 Highlights

- **More Cloud image models in the picker.** The image picker shows all nine supported Cloud image models, including Seedream 5.5, Seedream 5.0 Flash, and GPT Image 2.6 Flare and Sunburst. The Agent also looks up the workspace's Cloud catalog when you request a model by name. [#9593](https://github.com/nexu-io/open-design/pull/9593) · [#9645](https://github.com/nexu-io/open-design/pull/9645)
- **More Cloud video choices and clearer duration limits.** Seedance 2.5, Seedance 2.5 Flash, and Wan 2.7 appear in the Cloud catalog when available to your workspace. Open Design checks the selected model's supported duration before submitting the request. [#9572](https://github.com/nexu-io/open-design/pull/9572) · [#9669](https://github.com/nexu-io/open-design/pull/9669)
- **Copy a Motion brief from GitHub.** Browse 40 references in the English and Chinese Motion galleries, then copy a brief to give the Agent a starting point. [#9465](https://github.com/nexu-io/open-design/pull/9465)

## 🐛 Fixed

- **Live Artifact and design-system previews.** The bundled Live Artifact sample opens again, and the Visualize tab scrolls so you can see the full design kit. [#9530](https://github.com/nexu-io/open-design/pull/9530) · [#8397](https://github.com/nexu-io/open-desig
```
</details>

---
### 📦 [Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo)
`⭐ Stars: 6,960` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.2.4](https://github.com/Likely7/Veyra-NRVideo/releases/tag/v2.2.4) (2026-12-05)`

> **简介**：通过 DLSS 5 将 PS5 GTA6 提升至 120FPS。先进的 Windows 视频播放器和捕捉增强工具，具有视频、图像和捕捉卡源的实时预览功能。结合 AI 驱动的超分辨率、DLSS5 图像增强和帧生成，提供下一代视觉体验。

**💡 核心亮点更新 (中文)**：
- **NVIDIA 显卡 / NVIDIA GPUs**：`Veyra-2.2.4-NVIDIA-win64-setup.exe`（安装版）或 `Veyra-2.2.4-NVIDIA-win64-portable.zip`（便携版）
- **AMD 显卡 / AMD GPUs**：`Veyra-2.2.4-AMD-win64-setup.exe`（安装版）或 `Veyra-2.2.4-AMD-win64-portable.zip`（便携版）
- **在线更新 / In-app portable update**：2.2.2 / 2.2.3 正式便携版可在「设置 → 关于 → 检查更新」校验 `Veyra-portable-update-v1.json` 的 Ed25519 签名并直接升级；安装版退出旧版后覆盖安装即可保留配置。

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

**Veyra 2.2.4** 重点重构固定刷新补帧送显节奏与真实上屏监控、统一 NVIDIA / AMD 性能优先 VFG（DirectML + HLSL）、修复性能充足时的假性调度降档，并集成 PS5 / Xbox 串流与手柄增强、GameSub 音频指纹字幕、Dolby Vision / HDR、Intel Arc FSR4、AMD NR 改进与 10 语完整本地化。

**Veyra 2.2.4** rebuilds fixed-refresh frame-generation pacing and true DXGI scanout telemetry, unifies NVIDIA and AMD under the default-on DirectML + HLSL Performance Optimized VFG backend, eliminates false frame-generation downgrade traps, and brings PS5/Xbox streaming and controller upgrades, GameSub audio-fingerprint subtitles, Dolby Vision/HDR improvements, Intel Arc FSR4, AMD NR upgrades, and 10-language localization.

## 下载与升级 / Download & upgrade

- **NVIDIA 显卡 / NVIDI
```
</details>

---
### 📦 [open-webui/open-webui](https://github.com/open-webui/open-webui)
`⭐ Stars: 160,416` &nbsp;|&nbsp; `💻 语言: Svelte` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.13.5](https://github.com/open-webui/open-webui/releases/tag/v0.13.5) (2026-11-25)`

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
`⭐ Stars: 4,848` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.4.0](https://github.com/NVIDIA/SkillEvaluator/releases/tag/v1.4.0) (2026-12-02)`

> **简介**：用于评估 AI 代理技能和插件的多层框架，包括质量门、安全扫描、线束兼容性检查、语义重叠检测、综合评估数据集生成以及衡量技能如何影响代理行为的实时代理评估。提供可重用的 CI 模板，将每次检查带到任何存储库。

**💡 核心亮点更新 (中文)**：
- **在捆绑包上运行所有三个层。** 使用“skillvaluator validate ./bundle --full”进行静态检查、重叠分析和付费实时评估。默认情况下，第 3 层是建议性的。使用 --block-on-agent-eval 使其对结果进行门控。兼容的本机适配器可以评估仅包含挂钩、LSP 服务器或支持的设置的捆绑包。 [#946](https://github.com/NVIDIA/SkillEvaluator/pull/946) · [#950](https://github.com/NVIDIA/SkillEvaluator/pull/950) · [#940](https://github.com/NVIDIA/SkillEvaluator/pull/940)
- **保留并重播捆绑证据。** 第 1 层按捆绑和成员技能报告分组结果，第 2 层报告显示目录目标和比较状态。重建的第 3 层报告保留静态预检证据。 Python 调用者可以加载保存的运行时证据并使用“skillvaluator.reporting”中的三个公共帮助程序呈现报告。 [#947](https://github.com/NVIDIA/SkillEvaluator/pull/947) · [#948](https://github.com/NVIDIA/SkillEvaluator/pull/948) · [#961](https://github.com/NVIDIA/SkillEvaluator/pull/961)
- **验证捆绑包布局和链接。** 使用“--skillspector-baseline-for UNIT FILE”将经过审核的 SkillSpector 基线范围限定为捆绑包根或单个成员。第 1 层根据暂存包验证受支持的捆绑包根 Markdown 引用，并在检查技能和工作流程布局时使用最近的适用文件夹标记。 [#956](https://github.com/NVIDIA/SkillEvaluator/pull/956) · [#959](https://github.com/NVIDIA/SkillEvaluator/pull/959) · [#934](https://github.com/NVIDIA/SkillEvaluator/pull/934)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
🎉 **SkillEvaluator v1.4.0**

Evaluate plugin bundles across all three tiers in one command, replay saved bundle reports, and send opt-in Tier 1 findings to GitHub Code Scanning.

**[Wheel v1.4.0](https://github.com/NVIDIA/SkillEvaluator/releases/download/v1.4.0/skillevaluator-1.4.0-py3-none-any.whl) · [Download CI bundle v1.4.0](https://github.com/NVIDIA/SkillEvaluator/releases/download/v1.4.0/skillevaluator-ci-1.4.0.zip) · [Documentation](https://docs.nvidia.com/skills/skillevaluator/)**

## Highlights

- **Run all three tiers on a bundle.** Use `skillevaluator validate ./bundle --full` for static checks, overlap analysis, and paid live evaluation. Tier 3 is advisory by default. Use `--block-on-agent-eval` to make it gate the result. Compatible native adapters can evaluate bundles containing only hooks, LSP servers, or supported settings. [#946](https://github.com/NVIDIA/SkillEvaluator/pull/946) · [#950](https://github.com/NVIDIA/SkillEvaluator/pull/950) · [#940](https://github.com/NVIDIA/SkillEvaluator/pull/940)
- **Keep and replay bundle evidence.** Tier 1 reports group findings by bundle and member skill, and Tier 2 reports show catalog targets and comparison status. Rebuilt Tier 3 reports preserve static preflight evidence. Python callers can load saved runtime evidence and render reports with three public helpers in `skillevaluator.reporting`. [#947](https://github.com/NVIDIA/SkillEvaluator/pull/947) · [#948](https://github.com/NVIDIA/SkillEvaluator/pull/948) · [#961](h
```
</details>

---
### 📦 [Tencent/LoopForge](https://github.com/Tencent/LoopForge)
`⭐ Stars: 6,447` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.4.5](https://github.com/Tencent/LoopForge/releases/tag/v0.4.5) (2026-12-06)`

> **简介**：用于编码代理交付的自托管工作流程。使用脚本和人工审批门来编排 CodeBuddy、Codex 和 Claude Code。包括编码助理的本地工作流程。

**💡 核心亮点更新 (中文)**：
* 修复(i18n): 翻译 https://github.com/Tencent/LoopForge/pull/1874 中剩余的英文模式副本
* 修复（runs，i18n）：刷新过时的子 SOP 面板并本地化后端/工作台英语泄漏 https://github.com/Tencent/LoopForge/pull/1877
* 杂务（发布）：在 https://github.com/Tencent/LoopForge/pull/1883 中准备 v0.4.5

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Install

```bash
git clone --branch v0.4.5 https://github.com/Tencent/LoopForge.git
cd LoopForge
./start.sh
```

Platform image: `ghcr.io/tencent/loopforge:0.4.5` (pinned in `compose.yaml`).

Digest: `ghcr.io/tencent/loopforge@sha256:ccc3a63a0288281b68f330f45be44d1b5f281c5b720ae8cdcaac2f92cc6a778b`.

Browser sidecar: `ghcr.io/tencent/loopforge:browser-0.4.5` (`ghcr.io/tencent/loopforge@sha256:6b821c49f0149268a5b4d479ed600aa8e2033a91065c4ff1058ab49b8356455e`).

Where `ghcr.io` is slow, set `MIRROR` to a registry host that replaces it (for example `MIRROR=ghcr.nju.edu.cn ./start.sh`). This trusts that host: the download is tagged as the pinned name. Check it with `docker image inspect --format '{{index .RepoDigests 0}}' ghcr.io/tencent/loopforge:0.4.5` and compare the digest after `@`. For an existing installation, read the [upgrade instructions in CHANGELOG.md](https://github.com/Tencent/LoopForge/blob/v0.4.5/CHANGELOG.md) before starting `v0.4.5`.

## What's Changed
* fix(i18n): translate leftover English-mode copy by @cocofhu00 in https://github.com/Tencent/LoopForge/pull/1874
* fix(runs,i18n): refresh stale child SOP panels and localize backend/workbench English leaks by @Robert0622 in https://github.com/Tencent/LoopForge/pull/1877
* chore(release): prepare v0.4.5 by @Robert0622 in https://github.com/Tencent/LoopForge/pull/1883


**Full Changelog**: https://github.com/Tencent/LoopForge/compare/v0.4.4...v0.4.5
```
</details>

---
### 📦 [Pabldi08/AirSend](https://github.com/Pabldi08/AirSend)
`⭐ Stars: 80` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.0](https://github.com/Pabldi08/AirSend/releases/tag/v0.3.0) (2026-11-13)`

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
`⭐ Stars: 80,081` &nbsp;|&nbsp; `💻 语言: Dart` &nbsp;|&nbsp; `🏷️ 最新版本: [0.15.2](https://github.com/AppFlowy-IO/AppFlowy/releases/tag/0.15.2) (2026-12-07)`

> **简介**：通过 AI 将项目、wiki 和团队结合在一起。 AppFlowy 是人工智能协作工作空间，您可以在不失去对数据控制的情况下实现更多目标。领先的开源 Notion 替代方案。

**💡 核心亮点更新 (中文)**：
- **后台 PDF 导出** — 为支持文档和数据库的服务器上的文档和数据库添加了可取消的后台导出。当服务器准备文件时，您可以继续工作。具有不同步编辑或过滤器的本地工作区和数据库视图使用桌面 PDF 渲染器。
- **链接仪表板** — 将现有仪表板添加到文档中的“/链接仪表板”菜单中。选择一个会复制其小部件、布局和过滤器，同时保持小部件连接到相同的数据。
- **鼠标导航** — 添加了对后退和前进鼠标按钮的支持，以重新访问当前选项卡中的页面。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### 🚀 v0.15.2

#### New Features

- **Background PDF export** — Added cancellable background exports for documents and databases on servers that support them. You could keep working while the server prepared the file. Local workspaces and database views with unsynced edits or filters used the desktop PDF renderer.
- **Linked dashboards** — Added existing dashboards to the `/Linked Dashboard` menu in documents. Selecting one copied its widgets, layout, and filters while keeping the widgets connected to the same data.
- **Mouse navigation** — Added support for the Back and Forward mouse buttons to revisit pages in the current tab.
- **Code blocks** — Added a **Wrap code** option to fit long lines within the page. Each block kept its own setting when the document reopened.
- **Form question titles** — Form authors could click a question title to rename its database field. The new name appeared in the Responses table and the form preview.
- **Block links in local workspaces** — The **Copy link to block** command let you link directly to a paragraph or other block from another local page.

#### Improvements

- **Forms** — Moved Preview and Share into the database toolbar, showed each question’s field type beside its title, and simplified the Add Question menu to list question types.
- **AI Meeting** — Disabled recording and transcription controls and silenced meeting prompts when the server reported that transcription was unavailable.
- **Local search** — Searches f
```
</details>

---
### 📦 [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan)
`⭐ Stars: 47,576` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.8.12](https://github.com/siyuan-note/siyuan/releases/tag/v3.8.12) (2026-11-24)`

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
`⭐ Stars: 2,460` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.14.0](https://github.com/Jarvis322/macos-sysdata/releases/tag/v1.14.0) (2026-12-03)`

> **简介**：查看 macOS 系统数据中到底有什么，并将其逐项删除。一个免费的菜单栏应用程序，可以解释每个类别并在运行之前显示每个命令。

**💡 核心亮点更新 (中文)**：
- **收缩更容易找到。** 收缩文件夹而不删除它仅在折叠在其类别内的行上提供，作为垃圾桶旁边的小图标。现在，概述下的卡片显示可以压缩存储的数量，并且**显示**仅列出那些已打开类别的项目。在宽行上，按钮现在显示为 **收缩**。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- **Shrink is easier to find.** Shrinking a folder without deleting it was offered only on rows folded inside their categories, as a small icon beside the trash can. A card under the overview now says how much can be stored compressed, and **Show** lists just those items with their categories opened. On wide rows the button now reads **Shrink**.


## Install
```bash
brew install --cask Jarvis322/tap/sysdata
```
or open `SysDataMenu-1.14.0.dmg` and drag the app to Applications. The zip is the same app for anyone scripting the download. Signed and notarized. Requires macOS 14 or later.
```
</details>

---
### 📦 [openfilm/openfilm](https://github.com/openfilm/openfilm)
`⭐ Stars: 10,470` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.5.3](https://github.com/openfilm/openfilm/releases/tag/v0.5.3) (2026-12-03)`

> **简介**：开源人工智能视频代理：将任何编码代理变成视频代理，编辑人员可以更改其制作的任何内容。

**💡 核心亮点更新 (中文)**：
一个项目中的多个时间线、音量关键帧、重新选择部分和文本，其中角色在剪切中具有自己的外观；帖子被翻译成您自己的语言； OpenFilm 在 Windows 上保留在任务栏中；以及针对 Windows 文件夹、社区电影的修复

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Several timelines in one project, volume keyframes, Reselect part and text with characters in a look of their own in Cut; posts translated into your own language; OpenFilm kept in the taskbar on Windows; and fixes for Windows folders, Community films shared from Windows and incomplete installations.

## Upgrade notes

- **Windows:** × now keeps OpenFilm running at the right end of the taskbar, so agents and exports carry on. Right-click its mark there to quit, or turn this off in Settings › General › Window.

## What's changed

### Added

- **Cut:** a project can hold several timelines from the same media: a 16:9 cut and a 9:16 one, a teaser, a rough cut beside the fine one. They are tabs over the timeline. `+` makes a blank one or a copy of the one shown, and each tab's menu renames, duplicates, deletes it or makes it the main timeline, the one exported, shared and published unless another is picked. Timelines are named Timeline 01, Timeline 02… and can be dragged into any order. Going from one to another is instant, and each is as it was left: its playhead, its selection, its zoom.
- **Cut:** a timeline goes into another as a clip, a nested sequence. Drag its tab onto the timeline or pick Insert into this timeline. The clip plays that timeline, so a change there shows here, and double-clicking it opens it.
- **Agents:** your agent works on the timeline shown. It is told when Studio shows another, and the clips, moments and stretches you point at there are named in that time
```
</details>

---
### 📦 [Parcha-ai/agentrun](https://github.com/Parcha-ai/agentrun)
`⭐ Stars: 1,374` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [cli-v0.1.10](https://github.com/Parcha-ai/agentrun/releases/tag/cli-v0.1.10) (2026-11-06)`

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
`⭐ Stars: 61,545` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [chrome-devtools-mcp-v1.15.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.15.0) (2026-12-02)`

> **简介**：用于编码代理的 Chrome DevTools

**💡 核心亮点更新 (中文)**：
* 添加代理插件市场 ([#3534](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3534)) ([aa8b35d](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/aa8b35dded1be4401ce56c28a7ee451035579a71))
* 添加 Codex 插件清单 ([#3588](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3588)) ([ad15052](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/ad15052e3bbaf61dd15f6fad5bac220c8c88615e))
* **cli:** 文档 --sessionId 并添加 CHROME_DEVTOOLS_SESSION_ID ([#3562](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3562)) ([bd1bbbb](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/bd1bbbbd8920ac5eb01679de80d5b6856265250a))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [1.15.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/compare/chrome-devtools-mcp-v1.14.0...chrome-devtools-mcp-v1.15.0) (2026-12-02)


### 🎉 Features

* add agents plugin marketplace ([#3534](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3534)) ([aa8b35d](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/aa8b35dded1be4401ce56c28a7ee451035579a71))
* add Codex plugin manifest ([#3588](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3588)) ([ad15052](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/ad15052e3bbaf61dd15f6fad5bac220c8c88615e))
* **cli:** document --sessionId and add CHROME_DEVTOOLS_SESSION_ID ([#3562](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3562)) ([bd1bbbb](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/bd1bbbbd8920ac5eb01679de80d5b6856265250a))
* **cli:** stop the CLI daemon after --idleTimeout ([#3620](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3620)) ([d0d47a3](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/d0d47a38637b4caa5d8722f36b5b2fe48f2c3cd2)), closes [#3427](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3427)
* close or disconnect idle browser after --idleTimeout ([#3619](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3619)) ([cd426c2](https://github.com/ChromeDevTools/chrome-devtools-mcp/commit/cd426c2c63d5e0ae8ddd30e2eafba886cdd24e33)), closes [#3427](https://github.com/ChromeDevTools/chrome-dev
```
</details>

---
### 📦 [y5ez3g/facadecode](https://github.com/y5ez3g/facadecode)
`⭐ Stars: 673` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [framework/0.0.4](https://github.com/y5ez3g/facadecode/releases/tag/framework/0.0.4) (2026-12-05)`

> **简介**：VS Code 的多代理协调器。运行 Claude Code、Codex 和其他代理 CLI，这些 CLI 可以跨窗口和计算机启动、发送消息并相互操作。

**💡 核心亮点更新 (中文)**：
- **速度。** 在 6 核 Linux VM 上，100 个代理一起启动，Claude Code、Codex、OpenCode 和 Pi 各 25 个代理在一分钟内全部准备就绪。虽然他们在 10 分钟内传递了 1,048 条消息，但没有丢失任何消息，并且 Facade 使用的 CPU 不到 5%。在保存的 SSH 连接中，往返时间为 120 毫秒，Facade 的第一个命令的附加时间从 199 毫秒下降到 132 毫秒（中位数）。
- **启动和停止代理。** 缓慢的 CLI 可以获得更多的启动时间，并且从 Shell 或编辑器启动的额外时间会等待空闲插槽。一旦 Facade 接受停止，“facade stop”就会返回：不到一秒就接受了 100 个代理，并在 6 秒内全部退出。
- **Delivery.** 消息头较短，并且超时的“facade send”说明了它等待的内容。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Facade Framework 0.0.4 starts many agents at once and connects to other machines faster.

## What's new

- **Speed.** On a 6-core Linux VM, 100 agents started together, 25 each of Claude Code, Codex, OpenCode and Pi, were all ready within a minute. While they passed 1,048 messages in 10 minutes, none was lost and Facade used under 5% of the CPU. Over a saved SSH connection with 120 ms round trips, Facade's added time for the first command fell from 199 to 132 ms (median).
- **Starting and stopping agents.** Slow CLIs get more time to start, and extra starts from the Shell or the editor wait for a free slot. `facade stop` returns as soon as Facade accepts the stop: 100 agents were accepted in under a second and had all exited within 6 seconds.
- **Delivery.** Message headers are shorter, and a `facade send` that times out says what it waited for.
- **Connections and sessions.** A failed saved SSH connection says which stage failed and how to fix it. Messages reach renamed machines, and agent lists show session names sooner. Removing a machine on Windows reports its result accurately.
- **CLI fixes.** Grok Build stays ready while it reloads its MCP servers, and agents keep their Facade tools after the daemon restarts.

## Install

macOS, Linux and WSL:

```sh
curl -fsSL https://facadecode.com/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://facadecode.com/install.ps1 | iex
```
```
</details>

---
### 📦 [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
`⭐ Stars: 29,493` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.3](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.3) (2026-11-30)`

> **简介**：让您的编码代理了解最新的网络最佳实践

**💡 核心亮点更新 (中文)**：
* 引入了针对 **[custom-ml-model-inference](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/performance/custom-ml-model-inference.md)** 的新指南，详细说明了如何使用 WebGPU 计算着色器在用户设备上运行您自己的模型权重，包括何时使用 ML 运行时，选择`f16` 或 `f32` 精度、缓存和上传权重、脱离主线程运行推理以及处理设备丢失。
* 引入了针对 **[data-parallel-computation](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/performance/data-parallel-computation.md)** 的新指南，详细说明了如何使用 WebGPU 计算着色器将大型计算（例如物理模拟、矩阵数学和蒙特卡洛模型）移动到 GPU 上，包括当 WebGPU 运行时Worker 或 WebAssembly SIMD 更适合，在步骤之间将数据保存在 GPU 上，并仅读回您需要的值。
* 引入了针对 **[large-scene-rendering](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/performance/large-scene-rendering.md)** 的新指南，详细介绍了如何通过一次记录绘制调用来渲染具有数千个不同对象的场景，例如 CAD 组件、设计画布和大型 3D 世界。 WebGPU 使用计算着色器和间接绘制在 GPU 上渲染捆绑和剔除对象，包括当 WebGPU 不比 WebGL 2 快时。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Release Notes: `v1.0.3`

## 🆕 New Guides

* Introduced a new guide for **[custom-ml-model-inference](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/performance/custom-ml-model-inference.md)** detailing how to run your own model weights on the user's device with WebGPU compute shaders, including when to use an ML runtime instead, choosing `f16` or `f32` precision, caching and uploading weights, running inference off the main thread, and handling device loss.
* Introduced a new guide for **[data-parallel-computation](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/performance/data-parallel-computation.md)** detailing how to move large calculations such as physics simulations, matrix math, and Monte Carlo models onto the GPU with WebGPU compute shaders, including when a Web Worker or WebAssembly SIMD is the better fit, keeping data on the GPU between steps, and reading back only the values you need.
* Introduced a new guide for **[large-scene-rendering](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/performance/large-scene-rendering.md)** detailing how to render scenes with thousands of different objects, such as CAD assemblies, design canvases, and large 3D worlds, by recording draw calls once in a WebGPU render bundle and culling objects on the GPU with compute shaders and indirect draws, including when WebGPU isn't fas
```
</details>

---
### 📦 [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage)
`⭐ Stars: 10,670` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.5](https://github.com/Lee-xeo/Claude-Cage/releases/tag/v0.2.5) (2026-12-03)`

> **简介**：Cage：为 Claude 特化的轻量化虚拟机，彻底杜绝网络泄露。多平台适配，支持多账号管理、远程部署、移动端操控。

**💡 核心亮点更新 (中文)**：
- 重新打开工作台时，终端会恢复该环境上次保存的分屏布局。选中侧栏终端或历史会话后按 F2 可以重命名。项目可以分别设置图标和颜色。
- 手机还在连接终端时就可以输入第一条消息，连接就绪后再发送。
- Claude Code 授权跳回首页时，可以从账号面板重新打开本次授权的终端。两个账号同时登录时，验证码会送到当前窗口所选账号的终端。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Cage v0.2.5 修复版（2026 年 12 月 4 日第二次更新）

本页的安装包已再次替换，版本号仍是 0.2.5。遇到下面任何一种情况，请重新下载对应平台的修复包并覆盖安装：

- 启动 Claude 或打开账号管理时提示“客机账号组件缺失或不可执行（退出码 1）”，或终端里出现 `No such file or directory: '/usr/local/client_runtime.py'`。
- 点“更新 Claude Desktop”后几秒内失败，提示退出码 5。
- Codex、Antigravity 等桌面插件打开后一直黑屏。
- 开机后第一次点“启动环境”失败，再点一次才成功。
- 工作台在 `Services ready` 之后提示“安装或更新环境软件失败（退出码 1）”（上一次修复包已解决，本次同样包含）。

先保存工作，若原环境仍在运行，请从工作台正常停止它。退出 Cage，覆盖安装到原位置，再启动**原来的环境**。已有账号、项目、会话和客机磁盘可以继续使用。无需卸载、重置环境或重新创建虚拟机。

**已经安装 0.2.5 的用户请手动下载。** 修复沿用版本号，应用内检查更新会显示“已是最新”。请重新下载，勿重复运行之前保存的安装器。当前构建为 `181d28f9d50aeb692653c4a4c67e42e30eb6b280`；此前的两个构建为 `155b8b92`（12 月 4 日第一次修复）和 `6155a610`（原始发布）。设置里“关于”页的“构建提交”显示正在使用的是哪一个。

| 平台 | 安装包 | SHA-256 |
| --- | --- | --- |
| macOS · Apple Silicon | [下载修复包](https://github.com/Lee-xeo/Claude-Cage/releases/download/v0.2.5/Cage-0.2.5-macos-arm64.dmg?build=181d28f9) | `72b6293d71ce4a3af2ad40277dbba7407600bee8fea26b828bc9509c672f30e0` |
| macOS · Intel | [下载修复包](https://github.com/Lee-xeo/Claude-Cage/releases/download/v0.2.5/Cage-0.2.5-macos-amd64.dmg?build=181d28f9) | `4e2e47fe2cf1e842230dfbc457a07957d449214836d442cb1e7cdf9d8830fd64` |
| Windows x64 | [下载修复包](https://github.com/Lee-xeo/Claude-Cage/releases/download/v0.2.5/Cage-0.2.5-windows-amd64-setup.exe?build=181d28f9) | `4d4651fed41f7d5deff7c6a91457d35f2dcb06dc50b6cbfb95d0456bda9652e9` |
| Linux x86_64 | [下载修复包](https://github.com/Lee-xeo/Claude-Cage/releases/download/v0.2.5/Cage-0.2.5-linux-amd64.deb?build=181d28f9) | `09cf316778b2daf1d3e
```
</details>

---
### 📦 [duyunzhoudyz/dyz-gongwen-skills](https://github.com/duyunzhoudyz/dyz-gongwen-skills)
`⭐ Stars: 1,027` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.3.1](https://github.com/duyunzhoudyz/dyz-gongwen-skills/releases/tag/v1.3.1) (2026-12-03)`

> **简介**：公文写作 Skills｜面向机关、公立医院、国企、高校、中小学与基层的 22 个 AI 公文套件：只用给定素材防编造，三方同源涉密闸门与实名识别遮蔽，300 篇公文语料校准文风，13 类规则机检（覆盖 41 种文书）与行业专检，GB/T 9704 七种版式 Word、零依赖 HTML 排版与 OFD 体检；支持 Claude Code / Codex / Cursor 等 7 种 Agent、网页提示词、Dify/MaxKB 内网知识库及信创本机零联网工具箱。Chinese official-document AI skills for agents, web LLMs & air-gapped intranets.

**💡 核心亮点更新 (中文)**：
- **安装器升级与备份修复**：重新运行当初的安装命令即可升级，不用再加 `--force`。内容相同的 skill 显示“已是最新”，有变化的先备份再更新，以前装过的行业包也会一起更新（计在“顺带更新”里，避免新旧版本混用）；旧版本集中备份到 skills 目录旁的 `gongwen-backups/<时间戳>/`，以前散落在 skills 目录里的 `.bak-` 旧备份会自动移到 `gongwen-backups/legacy/`，无变化时提示“本次没有产生备份。”；旧目录里用户自己加的文件会随旧版保留在备份中并列出路径。本次修复了旧安装器“重装全部跳过”“行业包停在旧版”“备份留在 skills 目录里导致新旧版本同时生效”三个问题。
- **公文起草网页版提示词恢复**：恢复 v1.3.0 为压缩字数裁掉的保密、脱敏、输出规范、自检项和文种速查规则原文，只省略需要在本机执行的保密检查命令；`dist/prompts/gongwen-draft.md` 字符数由 25998 变为 28085。
- **README 更新**：删除“v1.3.0 发布后才可下载”的过期提示，新增“从旧版升级”说明，恢复“30 秒按轻重选用法”表（中英文同步）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# dyz-gongwen-skills v1.3.1

修复了一些已知漏洞。

> **保密提示**
>
> 涉密信息严禁输入任何联网 AI 工具。带密级标识、标注“内部资料”“工作秘密”的材料，不要粘贴到任何公网大模型。处理内部材料请用单位内网部署的模型，本项目的提示词版、信创工具箱和离线包（`dyz-gongwen-skills-offline-1.3.1.zip`）可以直接在政务内网使用。完整说明见 [使用须知](https://github.com/duyunzhoudyz/dyz-gongwen-skills/blob/main/使用须知.md)。

> **下载**：政务内网与离线环境请下载本页附件 `dyz-gongwen-skills-offline-1.3.1.zip`，解压后先运行 `sha256sum -c SHA256SUMS.txt` 校验完整性；安装与使用见仓库 [README](https://github.com/duyunzhoudyz/dyz-gongwen-skills#readme)。

> **从旧版升级**：拿到新版后，把当初的安装命令原样再跑一遍即可，不用加 `--force`。详见 README 的“从旧版升级”一节。

---

以下为 [CHANGELOG.md](https://github.com/duyunzhoudyz/dyz-gongwen-skills/blob/main/CHANGELOG.md) 中 v1.3.1 的完整记录。


## v1.3.1（2026-12-03 发布）

- **安装器升级与备份修复**：重新运行当初的安装命令即可升级，不用再加 `--force`。内容相同的 skill 显示“已是最新”，有变化的先备份再更新，以前装过的行业包也会一起更新（计在“顺带更新”里，避免新旧版本混用）；旧版本集中备份到 skills 目录旁的 `gongwen-backups/<时间戳>/`，以前散落在 skills 目录里的 `.bak-` 旧备份会自动移到 `gongwen-backups/legacy/`，无变化时提示“本次没有产生备份。”；旧目录里用户自己加的文件会随旧版保留在备份中并列出路径。本次修复了旧安装器“重装全部跳过”“行业包停在旧版”“备份留在 skills 目录里导致新旧版本同时生效”三个问题。
- **公文起草网页版提示词恢复**：恢复 v1.3.0 为压缩字数裁掉的保密、脱敏、输出规范、自检项和文种速查规则原文，只省略需要在本机执行的保密检查命令；`dist/prompts/gongwen-draft.md` 字符数由 25998 变为 28085。
- **README 更新**：删除“v1.3.0 发布后才可下载”的过期提示，新增“从旧版升级”说明，恢复“30 秒按轻重选用法”表（中英文同步）。
- **技能包版本统一**：从本版起，22 个 skill 的 `manifest.json` 版本与套件发行版本保持一致，便于用户和维护者判断装的是哪一版。
- **渠道包重打**：新增 `tools/build_channel_packages.py`，可重新生成和校验 publish、redskill、workbuddy 三个渠道包。
```
</details>

---
### 📦 [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
`⭐ Stars: 28,357` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.4.0](https://github.com/vercel-labs/agent-desktop/releases/tag/v1.4.0) (2026-12-01)`

> **简介**：计算机使用 CLI 进行 AI 代理

**💡 核心亮点更新 (中文)**：
* 修复（沙箱）：限制主机密钥写入并绑定访客探测回复，网址为 https://github.com/vercel-labs/agent-desktop/pull/673
* 修复（沙盒）！：通过 https://github.com/vercel-labs/agent-desktop/pull/675 中的访客代理而不是 SSH 访问 macOS 访客
* 修复：在 tmux 下的权限指南中通过 https://github.com/vercel-labs/agent-desktop/pull/681 命名启动应用程序

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* fix(sandbox): confine host key writes and bound guest probe replies by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/673
* fix(sandbox)!: reach the macOS guest through a guest agent instead of SSH by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/675
* fix: name the launching app in the permission guide under tmux by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/681
* chore: ignore the chrono unmaintained advisory from uiautomation by @ctate in https://github.com/vercel-labs/agent-desktop/pull/714
* fix: press tab buttons instead of writing AXValue in check by @ctate in https://github.com/vercel-labs/agent-desktop/pull/711
* fix: keep the macOS cursor overlay in place across headed commands by @ctate in https://github.com/vercel-labs/agent-desktop/pull/715
* perf(ci): cut CI time across source checks, core tests, and dependency caching by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/728
* Version the OG image URL by card content by @ctate in https://github.com/vercel-labs/agent-desktop/pull/734
* Use the Vercel Labs OG card generator by @ctate in https://github.com/vercel-labs/agent-desktop/pull/733
* Use the Vercel Labs lockup in the docs header by @ctate in https://github.com/vercel-labs/agent-desktop/pull/732
* refactor: take core Deadline in the macOS crate instead of Instant by @lahfir in https://github.com/vercel-labs/agent-desktop/pull/657
* refactor: share platform runtime helpers and clea
```
</details>

---
### 📦 [JimLiu/baocut](https://github.com/JimLiu/baocut)
`⭐ Stars: 1,947` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [baocut-v3.21.4-build.106](https://github.com/JimLiu/baocut/releases/tag/baocut-v3.21.4-build.106) (2026-12-06)`

> **简介**：BaoCut：具有可编辑时间线的人工智能视频代理。转录、字幕、翻译、配音、剪辑和动画。

**💡 核心亮点更新 (中文)**：
- **按视频浏览空间。** 一起查看视频、其文件和短片。展开列表中的组，将其打开以在其中进行搜索，或切换到未分组的视图。 **不在视频中**可帮助您找到松散的文件，Space 可以根据文件的来源对这些文件进行分组。
- **一次整理多个项目。** 选择文件、视频或整个组以收藏它们或通过撤消将它们移动到废纸篓。使用 **放入视频** 将符合条件的文件与另一个视频分组。文件保留在当前文件夹中，并且您的分配在索引重建后仍然存在。
- **清理空间和垃圾箱。** 选择要移至垃圾箱的文件类型、视频或短片。恢复或永久删除选定的垃圾箱项目和组，或清空垃圾箱。仍受引用保护的文件可以保留在废纸篓中。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's new in BaoCut 3.21.4

- **Browse Space by video.** See a video, its files and its shorts together. Expand a group in the list, open it to search within it, or switch to an ungrouped view. **Not in a video** helps you find loose files, which Space can group by where they came from.
- **Organize several items at once.** Select files, videos or entire groups to favorite them or move them to Trash with undo. Use **Put in a video** to group eligible files with another video. Files stay in their current folders, and your assignments survive an index rebuild.
- **Clean up Space and Trash.** Choose the file types, videos or shorts you want to move to Trash. Restore or permanently delete selected Trash items and groups, or empty Trash. Files still protected by references can remain in Trash.
- **See what takes up space.** Sort by size, see how much Space and Trash use, and jump to the largest group from the sidebar. Space usage excludes indexed folders and original media linked from outside a video folder.

[Space changes](https://github.com/JimLiu/baocut/commit/cfdeb7ccb0fb85f9d43f1919d199a2e1c4443128) · [Compare with 3.21.3](https://github.com/JimLiu/baocut/compare/baocut-v3.21.3-build.105...baocut-v3.21.4-build.106)

BaoCut 3.21.4 (Build 106) for Apple Silicon, macOS 14+.

Bundle ID: com.baocut.app. Developer ID signed, hardened runtime and Apple notarization accepted for both App and DMG.

Runtime and native Worker startup, signer fingerprint, staple and Gatekeeper check
```
</details>

---
### 📦 [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)
`⭐ Stars: 31,106` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.198](https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.198) (2026-12-06)`

> **简介**：开源 Grok Bot 替代品，带有机器人可以使用的虚拟机

**💡 核心亮点更新 (中文)**：
- **脚本技能汉堡。** 机器人可以将可重复的工作保存为技能内的短程序，并按名称运行它，仅在需要您判断的地方停止。 (#8736)
- **云计算机上的长作业。** 脚本技能汉堡可以在云计算机上启动长命令。工作在回合结束后继续进行，并在完成时报告。 (#8754)
- **使用 Composio 登录**并使用您的 Composio For You 应用程序。 (#8780)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's new in 0.1.198

### New
- **Script Skill Burgers.** A bot can save a repeatable job as a short program inside a skill and run it by name, stopping only where it needs your judgement. (#8736)
- **Long jobs on a cloud computer.** A Script Skill Burger can start a long command on a cloud computer. The job keeps going after the turn ends and reports back when it's done. (#8754)
- **Sign in with Composio** and use your Composio For You apps. (#8780)
- **Team map is back** in Simple's account menu everywhere (not only on a Team Cloud), and it has its own button on the rail. (#8761)
- **Matte finishes.** The desktop app icon has a Matte finish, the cursor mascot has finishes too, and new bots start in Matte. (#8591, #8551, #8807)
- **Change a My Cloud bot's model** from this computer's page. (#8745)
- **Choose a bot's image model.** Messages with pictures go to the image model you pick for that bot. (#8669, #8671)
- **Update all waits for active chats** to finish before it restarts a machine. (#8715)
- **Start in the tray** when OpenMausBot opens at login. (#8658)
- **The Skills library** shows how often each skill is used. (#8711)

### Fixes
- **No more cmd window on Windows.** A bot's browser no longer opens an empty cmd or Windows Terminal window when it starts, for example during scheduled LinkedIn routines. (#8676)
- **Sidebar:** folding a section no longer makes the sidebar jump, and there's one chevron that turns. A department's unused group chat stays out of the li
```
</details>

---
### 📦 [yuchen-ya/reelterminal](https://github.com/yuchen-ya/reelterminal)
`⭐ Stars: 32` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.5.0](https://github.com/yuchen-ya/reelterminal/releases/tag/v1.5.0) (2026-11-17)`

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
`⭐ Stars: 7,204` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.12.0](https://github.com/KKKKhazix/agent-autoloop/releases/tag/v1.12.0) (2026-12-07)`

> **简介**：让你的命令行 Agent 在后台自己接活、自己跟进到底；平时不烦你，遇到拿不准的事才发卡片找你拍板。

**💡 核心亮点更新 (中文)**：
- Delivery review now produces a high / medium / low risk list and no longer approves or rejects: the lead developer answers every high and medium finding with a `处理：` line (a fix or a reason not to change), a change whose findings are all declined can ship on the same commit, and low findings are recorded only. Ordinary changes settle in one round; high-risk paths get one light recheck in the same session after code changes, with no third round. The review snapshot now includes read-only plain-text `main/` and `changed/` trees, and a clean rebase onto a newer main is no longer treated as a rewrite (#470, #471).
- Deprecated: the `挡上线` / `建议` levels that `review.command` was documented to print are still read as high and low in this release and will be removed in 2.0.0. Please switch reviewer commands to `高` / `中` / `低` (#483).
- Internal docs listed in the project settings: added text is now reviewed (restating code, logging change history, or rules a test could check are reported as medium); a push that only deletes internal docs counts as a fix when every claimed fix is on those docs; internal docs whose type or mode changed are reviewed as code (#475, #476, #477, thanks 16bh).

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 改了什么

- 交付审查改为高、中、低三级风险清单，审查器只列问题、不再决定放行：高、中风险由负责人逐条写明“处理：”（修法或不改理由），全部明确不改时可在原提交直接放行，低风险只记录；普通改动一轮定案，高风险路径改了代码后在同一会话做一次轻量复核，不再审第三轮。审查快照另附只读的 `main/` 与 `changed/` 纯文本，减少缺上下文造成的误报；基于新 main 的干净变基不再被当成回退而重审（#470、#471）。
- 废弃：`review.command` 自定义审查命令原来约定输出的等级“挡上线”“建议”已废弃，这一版仍按高风险、低风险读，2.0.0 去掉，请改成输出“高”“中”“低”（#483）。
- 项目设置里的内部文档：新增的内容也进审查，复述代码、记改动经过或能用测试检查的规矩按中风险报；只删内部文档的推送，在这一轮的发现全落在内部文档上时算已推的修复；改了类型或权限的内部文档按代码审（#475、#476、#477，感谢 16bh）。
- 重新交付时，之前就失败的完整检查自动重跑一次，以重跑结果为准；GitHub 拒绝重跑时照常退回，临时故障走重试，重跑请求跨轮次只发一次（#472、#473、#474）。
- 新设置 `check.follow_main: false`：main 前进后不再同步分支、重跑检查，直接合并检查过、审查过的提交，同一仓库几单一起交时不再互相作废（#469）。
- 查找待交付改动时同时向 GitHub 发请求，四个仓库一轮从约 17 秒降到约 3 秒（#468）。

## What's changed

- Delivery review now produces a high / medium / low risk list and no longer approves or rejects: the lead developer answers every high and medium finding with a `处理：` line (a fix or a reason not to change), a change whose findings are all declined can ship on the same commit, and low findings are recorded only. Ordinary changes settle in one round; high-risk paths get one light recheck in the same session after code changes, with no third round. The review snapshot now includes read-only plain-text `main/` and `changed/` trees, and a clean rebase onto a newer main is no longer treated as a rewrite (#470, #471).
- Deprecated: the `挡上线` / `建议` levels that `review.command` was documented to print are still read as high and low in this release and will be removed in 2.0.0. Please switch reviewer comma
```
</details>

---
### 📦 [alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion)
`⭐ Stars: 3,514` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.1](https://github.com/alchaincyf/huashu-motion/releases/tag/v0.6.1) (2026-11-23)`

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
`⭐ Stars: 4,306` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.11.0](https://github.com/wquguru/cicada/releases/tag/v1.11.0) (2026-11-29)`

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
`⭐ Stars: 690` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.0-rc.12](https://github.com/SourceWeft/SourceWeft/releases/tag/v0.3.0-rc.12) (2026-11-26)`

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
`⭐ Stars: 137,512` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [rust-v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0) (2026-12-04)`

> **简介**：在您的终端中运行的轻量级编码代理

**💡 核心亮点更新 (中文)**：
- 使用“codex --cloud”启动云聊天，或使用“codexresume--cloud”重新打开云聊天。使用“--env <ENV_ID>”为新聊天选择环境。终端还会记住您为每个项目选择的环境。 （＃65063，＃65033）
- 在代理命令中心中一起浏览本地和连接的云任务。启用“features.tui_workspace”后，您可以在宽终端上的全屏对话旁边停靠任务列表并调整其大小。 （#64930、#62986、#62990）
- 查看聊天旁边的“/diff”并打开文件引用，并突出显示整个引用行范围。支持的终端还可以直接在回复中预览本地 Markdown 图片。 （#64258、#64211、#64254）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## New Features

- Start a Cloud chat with `codex --cloud`, or reopen one with `codex resume --cloud`. Use `--env <ENV_ID>` to choose an environment for a new chat. The terminal also remembers the environment you select for each project. (#65063, #65033)
- Browse local and connected Cloud tasks together in the Agent Command Center. With `features.tui_workspace` enabled, you can dock and resize the task list beside a full-screen conversation on wide terminals. (#64930, #62986, #62990)
- Review `/diff` beside your chat and open file citations with the entire cited line range highlighted. Supported terminals also preview local Markdown images directly in replies. (#64258, #64211, #64254)
- Choose Auto, Concise, Detailed, or None for reasoning summaries in new chats under **Sessions** in `/config`. OpenAI models default to Auto in the terminal. (#62904, #62905)
- Terminal sign-in now offers guided setup for Google Cloud Vertex AI and custom gateways by default. Compatible HTTPS gateways can populate the model picker from their `/models` endpoint. (#64795, #64791, #63807)
- `/status` opens a tabbed report with live usage, rate limits, and the active chat’s confirmed permissions. Copy an individual field or the whole report. (#64772, #64396)

## Bug Fixes

- After a Cloud disconnect, the terminal can recover missed replies even in long chats, preserve your draft, and wait to send queued messages until history catches up. Press `Ctrl+R` if automatic reconnection fails. (#64770, #649
```
</details>

---
### 📦 [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)
`⭐ Stars: 16,836` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.7.3](https://github.com/akitaonrails/ai-memory/releases/tag/v3.7.3) (2026-12-05)`

> **简介**：用于代理编码 CLI 的长期记忆解决方案，并促进不同代理供应商之间的切换

**💡 核心亮点更新 (中文)**：
校验和 (SHA256)
````
dff6b4124610ceabc09c4db971c96a3b0d98a09e7ad64b4db17ae3eb9a49d55c ai-内存-3.7.3-1.aarch64.rpm
6965927048234f07926caf3f7b8dfae004301c66c9bef2cd7fe5f113d5e562fd ai内存-3.7.3-1.x86_64.rpm
912d9c845698a6958ca9ba6dabd5e52e3f89

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Checksums (SHA256)
```
dff6b4124610ceabc09c4db971c96a3b0d98a09e7ad64b4db17ae3eb9a49d55c  ai-memory-3.7.3-1.aarch64.rpm
6965927048234f07926caf3f7b8dfae004301c66c9bef2cd7fe5f113d5e562fd  ai-memory-3.7.3-1.x86_64.rpm
912d9c845698a6958ca9ba6dabd5e52e3f89d719d13055a0801dea41aaec5749  ai-memory-claude-plugin.zip
87375d0552546b7fdf5922216700b8a6783456e24361b096f7c82c8bb0716e70  ai-memory-hooks.tar.gz
5b8b9030c247b091ac2bacbf181f52f8fdba9d4ed47cdef23faab874d4c94d9f  ai-memory-install-hooks
cdde56e7303403cf046eed556622c7b25eff60f847a28f6e52425be2568a1a72  ai-memory-linux-aarch64.tar.gz
ced1aa349a9245bc4d58e38679d9a9a5975a164ff3d92649f7762ed0f5b2bbdf  ai-memory-linux-x86_64.tar.gz
2457a64e896dc24cdbf18b9184a54c224aa19d0df8b6bc2d8bdca1b85416f70b  ai-memory-macos-aarch64.tar.gz
fb7848b477d6d7f715dc5b5314c7908b49e09153e356a1bd5130e7c0c7693302  ai-memory-macos-x86_64.tar.gz
7b7db3d8da7860fe14026cd823d2dcf24606db7a8ba58df5da4cca3cc8d73131  ai-memory-windows-x86_64.zip
6a91c44ffa2e85d3b5a6ce26a4ccff0286b91d08d276d2bb4d47c346b036ee8b  ai-memory-wrapper.cmd
c38cdc5d0139d3e6d9cd002f5bbfa8c5d4f952fc2f4a9b175443368d6a7c5933  ai-memory-wrapper.ps1
f1bef5da82ed658f4cf1ddcfabf1d5e91cf06d677f1bfaca6ace7e5f72e5d548  ai-memory-wrapper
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
`⭐ Stars: 66,062` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.7.5](https://github.com/HKUDS/DeepTutor/releases/tag/v1.7.5) (2026-12-03)`

> **简介**：DeepTutor：终身个性化辅导。 https://deeptutor.info/。

**💡 核心亮点更新 (中文)**：
- **完整应用程序：** 停止 DeepTutor 并备份运行时主目录，然后运行 ​​`python -m pip install --upgrade "deeptutor[full]==1.7.5"`。保持相同的`DEEPTUTOR_HOME`；在重新启动之前使用“python -m pip check”和“deeptutor module list”进行验证。附加功能轮必须匹配“1.7.5”。
- **旧版安装：**版本“1.6.15”及更早版本需要在安装模块化系列之前卸载旧的“deeptutor-cli”软件包。请按照 [v1.7.0](past_releases/ver1-7-0.md) 中的迁移步骤进行操作。
- **源和 Docker：**源用户安装 `requirements/full.txt`，然后安装 `python -m pip install -e 。 --no-deps`，并在 Node.js 22 上使用 `npm ci --legacy-peer-deps` 刷新 `web/`。Docker 用户拉取 `ghcr.io/hkuds/deeptutor:1.7.5` 或 `:latest` 并使用现有数据卷重新创建容器。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# DeepTutor v1.7.5 Release Notes

**Release Date:** 2026.12.03

Building on [v1.7.4](past_releases/ver1-7-4.md), v1.7.5 brings Linux x64 desktop packages, guided quick model setup, provider failover with cooldown-based failback, a floating settings card, Traditional Chinese localization, and broad provider, speech, and reliability improvements. Existing runtime data stays in place; no manual migration is required.

## What's New

### Linux x64 desktop and native shell polish

Linux x64 joins Open DeepTutor desktop builds with `.AppImage` and `.deb` downloads alongside macOS (Apple Silicon and Intel) and Windows. macOS adopts the native title bar with theme-synced shell colors, cleaner full-screen refitting, and first-paint window reveal; Windows adds synced menu preferences, preserved zoom and display bounds, and session file actions with preview recovery.

### Faster model setup, failover, and new providers

Guided quick model setup streamlines initial provider configuration, while ordered LLM provider failover automatically switches to fallback candidates on pre-output errors with cooldown-based failback. **LiteLLM** joins as a local OpenAI-compatible provider, **WebRouter** adds keyless web search, **WorkBuddy** adapts as a macOS provider, **GitHub Copilot** gains web login, and **Antigravity** and **OpenAI Codex** add automatic model-catalog discovery.

### Workspace, settings, and chat improvements

Settings now opens as a floating card with direct sidebar access, and wo
```
</details>

---
### 📦 [Hsiung-Shao/exile-appraiser](https://github.com/Hsiung-Shao/exile-appraiser)
`⭐ Stars: 46` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.1](https://github.com/Hsiung-Shao/exile-appraiser/releases/tag/v0.6.1) (2026-12-06)`

> **简介**：ExileAppraiser / 流亡鑑價:Path of Exile 1/2 查價器,支援國際服與台服(繁中/英文客戶端)

**💡 核心亮点更新 (中文)**：
修正

・**拆粉排行出現不能拆的物品**：珠寶、藥劑、萃取物、傳奇地圖、碎片、聖域聖物不能拆成精華粉，不再列進排行。
  ・底材名稱和拆粉資料對不上的傳奇（例如峽灣之星、先引之征），現在也會顯示拆解手續費與背包格數。
・**禁忌軍帽的輔助寶石詞綴無法辨識**：3.30.0e 的「被等級 3 的 燃燒(...)」寫法現在可以解析。（92）
・**標準聯盟的舊底材傳奇無法辨識**：抹滅、泣月、峽灣之星等換過底材的舊版傳奇，現在照名稱認得，查詢送物品身上的底材。（93）

調整

・**稀有地圖的蜃

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 修正

・**拆粉排行出現不能拆的物品**：珠寶、藥劑、萃取物、傳奇地圖、碎片、聖域聖物不能拆成精華粉，不再列進排行。
  ・底材名稱和拆粉資料對不上的傳奇（例如峽灣之星、先引之征），現在也會顯示拆解手續費與背包格數。
・**禁忌軍帽的輔助寶石詞綴無法辨識**：3.30.0e 的「被等級 3 的 燃燒(...)」寫法現在可以解析。（#92）
・**標準聯盟的舊底材傳奇無法辨識**：抹滅、泣月、峽灣之星等換過底材的舊版傳奇，現在照名稱認得，查詢送物品身上的底材。（#93）

## 調整

・**稀有地圖的蜃景詞綴**：查價時預設勾選，與翠綠荒林、召喚者相同。（#91）
・**查價面板的拆粉列**：移到最上方，與神聖石匯率同一列並排。
・**speedrun 計時器**：觸發區域選單列出全部劇情區域（依章節分組），每一段多一個「目前」按鈕，直接套用最近一次進入的區域。
```
</details>

---
### 📦 [microsoft/skill-recorder](https://github.com/microsoft/skill-recorder)
`⭐ Stars: 5,986` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.9.4](https://github.com/microsoft/skill-recorder/releases/tag/v0.9.4) (2026-11-23)`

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
`⭐ Stars: 95,485` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.0.1](https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/tag/v3.0.1) (2026-12-07)`

> **简介**：在 dsh 里装上这个插件即可，无需登录、注册或填 API Key，就能使用包括 DeepSeek V4.1 Flash、Kimi K3 在内的前沿模型——完全免费，不限量。 All you do is install this plugin in dsh: no login, no sign-up, no API key — the frontier models are just there, DeepSeek V4.1 Flash and Kimi K3 among them. Completely free, with no usage cap.

**💡 核心亮点更新 (中文)**：
- **桌面端与独立版扩展市场原生安装接通**（PR #1134 / `563e890`）：
- `3.0.0` 桌面端虽然内置了部分逻辑，但管理接口仍只读 legacy `registry.json` 且把安装请求发往旧 VM 安装器，桌面端 `service-host.mjs` 也未开启原生 store，导致市场里 137 个原生包在桌面端无法安装。
- `3.0.1` 现已优先读取签名原生索引 `native-registry.json` 并合并 legacy 目录，桌面端后台挂载原生 store，通过统一的 `packages.*` installation store 完成安装、启用/停用与卸载，并支持制品窗口并发预取与多镜像（raw / jsDelivr / gcore / gh-proxy）竞速。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 3.0.1 — 修复桌面端扩展市场原生包安装 & 灵动岛导航

### 重点修复与更新

- **桌面端与独立版扩展市场原生安装接通**（PR #1134 / `563e890`）：
  - `3.0.0` 桌面端虽然内置了部分逻辑，但管理接口仍只读 legacy `registry.json` 且把安装请求发往旧 VM 安装器，桌面端 `service-host.mjs` 也未开启原生 store，导致市场里 137 个原生包在桌面端无法安装。
  - `3.0.1` 现已优先读取签名原生索引 `native-registry.json` 并合并 legacy 目录，桌面端后台挂载原生 store，通过统一的 `packages.*` installation store 完成安装、启用/停用与卸载，并支持制品窗口并发预取与多镜像（raw / jsDelivr / gcore / gh-proxy）竞速。
- **灵动岛胶囊导航与快捷跳转**（PR #1128）：
  - 折叠双层导航栏为灵动岛浮动胶囊导航，新增 `Cmd/Ctrl+K` 面板快速搜索跳转全部页面。
- **稳定性与细节修复**：
  - 本地优化建议仅读取最后一条用户消息（PR #1010）；
  - 调整 `prepare-release` 打包文件数上限与升级器一致（PR #1133）；
  - 优化原生扩展冷启动与 Windows ACL 检查超时预算、流式终止判定及账号渠道兼容修复。

### 安装

- **Windows 桌面版**：下载本页附件中的 `Our.Free.Model_3.0.1_x64-setup.exe`（CI 正在构建并自动附加，稍等数分钟即可下载；已安装旧版桌面端也可通过应用内更新升级）
- **macOS 桌面版（社区未签名构建）**：见自动生成的 `v3.0.1-macos-unofficial` Release
- **手动/插件 tarball**：`dsh-our-free-model-3.0.1.tgz`（README 里的 `file:./vendor/dsh-our-free-model-3.0.1.tgz`）

校验和见 `SHA256SUMS`（随构建产物自动更新）。
```
</details>

---
### 📦 [hypit-ai/hypit](https://github.com/hypit-ai/hypit)
`⭐ Stars: 32,648` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.3.7](https://github.com/hypit-ai/hypit/releases/tag/v0.3.7) (2026-12-03)`

> **简介**：使用人工智能代理克隆任何病毒视频。不仅仅是一个脚本，而是整个工作流程：交换面孔、文字、幕后花絮，在一个命令中发送 100 个变体，并获得 1 亿次观看。

**💡 核心亮点更新 (中文)**：
Hypit 0.3.7 在 Noiz Audio 包及其 SVML 参考中添加了 15 种内置 Noiz 声音。该目录包括英语、普通话和日语语音 ID、名称和风格。 [语音目录](https://github.com/hypit-ai/hypit/blob/v0.3.7/pa

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Hypit 0.3.7 adds 15 built-in Noiz voices to the Noiz Audio package and its SVML reference. The catalogue includes English, Mandarin Chinese, and Japanese voice IDs, names, and styles. [Voice catalogue](https://github.com/hypit-ai/hypit/blob/v0.3.7/packages/noiz-audio/README.md#tts-noiz-tts)

The Hypit skill shows how to use a Voice Design preview as a Voice Clone reference. One-shot cloning uses a reference at least three seconds long and sends the documented Noiz synthesis fields. [Noiz audio guidance](https://github.com/hypit-ai/hypit/blob/v0.3.7/skills/hypit/references/production/audio-clips.md)

This release publishes `@hypit/hypit@0.3.7`, `@hypit/video@0.2.6`, `@hypit/provider-hypihub@0.2.6`, and `@hypit/noiz-audio@0.1.3`. [Model and skill updates](https://github.com/hypit-ai/hypit/pull/556), [release preparation](https://github.com/hypit-ai/hypit/pull/557), and [Noiz API alignment](https://github.com/hypit-ai/hypit/pull/558)
```
</details>

---
### 📦 [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app)
`⭐ Stars: 23,847` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.0.12](https://github.com/HBAI-Ltd/Toonflow-app/releases/tag/v2.0.12) (2026-11-27)`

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
`⭐ Stars: 491,889` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) (2026-11-30)`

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
`⭐ Stars: 18,265` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v5.0.5](https://github.com/chatfire-AI/huobao-drama/releases/tag/v5.0.5) (2026-12-06)`

> **简介**：🎬 火宝短剧 - 基于AI的一站式短剧生成平台 《一句话生成完整短剧，从剧本到成片全自动化》  Huobao Drama - An AI-Powered End-to-End Short Drama Generator "One Sentence to Complete Drama: Fully Automated from Script to Final Video"

**💡 核心亮点更新 (中文)**：
v5.0.5: 增强国内网络连接容错（建连超时提至 30s、支持系统代理与建连前安全重试、Firemux .com/.site ↔ .cn 自动回退）、任务报错透出底层网络错误码、修复设置页不重填 API Key 时一键切换国内/国际节点问题，并更新默认推荐模型。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
v5.0.5: 增强国内网络连接容错（建连超时提至 30s、支持系统代理与建连前安全重试、Firemux .com/.site ↔ .cn 自动回退）、任务报错透出底层网络错误码、修复设置页不重填 API Key 时一键切换国内/国际节点问题，并更新默认推荐模型。
```
</details>

---
### 📦 [yetone/magpie](https://github.com/yetone/magpie)
`⭐ Stars: 46,448` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.5885](https://github.com/yetone/magpie/releases/tag/v0.1.5885) (2026-12-07)`

> **简介**：汇集您支付的每个计划 - Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等 - 并在任何代理中使用它们：Claude Code、Codex、Claude Desktop……当一个计划用完时，下一个将接管。

**💡 核心亮点更新 (中文)**：
- 修复了在使用情况下计为代理的客户端显示为该代理的问题。
- 修复了共享一个成员的两个正在使用的组将各自显示该成员的问题。
- **macOS（Apple Silicon）：** `magpie-darwin-arm64.dmg`

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Bug Fixes
- Fixed an issue where a client counted as an agent on Usage was displayed as that agent.
- Fixed an issue where two groups in use that share a member would each show that member.

### Install

Download from [usemagpie.ai](https://usemagpie.ai), or `curl -fsSL https://usemagpie.ai/install.sh | sh`. An installed magpie updates itself.

- **macOS (Apple Silicon):** `magpie-darwin-arm64.dmg`
- **macOS (Intel):** `magpie-darwin-amd64.dmg`
- **Windows:** `magpie-windows-amd64.exe` (ARM: `magpie-windows-arm64.exe`)
- **Linux:** `magpie-linux-amd64` / `magpie-linux-arm64` (needs GTK 3 and WebKitGTK 4.1)
- **Terminal only:** `magpie-cli-<os>-<arch>`

Thanks to Norethcy, whose reports and code went into this release. Everyone who helped: [contributors](https://usemagpie.ai/docs/contributors).

<!-- lang:zh -->

## Bug Fixes
- 修复了在用量中被计为代理的客户端显示为该代理的问题。
- 修复了两个使用中共享同一成员的群组会各自显示该成员的问题。

### 安装

从 [usemagpie.ai](https://usemagpie.ai) 下载，或运行 `curl -fsSL https://usemagpie.ai/install.sh | sh`。已安装的 magpie 会自动更新。

感谢 Norethcy：这次更新里有你的反馈与代码。所有贡献者见[贡献墙](https://usemagpie.ai/docs/zh/contributors)。



---
The same release, and the feed magpie updates from: https://github.com/yetone/magpie-releases/releases/tag/v0.1.5885
```
</details>

---
### 📦 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
`⭐ Stars: 268,875` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6) (2026-12-02)`

> **简介**：与您共同成长的代理商

**💡 核心亮点更新 (中文)**：
- 飞书/飞书、QQ Bot、钉钉和微信现在作为插件运行，而不是在核心中运行。使用它们的现有家庭会自动安装该插件；飞书默认安装并在配置前保持空闲状态。
- 删除了 ByteRover 和 RetainDB 内存提供程序。
- Microsoft Store 应用程序：通过商店更新。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Hermes Agent v0.23.6

**Release Date:** December 1, 2026

> Patch release. This tag rolls up the ~586 PRs merged since v0.23.5 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.

<!-- HERMES_BUILDS_TABLE -->

**What this patch changes for some setups:**

- Feishu / Lark, QQ Bot, DingTalk and Weixin now run as plugins instead of in core. Existing homes that use them get the plugin installed automatically; Feishu is installed by default and stays idle until configured.
- The ByteRover and RetainDB memory providers are removed.

## About this release

Measured at commit `a6d60eda2aa6`, the window since v0.23.5 contains **2,533 non-merge commits** across **4,998 changed files** (+165,466 / −103,936), **586 merged PRs** and **974 closed issues**.

Also in the window, undocumented here on purpose: a cron Inbox for scheduled-job results in Desktop and Web that you can continue in place, `/loop --forever` and `--later`, `/mute` as a per-chat toggle, status bars and `/usage` showing whether the prompt cache is live or cold (with time left), home-channel warnings before a Nous Portal sign-in expires, opt-in Matrix catch-up of messages sent while the gateway was down, agent-CLI providers pooling several logins per profile, cost multipliers in window-plan model pickers, the WhatsApp Web build pinned in config.yaml, a slash-command consolidation (`/verbose` as the one
```
</details>

---
### 📦 [Makememo/MemoAI](https://github.com/Makememo/MemoAI)
`⭐ Stars: 1,086` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.8.11](https://github.com/Makememo/MemoAI/releases/tag/v1.8.11) (2026-11-16)`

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
`⭐ Stars: 13,429` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.14.96](https://github.com/genspark-ai/genoffice/releases/tag/v0.14.96) (2026-12-02)`

> **简介**：免费的开源 AI Office 套件：带有内置 AI 代理的文档、表格、幻灯片、PDF、Markdown 和 HTML 编辑器，以及“genoffice”CLI 和代理技能，以便 Claude Code、Codex 和 Cursor 可以在本地创建和编辑真正的 .docx/.xlsx/.pptx 文件。带上你自己的钥匙。 macOS、Windows 和 Linux。

**💡 核心亮点更新 (中文)**：
- **幻灯片：** PowerPoint for Mac 的菜单栏、功能区选项卡、右键菜单和按键；真正的 SmartArt，带有“转换为 SmartArt”和“SmartArt 设计”选项卡；方程； PowerPoint 的 48 种过渡、动画效果、运动路径以及单词或字符变形； 3-D、树形图、旭日图、直方图、瀑布图、漏斗图、库存图、气泡图和曲面图；带斜角和 3D 旋转的图片格式和形状格式；表格单元格编辑；演示者视图、演示中的笔、荧光笔和橡皮擦、自定义演示；笔记和讲义大师； `.potx` 模板； AI 幻灯片遵循幻灯片样式和幻灯片大小。
- **文档：**更快地输入大型文档；拼写和语法检查涉及页眉、页脚和文本框；撤消和重做命名他们的步骤；有自己面孔的书写视图； MathType 方程保持可编辑并保留其数字；更快的比较；保存后阅读位置保持不变。
- **工作表：**分页符在分页预览中拖动；文本数字跟随会话的分隔符；高工作表上的网格线。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
GenOffice v0.14.96 stable desktop installers. Slides moves close to PowerPoint for Mac: its menus and ribbon, SmartArt, equations, transitions, animations and charts.

## What's New

- **Slides:** PowerPoint for Mac's menu bar, ribbon tabs, right-click menus and keys; real SmartArt with Convert to SmartArt and a SmartArt Design tab; equations; PowerPoint's 48 transitions, its animation effects, motion paths and Morph by words or characters; 3-D, Treemap, Sunburst, Histogram, Waterfall, Funnel, Stock, Bubble and surface charts; Picture Format and Shape Format with bevel and 3-D rotation; table cell editing; Presenter View, a pen, highlighter and eraser in the show, custom shows; Notes and Handout masters; `.potx` templates; AI decks follow a deck style and the slide size (@aniruddhaadak80).
- **Docs:** faster typing in large documents; spelling and grammar checks reach headers, footers and text boxes; Undo and Redo name their step; a writing view with its own faces (@tokg-venv); MathType equations stay editable and keep their numbers (@Armavilla); faster Compare (@yazzang-homelab); the reading position stays after a save (@widechaos).
- **Sheets:** page breaks drag in Page Break Preview; text numbers follow the session's separators (@tokg-venv); gridlines on tall worksheets (@krakotay).
- **PDF:** safer edit operations and signing (@aniruddhaadak80, @tokg-venv).
- **App:** session restore survives a crashed launch (@tokg-venv); parser hardening across docx, xlsx, pptx and zip
```
</details>

---
### 📦 [guohuiyuan/go-music-dl](https://github.com/guohuiyuan/go-music-dl)
`⭐ Stars: 7,183` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.1.9](https://github.com/guohuiyuan/go-music-dl/releases/tag/v1.1.9) (2026-12-05)`

> **简介**：一个基于 Go 语言的全网音乐搜索与下载工具。支持 CLI 命令行与 Web 服务双模式，内置网易云、QQ、酷狗、Bilibili、汽水音乐等 10+ 个主流平台，支持多源并发搜索与无损音质解析。music-dl交流群：1125708443

**💡 核心亮点更新 (中文)**：
* cd90f1c1df233eecb990c992b8c57e67db849e66 功能：WebDAV 直传模式，音频不落本地直接上传云端 (#279)
* 3590cf238b390a9b518ae685cfab093dcadbd643 新增功能：支持 WebDAV 直传模式，优化下载记录处理逻辑，添加相关测试
* d5e3fe30bcdc86c6dad01d3e2413c152a3dd5125 新增功能：支持蓝牙歌词显示，优化媒体会话同步逻辑，添加相关设置和测试

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Changelog
* cd90f1c1df233eecb990c992b8c57e67db849e66 功能：WebDAV 直传模式，音频不落本地直接上传云端 (#279)
* 3590cf238b390a9b518ae685cfab093dcadbd643 新增功能：支持 WebDAV 直传模式，优化下载记录处理逻辑，添加相关测试
* d5e3fe30bcdc86c6dad01d3e2413c152a3dd5125 新增功能：支持蓝牙歌词显示，优化媒体会话同步逻辑，添加相关设置和测试
* 098b8800d29f5c5bcbb36c64804f2886b6228824 更新版本号至 1.1.9，调整依赖项版本
```
</details>

---
### 📦 [pascalorg/editor](https://github.com/pascalorg/editor)
`⭐ Stars: 26,047` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [@pascal-app/cli@1.1.6](https://github.com/pascalorg/editor/releases/tag/%40pascal-app/cli%401.1.6) (2026-11-17)`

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
`⭐ Stars: 43,259` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.18.1](https://github.com/linshenkx/prompt-optimizer/releases/tag/v2.18.1) (2026-12-07)`

> **简介**：人工智能提示优化器，用于编写更好的提示并获得更好的人工智能结果。

**💡 核心亮点更新 (中文)**：
- **可靠的 Windows NSIS 升级 (#396)**：使用本机 Win32 进程枚举和句柄验证路径匹配替换了 Windows 安装程序中的 `powershell.exe` / `tasklist` 进程探测，消除了错误的“PromptOptimizer 无法关闭”循环以及跨 ASCII 和 Unicode Windows 用户路径的静默 `/S` 升级失败。
- **更安全的回滚和可操作的诊断**：从旧版“<= 2.18.0”安装升级会在临时目录中暂存兼容的卸载程序，而不是修改现有安装；如果正在运行的进程或锁定的文件仍然阻止删除，安装程序将保留当前安装并显示确切的阻止进程名称/PID/路径或锁定的文件路径。
- **更新的内置模型目录（#395、#397）**：更新了主要提供商的默认图像和文本模型预设，将“MiniMax-M3.1-Flash”添加到 MiniMax 预设，添加了从已停用默认值的自动迁移，并将静态提供商预设限制为每个提供商最多 3 个精选模型。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## English

### Summary

`v2.18.1` fixes Windows desktop installer upgrade reliability—replacing fragile shell-based NSIS process checks with native Win32 handle-verified checks so upgrades no longer falsely report that the app cannot be closed or break existing installations on rollback—while refreshing the built-in text and image model catalog (including `MiniMax-M3.1-Flash`), hardening SQLite cold-start locking, and adding native MCP server instructions.

### Highlights

- **Reliable Windows NSIS Upgrades (#396)**: Replaced `powershell.exe` / `tasklist` process probing in the Windows installer with native Win32 process enumeration and handle-verified path matching, eliminating false "PromptOptimizer cannot be closed" loops and silent `/S` upgrade failures across both ASCII and Unicode Windows user paths.
- **Safer Rollback & Actionable Diagnostics**: Upgrading from legacy `<= 2.18.0` installs stages a compatible uninstaller in a temporary directory instead of modifying the existing installation in place; if a running process or locked file still blocks removal, the installer preserves the current installation and displays the exact blocking process name/PID/path or locked file path.
- **Refreshed Built-In Model Catalog (#395, #397)**: Updated default image and text model presets across major providers, added `MiniMax-M3.1-Flash` to MiniMax presets, added automatic migration from retired defaults, and capped static provider presets to at most 3 curated models per provider.
```
</details>

---
### 📦 [RSSNext/Folo](https://github.com/RSSNext/Folo)
`⭐ Stars: 39,435` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [desktop/v1.18.0](https://github.com/RSSNext/Folo/releases/tag/desktop/v1.18.0) (2026-11-15)`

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
`⭐ Stars: 51,965` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [0.33.0](https://github.com/roboflow/supervision/releases/tag/0.33.0) (2026-12-06)`

> **简介**：我们为您编写可重复使用的计算机视觉工具。 💜

**💡 核心亮点更新 (中文)**：
- **检测融合**合并框、定向框和掩模的整体或测试时增强结果。
- **推理解析** 在运行空间中调整大小不匹配的紧凑掩码的大小，在 20 掩码基准测试中速度提高 2.7 倍到 37 倍，并保持本机定向框响应的有序角和标题。
- 彩色语义分割图，并将每个类别分成每个补丁的一个检测。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# v0.33.0: Detection fusion and faster Inference parsing

## 📋 Summary

Combine boxes from several models directly on `sv.Detections`, and parse Inference responses faster and in more detail.

- **Detection fusion** merges ensemble or test-time augmentation results, for boxes, oriented boxes and masks.
- **Inference parsing** resizes size-mismatched compact masks in run space, 2.7× to 37× faster in a 20-mask benchmark, and keeps ordered corners and headings of native oriented-box responses.
- Colour semantic-segmentation maps and split each class into one detection per patch.
- Measure and draw joint angles from key points.
- Build detection datasets one image at a time.
- Drawing and annotating on array views copies far less of the frame.

Check the migration guide before upgrading. It covers scheduled removals, the `sv.OverlapFilter.NONE` value change, native oriented-box parsing and deprecated imports.

## ✨ Spotlights / highlights

### 🤝 Detection fusion

Weighted Box Fusion works directly on `sv.Detections`. Use `fuse` with one input per model or augmentation pass. For detections already merged into one input, pass `sources` and `num_models` to `with_fusion`. Without `sources`, `num_models` rescales confidence based on the number of detections in each cluster. `source_weights` controls each source's contribution, and `can_seed` marks which detections may start a cluster. Pass `return_groups=True` to get the fused detections and their input rows from on
```
</details>

---
### 📦 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)
`⭐ Stars: 36,405` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.19.34](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.34) (2026-11-11)`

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
### 📦 [unslothai/unsloth](https://github.com/unslothai/unsloth)
`⭐ Stars: 81,853` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) (2026-12-04)`

> **简介**：用于运行和训练法学硕士和扩散模型的本地 UI。支持 GGUF、MLX、Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等。

**💡 核心亮点更新 (中文)**：
- **运行 Qwen4-35B-A3B**：具有视觉 + 1M 上下文。 Unsloth 自动设置印迹以获得最佳性能。 [指南](https://unsloth.ai/docs/models/qwen4)
- **Qwen4 修复** MLX 视觉支持 + Mac 修复、Windows 修复、训练修复、默认保留思维
- **新引擎**：适用于 EXL3 型号的 ExLlamaV3 和适用于 GGUF 的 Strata

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.

Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.

## Highlights

- **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
- **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
- **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
- **Top Qwen4 GGUF performance**: `UD-Q4_K_XL` scores 95.0% top-1% in our quant evaluation. MTP is enabled.
- **Train on GGUFs**: Train a LoRA on a downloaded GGUF, then chat with the adapter

## Qwen4-35B-A3B

- Run Qwen4-35B-A3B, a 35B MoE model with 3B active parameters, vision and 1M tokens of context, in Unsloth Desktop on Windows, macOS and Linux or with the latest llama.cpp. [Guide](https://unsloth.ai/docs/models/qwen4) | [GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
- The smallest quant needs about 9.3 GB of RAM and VRAM, and 4-bit about 24.1 GB. Unsloth keeps the engram in RAM when there is room and moves it to SSD when memory is tight.
- Quants range from `UD-IQ1_S`, a 20.8 GB download, to `UD-Q8_K_XL` at 60.6 GB. Our 4-bit GGUF scores 95.0% on our accuracy tests vs 9
```
</details>

---
### 📦 [arc53/DocsGPT](https://github.com/arc53/DocsGPT)
`⭐ Stars: 18,403` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [1.2.0](https://github.com/arc53/DocsGPT/releases/tag/1.2.0) (2026-11-24)`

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
`⭐ Stars: 86,489` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.3.7](https://github.com/lobehub/lobehub/releases/tag/v2.3.7) (2026-12-03)`

> **简介**：🤯 LobeHub - 您团队中的超级代理。将超级代理添加到您的团队已使用的聊天中。他们自己承担工作，并且每周都会变得更好。

**💡 核心亮点更新 (中文)**：
- **代理运行 API** — 开始异步运行，通过 SSE 跟踪其状态，然后取消、引导、应答干预或从您自己的代码发送工具结果。您可以将上下文添加到运行中并在运行中替换它，并为每个调用设置“reasoningEffort”、“toolChoice”或不同的模型。 （#23253、#24103、#24296、#24298、#24125）
- **代理的云计算机** — 选择新代理在创建时运行的位置，包括云主机。云计算机在设备设置和选择器中拥有自己的标签，休眠的计算机会显示唤醒提示，而不是默默地失败。 （＃24150，＃24245，＃24289，＃24268，＃24325）
- **主题中的 A2UI 卡片** — 客服人员可以使用交互式卡片进行答复，并可以通过 Webhook 和任务交付在回复之外张贴卡片。外部运行时使用“lh 卡渲染”渲染相同的卡。 （#23825、#23867、#23874）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Release v2.3.7

From PR #24338: https://github.com/lobehub/lobehub/pull/24338

# 🚀 LobeHub Release (20261203)

**Release Date:** December 3, 2026  
**Since v2.3.6:** 374 merged PRs · 14 contributors

> Agents can now run on cloud machines, post cards into Channels, and be driven from outside LobeHub through a full runs API. Chats also stay fresher with less polling.

---

## ✨ Highlights

- **Agent Runs API** — Start runs asynchronously, follow their status over SSE, then cancel, steer, answer interventions or send tool results from your own code. You can add context to a run and replace it mid-run, and set `reasoningEffort`, `toolChoice` or a different model per call. (#23253, #24103, #24296, #24298, #24125)
- **Cloud machines for Agents** — Choose where a new Agent runs while you create it, including a cloud host. Cloud machines get their own label in device settings and pickers, and a sleeping machine shows a wake hint instead of failing silently. (#24150, #24245, #24289, #24268, #24325)
- **A2UI cards in topics** — Agents can answer with interactive cards, and can post cards outside their reply through webhook and Task delivery. External runtimes render the same cards with `lh card render`. (#23825, #23867, #23874)
- **Push instead of polling** — Channels, the inbox badge and Agent runs now update from gateway push. The desktop app stops polling while its window is hidden. (#24185, #24191, #24194, #24152)
- **Fewer surprise cache misses** — Before a long chat would re-
```
</details>

---
### 📦 [hiddify/hiddify-app](https://github.com/hiddify/hiddify-app)
`⭐ Stars: 34,861` &nbsp;|&nbsp; `💻 语言: Dart` &nbsp;|&nbsp; `🏷️ 最新版本: [v5.9.15](https://github.com/hiddify/hiddify-app/releases/tag/v5.9.15) (2026-11-19)`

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
`⭐ Stars: 6,807` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.26.9](https://github.com/Dooy/chatgpt-web-midjourney-proxy/releases/tag/v2.26.9) (2026-11-22)`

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
`⭐ Stars: 30,157` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.18.0](https://github.com/labring/FastGPT/releases/tag/v4.18.0) (2026-12-05)`

> **简介**：FastGPT 是一个建立在法学硕士基础上的知识平台，提供一整套开箱即用的功能，例如数据处理、RAG 检索和可视化 AI 工作流程编排，让您轻松开发和部署复杂的问答系统，无需进行大量设置或配置。

**💡 核心亮点更新 (中文)**：
* chore(deploy): 同步 V4.17.3 部署镜像与中英文发布文档 by  in https://github.com/labring/FastGPT/pull/8211
* chore(memory): simplify WorkflowMemoryState lifecycle and add nested runtime scoping by  in https://github.com/labring/FastGPT/pull/8167
* fix(i18n): 繁体翻译为空字符串时不再阻断简体中文回退 by  in https://github.com/labring/FastGPT/pull/8212

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 升级指南

> 完整图文说明、兼容细节与分步升级手册请见产品文档：[V4.18.0 更新说明](https://doc.fastgpt.cn/docs/self-host/upgrading/4-18/4180)

### 镜像更新

- 更新 fastgpt-app（FastGPT 主服务）镜像 tag: v4.18.0
- 更新 fastgpt-plugin 镜像 tag: v1.3.0
- 更新 fastgpt-code-sandbox 镜像 tag: v5.0.2
- 更新 aiproxy 镜像 tag: v0.8.1（使用渠道批量导入模型或缓存计费监控统计时）
- 使用 PostgreSQL 向量库且 `pgvector < 0.8.0` 时，升级至 `0.8.0+` 对应大版本镜像（如已有 PG 15 数据卷可升至 `pgvector/pgvector:0.8.7-pg15`，勿直接切 PG 18），启动后执行 `ALTER EXTENSION vector UPDATE;`
- 启用 Agent 沙盒时，需同步更新以下配套镜像：
  - fastgpt-agent-sandbox（含自定义派生镜像）、fastgpt-agent-sandbox-root 镜像 tag: v0.5.0
  - fastgpt-agent-sandbox-proxy 镜像 tag: v0.5.0
  - fastgpt-agent-volume-manager 镜像 tag: v0.5.0
  - opensandbox/server、opensandbox/execd、opensandbox/egress 镜像 tag: release-1.2.1

### 重要与配置说明

- **升级前提与停机窗口**：请先在 4.17.x 完成所需历史迁移再升级；4.18.0 涉及系统配置迁移、文档级训练队列切换、向量库原生全文迁移及 OpenSandbox 升级，不支持与 4.17.x 混跑，升级前请备份 MongoDB 与对象存储数据。
- **配置管理中心与 `config.json` 移除**：原 `config.json` 已移除，多数业务/子服务配置迁入管理后台「系统配置」统一维护（支持首次启动挂载 `/app/defaultConfig.json` 初始化），仅保留基础设施及启动必需环境变量；`SYNC_INDEX` 与旧版流式恢复生成中参数已下线。
- **商业版环境变量**：必须显式配置 `TEAM_MODE`（`single` / `multi` / `sync`，`sync` 模式需配置 `EXTERNAL_USER_SYSTEM_BASE_URL`）；旧版 `TRANSFER_RESOURCE_ON_MEMBER_LEAVE` 与独立注册接口 `/api/proApi/support/user/account/register/emailAndPhone` 已下线。
- **沙盒与外部兼容性**：沙盒统一升级为 `OpenSandbox`（`release-1.2.1`），下线 `sealosdevbox` 及其他历史沙盒；`piAgent` 引擎及 `AGENT_ENGINE` 已下线，统一使用内置 `fastAgent`；`GET /api/support/openapi/health` 改用 `Authorization: Bearer <apiKey>`；`chatId` 上限统一为 `1024` 字符；默认部署模板切换对象
```
</details>

---
### 📦 [yihong0618/bilingual_book_maker](https://github.com/yihong0618/bilingual_book_maker)
`⭐ Stars: 9,980` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.3.4](https://github.com/yihong0618/bilingual_book_maker/releases/tag/v1.3.4) (2026-12-06)`

> **简介**：使用人工智能翻译制作双语 epub 书籍

**💡 核心亮点更新 (中文)**：
*修复（openai）：将截止结构化批次发送到梯子，而不是通过https://github.com/yihong0618/bilingual_book_maker/pull/590重试
*修复：每条路线的恢复、拒绝、钥匙和重复使用； --to-epub 在另一个端点上继续 https://github.com/yihong0618/bilingual_book_maker/pull/593

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* fix(openai): send a cut-off structured batch to the ladder, not the retry by @Podwarden in https://github.com/yihong0618/bilingual_book_maker/pull/590
* fix: resume, refusals, keys and reuse on every route; --to-epub continues on another endpoint by @pc418 in https://github.com/yihong0618/bilingual_book_maker/pull/593

## New Contributors
* @Podwarden made their first contribution in https://github.com/yihong0618/bilingual_book_maker/pull/590

**Full Changelog**: https://github.com/yihong0618/bilingual_book_maker/compare/v1.3.3...v1.3.4
```
</details>

---
### 📦 [1Panel-dev/1Panel](https://github.com/1Panel-dev/1Panel)
`⭐ Stars: 37,611` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.1](https://github.com/1Panel-dev/1Panel/releases/tag/v2.5.1) (2026-11-12)`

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
`⭐ Stars: 29,256` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v7.0.0](https://github.com/invoke-ai/InvokeAI/releases/tag/v7.0.0) (2026-12-06)`

> **简介**：Invoke 是一款领先的创意引擎，它使用图像和视频生成模型，使专业人士、艺术家和爱好者能够使用最新的人工智能驱动技术生成和创建视觉媒体。该解决方案提供了业界领先的应用程序接口，并作为多个商业产品的基础。

**💡 核心亮点更新 (中文)**：
- **v7 需要 Python 3.12。** 不再支持 Python 3.11。启动器会为您处理这个问题。
- **新界面是默认的。** 如果需要旧界面，请使用 `--web-legacy` 启动 Invoke，但要注意旧版前端并不支持 v7 的所有新功能，并且某些旧功能可能不再按预期工作。
- **默认情况下登录。** 第一次打开 Invoke 时，系统会要求您创建管理员帐户。请参阅[注意事项](#-cautions-before-you-upgrade-from-v6) 了解如何关闭它。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
> [!CAUTION]
> **Upgrading from v6? Please read the [cautions before you upgrade](#-cautions-before-you-upgrade-from-v6) first.** v7 upgrades your database in a way v6 can't read, and sign-in is now on by default.

# Welcome to InvokeAI 7

**InvokeAI 7** is the biggest release we've ever made: about 790 pull requests and 4,700 commits since v7 split from v6, four alphas, three betas, a release candidate, and more late nights than anyone involved will admit to. If we listed everything that changed you'd be scrolling until next Tuesday, so here are the highlights. The full documentation for v7 lives at **[invoke.ai](https://invoke.ai/)**, and the v6 docs have moved to **[v6.invoke.ai](https://v6.invoke.ai/)**.

Before you start, three practical notes:

- **v7 needs Python 3.12.** Python 3.11 is no longer supported. The Launcher handles this for you.
- **The new interface is the default.** If you need the old one, start Invoke with `--web-legacy`, but be aware that the legacy front end does not support all of v7's new features, and some of the old features may no longer work as expected.
- **Sign-in is on by default.** The first time you open Invoke you'll be asked to create an administrator account. See the [cautions](#-cautions-before-you-upgrade-from-v6) for how to turn it off.

---

## 🗂️ Projects: wander off and come back

You can now start something new without the nagging feeling that you're about to lose what you were working on. Everything lives in a **
```
</details>

---
### 📦 [eosphoros-ai/DB-GPT](https://github.com/eosphoros-ai/DB-GPT)
`⭐ Stars: 20,378` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.8.3](https://github.com/eosphoros-ai/DB-GPT/releases/tag/v0.8.3) (2026-11-17)`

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
`⭐ Stars: 39,673` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.23.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.23.1) (2026-12-06)`

> **简介**：一个开源引擎，可将连续的内容流转化为搜索和监控。持久摄取、混合搜索、警报以及格式、模型和业务规则的插件。

**💡 核心亮点更新 (中文)**：
* **explorer:** 停止在查询更改时重新加载构面，并从文本结果中排除照片 ([#4339](https://github.com/The-Vibe-Company/quivr/issues/4339)) ([7bee4c0](https://github.com/The-Vibe-Company/quivr/commit/7bee4c0d7f58a2e3a07735332b3e803b50152667))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [2.23.1](https://github.com/The-Vibe-Company/quivr/compare/v2.23.0...v2.23.1) (2026-12-06)


### Bug Fixes

* **explorer:** stop reloading facets on query changes and exclude photos from text results ([#4339](https://github.com/The-Vibe-Company/quivr/issues/4339)) ([7bee4c0](https://github.com/The-Vibe-Company/quivr/commit/7bee4c0d7f58a2e3a07735332b3e803b50152667))

---
This PR was generated with [Release Please](https://github.com/googleapis/release-please). See [documentation](https://github.com/googleapis/release-please#release-please).

<!-- This is an auto-generated description by cubic. -->
```
</details>

---
### 📦 [langgenius/dify](https://github.com/langgenius/dify)
`⭐ Stars: 162,560` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [1.20.0](https://github.com/langgenius/dify/releases/tag/1.20.0) (2026-11-18)`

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
`⭐ Stars: 25,108` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.80](https://github.com/nextai-translator/nextai-translator/releases/tag/v0.6.80) (2026-12-06)`

> **简介**：基于 ChatGPT API 的划词翻译浏览器插件和跨平台桌面端应用    -    Browser extension and cross-platform desktop application for translation based on ChatGPT API.

**💡 核心亮点更新 (中文)**：
- 浏览器扩展：按翻译图标会保留页面选择，因此 Ctrl+C 仍会复制它 (#2008)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
v0.6.80

- Browser extension: pressing the translate icon keeps the page selection, so Ctrl+C still copies it (#2008)
```
</details>

---
### 📦 [langchain-ai/langchain](https://github.com/langchain-ai/langchain)
`⭐ Stars: 150,468` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [langchain-core==1.9.2](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.2) (2026-12-07)`

> **简介**：代理工程平台。

**💡 核心亮点更新 (中文)**：
自 langchain-core==1.9.1 以来的变化

版本（核心）：1.9.2（42297）
测试（核心）：等待每个批次运行在批次取消测试中结束（42298）
修复（核心）：取消“ainvoke”时结束聊天模型运行（42294）

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Changes since langchain-core==1.9.1

release(core): 1.9.2 (#42297)
test(core): wait for every batch run to end in the abatch cancellation test (#42298)
fix(core): end chat model runs when `ainvoke` is cancelled (#42294)
```
</details>

---
### 📦 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)
`⭐ Stars: 188,327` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [autogpt-platform-beta-v0.12.2](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.2) (2026-12-02)`

> **简介**：AutoGPT 为您提供一支由 AI 专家组成的团队，负责研究、内容、销售和运营。使用具有您自己的基础设施和模型访问权限的托管平台或自托管平台。

**💡 核心亮点更新 (中文)**：
- **#16861** - 奥托通过固定的操作集驱动桌面浏览器（通过
- **#17450** - 移动聊天操作、专家管理、日常通知、本机连接、设置和分析（通过
- **#17641** - 选择从编辑器运行聊天的位置（通过

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 🔥 What's New?

### New Features
- **#16861** - Otto drives the desktop browser through a fixed action set (by @kcze)
- **#17450** - Mobile chat actions, expert management, routine notices, native connects, settings and analytics (by @0ubbe)
- **#17641** - Choose where a chat runs from the composer (by @ntindle)
- **#17539** - Build the Local PC companion as a download that needs no Python (by @ntindle)
- **#17542** - Install the Local PC companion with one command (by @ntindle)
- **#17643** - Show the daemon's state on this computer, and allow it to be paused (by @ntindle)
- **#16363** - Post a daily alert listing API activity by accounts without a plan (by @Pwuts)
- **#17428** - Add Fireflies to the MCP catalog (by @ntindle)

### Enhancements
- **#15472** - Log OpenRouter generation provider and timing (by @ntindle)
- **#15536** - Add optional OpenRouter provider ordering for Claude (by @ntindle)
- **#15791** - Add opt-in Supabase session pooling (by @ntindle)

### UI/UX Improvements
- **#17386** - Move radius, shadow, layer and motion values into token files (token pipeline 1/13) (by @Abhi1992002)
- **#17387** - Fix colour leaks on roles, add a canary look and a checker for unattached styles (token pipeline 2/13) (by @Abhi1992002)
- **#17388** - Every shadow now comes from a named step in shape.css (token pipeline 3/13) (by @Abhi1992002)
- **#17389** - Named stacking layers and shell sizes now come from shape.css (token pipeline 4/13) (by @Abhi199200
```
</details>

---
### 📦 [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut)
`⭐ Stars: 9,017` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.5.3](https://github.com/rockbenben/ChatGPT-Shortcut/releases/tag/v4.5.3) (2026-12-04)`

> **简介**：Stop writing prompts from scratch — a searchable prompt library for ChatGPT, Claude, Gemini and Cursor · Русский 한국어 العربية हिन्दी ไทย ｜ 别再从头写提示词：现成的拿来就用，好用的收进自己的库

**💡 核心亮点更新 (中文)**：
- **复制前填写提示变量。** 单击提示中突出显示的“[占位符]”可跳转到其字段。预览会在您键入时更新，并且复制按钮包含您输入的值。这适用于提示对话框以及官方和社区提示页面。
- **在较小的屏幕上浏览和过滤。** 主页和“我的空间”的布局焕然一新，为手机上的搜索和过滤提供了更多空间。通过键盘或触摸可以更轻松地使用搜索、过滤器和卡片操作。
- **保持收藏夹同步。** 添加或删除收藏夹会更新主页卡及其顺序。当您滚动时，筛选结果会批量加载。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### What's new

- **Fill in prompt variables before copying.** Click a highlighted `[placeholder]` in a prompt to jump to its field. The preview updates as you type, and the copy button includes the values you entered. This works in the prompt dialog and on official and community prompt pages.
- **Browse and filter on smaller screens.** The homepage and My Space have a refreshed layout, with more room for search and filters on phones. Search, filters, and card actions are easier to use with a keyboard or touch.

### Fixes and performance

- **Keep favorites in sync.** Adding or removing a favorite updates the homepage cards and their order. Filtered results load in batches as you scroll.
- **Load community prompts sooner.** The community list now shows 16 prompts per page. On prompt detail pages, the prompt can load before comments start loading.
- **Recover from failed email sign-in links.** Expired or already-used links show a clear message and a way to return to sign-in. Temporary refresh failures preserve cached My Space data.

---

### 新增与改进

- **填好提示词变量再复制。** 点击正文中高亮的 `[占位符]` 即可跳到相应输入框，输入时实时预览，复制时自动带上已填写的内容。提示词弹窗、官方详情页和社区详情页均支持。
- **在手机上更方便地浏览和筛选。** 首页和个人空间调整了布局，为窄屏上的搜索和筛选留出更多空间，键盘和触屏也更容易操作搜索、筛选和卡片按钮。

### 修复与性能

- **同步首页收藏。** 添加或取消收藏后，首页卡片和排序会随之更新。筛选结果随滚动分批加载。
- **更快看到社区提示词。** 社区列表现在每页显示 16 条。详情页可先加载提示词正文，再加载评论。
- **更容易从邮件登录失败中恢复。** 登录链接过期或已使用时，页面会显示提示并提供返回登录的入口。个人空间数据遇到临时刷新失败时会保留缓存。

[Full Changelog](https://github.com/rockbenben/ChatGPT-Shortc
```
</details>

---
### 📦 [pionxzh/chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter)
`⭐ Stars: 2,939` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [userscript-v2.40.3](https://github.com/pionxzh/chatgpt-exporter/releases/tag/userscript-v2.40.3) (2026-12-03)`

> **简介**：导出并分享您的 ChatGPT 对话历史记录

**💡 核心亮点更新 (中文)**：
* 嵌入使用文件服务指针的旧对话中的图像 ([#431](https://github.com/pionxzh/chatgpt-exporter/issues/431)) ([3cb8dbf](https://github.com/pionxzh/chatgpt-exporter/commit/3cb8dbf7ed8ec1ca48fb4c438f82a9ac9705000b))
* 在交互式回复中显示图像轮播 ([#431](https://github.com/pionxzh/chatgpt-exporter/issues/431)) ([33b8e4e](https://github.com/pionxzh/chatgpt-exporter/commit/33b8e4e98c12dee4d7c3d2bc9e0abda49599311e))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [2.40.3](https://github.com/pionxzh/chatgpt-exporter/compare/userscript-v2.40.2...userscript-v2.40.3) (2026-12-03)


### Bug Fixes

* embed images from older conversations that use file-service pointers ([#431](https://github.com/pionxzh/chatgpt-exporter/issues/431)) ([3cb8dbf](https://github.com/pionxzh/chatgpt-exporter/commit/3cb8dbf7ed8ec1ca48fb4c438f82a9ac9705000b))
* show image carousels in interactive replies ([#431](https://github.com/pionxzh/chatgpt-exporter/issues/431)) ([33b8e4e](https://github.com/pionxzh/chatgpt-exporter/commit/33b8e4e98c12dee4d7c3d2bc9e0abda49599311e))
```
</details>

---
### 📦 [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent)
`⭐ Stars: 48,269` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [2.3.0](https://github.com/zhayujie/CowAgent/releases/tag/2.3.0) (2026-11-26)`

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
`⭐ Stars: 2,540` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [20261108](https://github.com/lxhao61/integrated-examples/releases/tag/20261108) (2026-11-08)`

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
`⭐ Stars: 22,556` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.5.44](https://github.com/mack-a/v2ray-agent/releases/tag/v3.5.44) (2026-12-03)`

> **简介**：Xray、Tuic、hysteria2、sing-box 八合一一键脚本

**💡 核心亮点更新 (中文)**：
- 添加落地机时可一并创建分流规则，编辑时同步更新所选规则的入站和账号
- 修复 sing-box 合并配置后重复生成同一条分流规则的问题
- 保存时自动清理残留锁，卸载时同时清除节点、规则、备份和临时文件

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
fix(脚本): 同步 SOCKS5 落地机与分流规则

- 添加落地机时可一并创建分流规则，编辑时同步更新所选规则的入站和账号
- 修复 sing-box 合并配置后重复生成同一条分流规则的问题
- 保存时自动清理残留锁，卸载时同时清除节点、规则、备份和临时文件
- 修复hy2没有tag的问题
```
</details>

---
### 📦 [electerm/electerm](https://github.com/electerm/electerm)
`⭐ Stars: 15,800` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v6.3.6](https://github.com/electerm/electerm/releases/tag/v6.3.6) (2026-12-07)`

> **简介**：免费开源终端/ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice客户端(Linux, Mac, Windows, Android, HarmonyOS, iOS)

**💡 核心亮点更新 (中文)**：
- SFTP：下载文件时支持通过右键菜单选择目标文件夹
- SSH书签可以继承远程区域设置
- 提议将提示的 SSH 密码保存到其书签中

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### Major updates

- Improve sftp/tzsz/rzsz file transfer speed
- Publish electerm releases to Fedora Copr (#4921)

### New features/UI/Updates

- SFTP: support choose the destination folder when downloading a file from the right-click menu by @NginxL
- SSH bookmarks can inherit the remote locale
- Offer to save a prompted SSH password to its bookmark
- Keep the terminal search box below the active session toolbar

### Bug fixes

- Fix the tab long-press menu on touch devices

-----

### 重大更新

- 提升 sftp/tzsz/rzsz 文件传输速度
- electerm 发布到 Fedora Copr (#4921)

### 新功能/界面/更新

- SFTP：右键下载文件时支持选择目标文件夹，感谢 @NginxL
- SSH 书签可继承远程系统的语言环境
- SSH 提示输入密码时，可将其保存到书签
- 终端搜索框保持在活动会话工具栏下方

### 问题修复

- 修复触屏设备上标签长按菜单的问题

-------
Download下载: [https://electerm.org](https://electerm.org)
```
</details>

---
### 📦 [pbatard/rufus](https://github.com/pbatard/rufus)
`⭐ Stars: 38,621` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [v4.16](https://github.com/pbatard/rufus/releases/tag/v4.16) (2026-11-17)`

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
`⭐ Stars: 33,925` &nbsp;|&nbsp; `💻 语言: Dart` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.1.1](https://github.com/qier222/YesPlayMusic/releases/tag/v3.1.1) (2026-12-01)`

> **简介**：您的所有音乐尽在一台精致的播放器中。适用于 macOS、Windows 和 Linux 的开源桌面音乐播放器 - 具有插件支持。

**💡 核心亮点更新 (中文)**：
- **Dock 封面**（macOS）：播放时 Dock 图标变成当前专辑封面，裁成和应用图标一致的圆角形状；暂停或没有封面时立刻恢复应用图标，可在设置里关闭
- **8 种新语言**：应用和官网新增印尼语、意大利语、荷兰语、波兰语、葡萄牙语、泰语、土耳其语、越南语
- **Windows ARM64**：Surface Pro X 等 Windows on ARM 设备现在有原生安装包和便携包，带独立的自动更新通道

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## YesPlayMusic 3.1.1

### ✨ 新功能

- **Dock 封面**（macOS）：播放时 Dock 图标变成当前专辑封面，裁成和应用图标一致的圆角形状；暂停或没有封面时立刻恢复应用图标，可在设置里关闭
- **8 种新语言**：应用和官网新增印尼语、意大利语、荷兰语、波兰语、葡萄牙语、泰语、土耳其语、越南语

### 🖥️ 系统集成

- **Windows ARM64**：Surface Pro X 等 Windows on ARM 设备现在有原生安装包和便携包，带独立的自动更新通道
- **macOS 新窗口样式**：应用改用 macOS SDK 27 构建，采用新版系统的窗口外观

### 💡 改进

- **预载扩大**：后台提前下载队列后面 3 首的完整音频（正在播放的优先），并为之后 5 首提前准备歌词和封面取色，连续切歌几乎不用等
- **后台运行默认开启**：「关闭窗口后继续在后台运行」现在默认开启，之前手动关过的设置保持不变
- **侧边栏图标半透明**：专辑页里图标能透出底下的封面颜色，更融入背景
- **评论区排版**：评论区收窄到 570，评论数在拥挤时省略，「写评论」按钮始终对齐内容右缘

### 🐛 修复

- 修复菜单里用真实鼠标点击条目没有反应的问题
- 修复换歌时系统「正在播放」短暂保留上一张封面的问题
- 修复本地艺人名里不带空格的斜杠（如 AC/DC）被错误拆分的问题

---

## YesPlayMusic 3.1

3.1 来了！这次的主题是**更好听、更顺手**：无缝播放、音量均衡、睡眠定时、均衡器一次性配齐，Mac 上刘海也变成了迷你播放器，Windows 和 Linux 的系统集成也终于补齐，来看看都有什么 👇

### ✨ 新功能

- **无缝播放**：本地或已缓存的歌曲在结尾前提前接上下一首，专辑一口气听到底，不再有间隙
- **音量均衡**：让不同来源、不同响度的歌听起来一样响，可选按单曲、按专辑或智能模式（顺序听专辑时保留专辑原有的轻重对比）
- **睡眠定时**：正在播放页右上角「更多」菜单里设置，可选「播完当前这首」，结束前 20 秒音量缓缓淡出
- **均衡器**：设置里的 10 段均衡器，内置流行、摇滚、人声等预设，拖动实时生效
- **单曲循环**：循环按钮现在按 关闭 → 列表循环 → 单曲循环 三档切换
- **灵动岛**（macOS）：刘海处显示正在播放的歌和跳动的频谱，鼠标移上去展开迷你控制条，可在设置里关闭
- **自定义快捷键**：应用内和全局快捷键都能按自己的习惯改，冲突时会提示并一键替换，全局快捷键三个平台都能用
- **换歌通知**：切歌时弹出系统通知，带封面、歌名和艺人；默认开启，可在设置里关闭
- **歌单管理**：重命名、删除歌单，拖拽调整歌单内歌曲顺序；歌单、艺人、专辑卡片新增右键菜单
- **搜索建议**：搜索框下边输入边出建议；音乐库歌曲支持按标题、艺人、专辑排序和倒序，中文按拼音排列
- **缓存管理**：设置里可以限制缓存总大小（或不限），按图片、音频、API、封面取色分类清理；Windows 还可以更换缓存文件夹
- **音乐库默认页**：进音乐库先看到歌曲、专辑、歌单还是艺人，可以在设置里选
- **滚动位置记忆**：返回上一页时回到你刚才浏览的位置
- **窗口位置记忆**：完全退出再打开，窗口还在原来的位置和大小；外接
```
</details>

---
### 📦 [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD)
`⭐ Stars: 36,213` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [26.3](https://github.com/FreeCAD/FreeCAD/releases/tag/26.3) (2026-12-03)`

> **简介**：FreeCAD 的官方源代码，一个免费的开源多平台 3D 参数化建模器。

**💡 核心亮点更新 (中文)**：
- **核心**：可以同时编辑多个文档，每个文档都有自己的任务和撤消/重做堆栈，重新计算在后台运行并且是细粒度的，因此大型模型保持响应，并且表达式编辑器中的自动完成现在使用模糊匹配。
- 用于体积、质量、密度、表面积、重心和惯性的新**质量属性**命令，具有材料感知结果。
- **零件设计**：参数化特征去除、孔、点、路径和圆形图案上的修饰螺纹、垫、型腔、孔、旋转和凹槽的起始偏移、减材特征的常见操作以及创建新草图时的附件对话框。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 🎉 **FreeCAD 26.3** is out!

*This is the first release on our new schedule of three releases per year with calendar-based version numbers, so 26.3 follows 1.1: nothing was skipped and nothing was renamed. The next release will be 27.1.*

### Highlights:

- **Core**: Multiple documents can be edited at the same time, each with its own tasks and undo/redo stack, recomputes run in the background and are fine-grained so large models stay responsive, and autocompletion in the expression editor now uses fuzzy matching.
- A new **Mass Properties** command for volume, mass, density, surface area, center of gravity and inertia, with material-aware results.
- **Part Design**: parametric Defeaturing, cosmetic threads on holes, point, path and circular patterns, start offsets for Pad, Pocket, Hole, Revolution and Groove, a Common operation for subtractive features, and the attachment dialog when creating a new sketch.
- **Sketcher**: a text tool (experimental), dimensioning directly against model edges outside the sketch, reliable internal faces for overlapping geometry, and constraints less prone to flipping
- **Assembly**: Snapshots, Rigid Group joints, link arrays, video export for simulations, and dragging without a grounded component.
- **CAM**: 3+2 indexed machining on tilted work planes, a machine library and editor with machine-based post processing, new Planar and Rotary Surface operations, a feeds and speeds helper, a redesigned Job panel, and the simulator as a p
```
</details>

---
### 📦 [pymumu/smartdns](https://github.com/pymumu/smartdns)
`⭐ Stars: 11,502` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [Release48.5](https://github.com/pymumu/smartdns/releases/tag/Release48.5) (2026-11-20)`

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
`⭐ Stars: 43,365` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v26.11.9](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9) (2026-11-09)`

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

### 📦 [onekb/OpenUU](https://github.com/onekb/OpenUU)
`⭐ Stars: 1,263` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.8.3](https://github.com/onekb/OpenUU/releases/tag/v0.8.3) (2026-12-07)`

> **简介**：暂无项目描述

**💡 核心亮点更新 (中文)**：
- **macOS 在登录时启动（`apps/macos/Sources/OpenUUApp/Shared/LaunchAtLoginManager.swift`、`App/OpenUUApp.swift`、`Views/SettingsAndNetworkViews.swift`）**：
- 在由 `SMAppService.mainApp` 提供支持的 **设置** 中添加了本机 **在登录时启动** 支持（具有 `.requiresApproval` 状态检测和 **系统设置→登录项** 的快速快捷方式），自动回退到 `~/Library/LaunchAgents/ren.onekb.openuu.autostart.plist` 以进行非捆绑或临时构建。
- **跨平台“启动时自动启动主机模式”（macOS 和 Windows，所有 10 种语言）**：

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
### English

#### 🚀 Launch at Login & Auto-Start Host Mode on Launch (macOS & Windows)
- **macOS Launch at Login (`apps/macos/Sources/OpenUUApp/Shared/LaunchAtLoginManager.swift`, `App/OpenUUApp.swift`, `Views/SettingsAndNetworkViews.swift`)**:
  - Added native **Launch at Login** support in **Settings** powered by `SMAppService.mainApp` (with `.requiresApproval` state detection and a quick shortcut to **System Settings → Login Items**), automatically falling back to `~/Library/LaunchAgents/ren.onekb.openuu.autostart.plist` for unbundled or ad-hoc builds.
- **Cross-platform "Auto-Start Host Mode on Launch" (macOS & Windows, all 10 languages)**:
  - Placed a dedicated **Auto-Start Host Mode on Launch** toggle directly beneath **Launch at Startup / Login** on both macOS and Windows.
  - **macOS**: Automatically enables Host Mode on app launch once required Screen Recording (or Direct Window Capture) and Accessibility permissions are granted, making unattended Macs ready for remote control right after login.
  - **Windows (System Service & Standalone/Portable modes)**: Works in both modes — controls whether `OpenUUService` automatically brings up the `SYSTEM` Host worker on startup, or automatically starts Host Mode when launching `OpenUU.exe` in standalone/portable mode.
- **Unified Windows Launch-at-Startup control (`apps/windows/OpenUUApp/Service/WindowsServiceManager.cs`, `App/AppState.cs`, `Views/MainWindow.xaml`)**:
  - Added an explicit **Launch at Startup** toggle above
```
</details>

---
### 📦 [Reukix/Reloc](https://github.com/Reukix/Reloc)
`⭐ Stars: 5,019` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.7](https://github.com/Reukix/Reloc/releases/tag/v1.0.7) (2026-11-29)`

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
`⭐ Stars: 49,774` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.1](https://github.com/storytold/craft-anything/releases/tag/v0.6.1) (2026-11-12)`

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
`⭐ Stars: 165` &nbsp;|&nbsp; `💻 语言: Shell` &nbsp;|&nbsp; `🏷️ 最新版本: [2026.12.06-22/57_arm_cortex-a15_neon-vfpv4](https://github.com/kenzok8/compile-package/releases/tag/2026.12.06-22/57_arm_cortex-a15_neon-vfpv4) (2026-12-06)`

> **简介**：small-package仓库，每日更新插件编译

**💡 核心亮点更新 (中文)**：
定时更新插件，推送发布 💤:

[下载链接] (https://dllkids.xyz/packages/arm_cortex-a15_neon-vfpv4/)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
定时更新插件，推送发布 💤:

[下载链接] (https://dllkids.xyz/packages/arm_cortex-a15_neon-vfpv4/)
```
</details>

---
### 📦 [jxxghp/MoviePilot](https://github.com/jxxghp/MoviePilot)
`⭐ Stars: 12,247` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.3.1](https://github.com/jxxghp/MoviePilot/releases/tag/v3.3.1) (2026-12-06)`

> **简介**：NAS媒体库自动化管理工具

**💡 核心亮点更新 (中文)**：
- **整理任务复核**：重新设计人工复核界面，支持搜索、按存储和执行步骤筛选，以及批量重新整理、确认完成或放弃任务；待处理与后台重试状态更清晰，批量操作可查看逐项失败原因。
- **综艺与衍生内容识别**：支持识别加更、纯享、抢鲜、花絮、番外等内容；“仅保留最新版本”按内容变体分别清理，衍生内容入库不再误计入正片订阅进度，重命名模板可使用 `{{variant}}` 标记。
- **订阅与搜索提速**：RSS 刷新和订阅搜索支持多站点并发，优化大量自定义识别词的处理；减少无法识别资源的重复查询和未变化缓存的重复写入，并加快整理历史统计与后台数据清理。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## 本次更新内容

- **整理任务复核**：重新设计人工复核界面，支持搜索、按存储和执行步骤筛选，以及批量重新整理、确认完成或放弃任务；待处理与后台重试状态更清晰，批量操作可查看逐项失败原因。
- **综艺与衍生内容识别**：支持识别加更、纯享、抢鲜、花絮、番外等内容；“仅保留最新版本”按内容变体分别清理，衍生内容入库不再误计入正片订阅进度，重命名模板可使用 `{{variant}}` 标记。
- **订阅与搜索提速**：RSS 刷新和订阅搜索支持多站点并发，优化大量自定义识别词的处理；减少无法识别资源的重复查询和未变化缓存的重复写入，并加快整理历史统计与后台数据清理。
- **订阅进度更准确**：修复并发更新导致下载进度丢失、个别失效订阅中断整轮信息刷新，以及单集资源更新后仍保留旧总集数的问题。
- **下载与存储兼容性**：前后端均支持远程 Windows 下载器的盘符路径及路径映射；修复多实例存储使用旧名称时的源文件清理问题，减少 FUSE 云盘重新挂载后整理任务被误拦截的情况。
- **搜索与推荐页面**：返回资源搜索页时保留近期搜索结果，后台刷新未找到资源时保留原有列表；修复快速切换页面后推荐卡片订阅、入库状态未恢复的问题。
- **失败记录处理**：未生成目标文件的失败整理记录可以正常删除，改善音乐整理失败后的任务收尾与重复恢复处理。
- **AI 助手记忆**：合并重复的记忆审核提案，已明确拒绝的相同提案不再反复出现，并及时读取外部修改后的记忆内容。

## 完整变更记录

- fix(download): support remote Windows save paths (#7733) by @jxxghp ([7e5130f](https://github.com/jxxghp/MoviePilot/commit/7e5130fd18edc3bc5692806668aa2acd41ce0bc0))
- fix(transfer): resolve storage aliases before source cleanup (#7736) by @jxxghp ([b32519d](https://github.com/jxxghp/MoviePilot/commit/b32519dd6e978dbe8540bf1642ab3f7e8d836638))
- feat(meta): 引入内容变体（content_variant）一等语义，隔离 latest 版本清理与订阅入库同步 (#7723) by @flipped0119 ([ecc01f5](https://github.com/jxxghp/MoviePilot/commit/ecc01f5592a4688d06108fe48cd57cfda0dc354b))
- fix(transfer): 兼容 FUSE 重挂载后的设备号变化 (#7741) by @jxxghp ([627f71e](https://github.com/jxxghp/MoviePilot/commit/627f71eebd107833e9ddd954e6fd7be713c373d5))
- fix(agent): deduplicate memory review proposals (#7743) by @jxxghp ([05077f3](https://github.com/jxxghp/MoviePilot/commit/05077f3b6555af6c177c0a85ef57243f
```
</details>

---
### 📦 [zbezj/HEU_KMS_Activator](https://github.com/zbezj/HEU_KMS_Activator)
`⭐ Stars: 44,803` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [65.0.1](https://github.com/zbezj/HEU_KMS_Activator/releases/tag/65.0.1) (2026-12-01)`

> **简介**：暂无项目描述

**💡 核心亮点更新 (中文)**：
更新日志：
[2026.12.01] v65.0.1 更新说明：
   1.修复将Office正式版识别成Preview版本的问题。
   2.修复报错array variable的问题。

   HEU_KMS_Activator_v65.0.1.exe
   MD5: A9452CD89BAE4B0B5C215D119CFD51DE
   SHA1: E64D035A49A34F9B8B5BD988BBB6E8545A3543D1
   SHA256: B5888345E28

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
更新日志：
[2026.12.01] v65.0.1 更新说明：
   1.修复将Office正式版识别成Preview版本的问题。
   2.修复报错array variable的问题。

   HEU_KMS_Activator_v65.0.1.exe
   MD5: A9452CD89BAE4B0B5C215D119CFD51DE
   SHA1: E64D035A49A34F9B8B5BD988BBB6E8545A3543D1
   SHA256: B5888345E288C6B592DA0DE6940E7ACC74BF86E977DA62831EB0EC2DA00F1ECF
   
[2026.11.25] v65.0.0 更新说明：
   1.增强Office许可证残留清理的逻辑，避免激活后弹出"检查此设备许可证状态时出现问题"的横幅提示。
   2.新增了一张壁纸。
   3.修复了一些文字描述性错误。
   
   文件:HEU_KMS_Activator_v65.0.0.exe
   MD5: EC18EA33A9DDCE1D70FFB1E661D2AB67
   SHA1: 732EE8486ECB51921220B560A1B86CBAD79F95A8
   SHA256: 721349E5FA4D32694F73053088259D0B7CCE4D84AEB667E2194D49F78EFA8E4C

解压密码：HEU168
微信公众号：HEU168
备用公众号：heu168yyds
```
</details>

---
### 📦 [LibreDWG/libredwg](https://github.com/LibreDWG/libredwg)
`⭐ Stars: 1,707` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [0.15](https://github.com/LibreDWG/libredwg/releases/tag/0.15) (2026-11-28)`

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
`⭐ Stars: 20,237` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.19.1](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1) (2026-11-21)`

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

### 📦 [CapSoftware/Cap](https://github.com/CapSoftware/Cap)
`⭐ Stars: 26,041` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [cap-v0.6.3](https://github.com/CapSoftware/Cap/releases/tag/cap-v0.6.3) (2026-11-11)`

> **简介**：开源 Loom 替代方案。精美、可共享的屏幕录制。

**💡 核心亮点更新 (中文)**：
- **按文字记录编辑** - 在编辑器中打开“文字记录”选项卡，然后通过编辑单词来编辑 Studio 录音。选择单词并按删除将其从视频中删除。剪切的单词保留在原位，删除后，只需单击一下即可将其恢复。单击一个单词即可跳转到该单词，或查找单词和短语并删除每个匹配项。这一切都在您的计算机上运行。
- **清理填充词和停顿** - 清理发现犹豫、重复的单词、错误的开头和填充短语。听一听，保留或删除它，或者一步将它们全部删除。暂停会将超过阈值的每个静音缩短到您选择的长度。
- **逐字转录** - 本地转录现在保留“嗯”、“呃”、重复单词和中断单词，并根据音频优化单词计时，以便剪切在单词之间干净地着陆。默认情况下，英文字幕会隐藏填充词，并在“字幕”选项卡中使用“显示填充词”切换按钮。字对齐器是一次性下载的，大小为 95 MB。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Cap 0.6.3 lets you edit a Studio recording by editing its transcript, adds Voice EQ to shape how your microphone sounds, and brings a Shape track for arrows, boxes and step badges. You can also mark moments while you record, and the editor gains more transitions, style presets and a preview speed control. The release includes more than 100 fixes and performance improvements.

## Features

- **Edit by transcript** - Open the Transcript tab in the editor and edit a Studio recording by editing its words. Select words and press Delete to cut them out of the video. Cut words stay in place, struck through, and one click brings them back. Click a word to jump to it, or find words and phrases and delete every match. It all runs on your computer.
- **Clean up filler words and pauses** - Clean up finds hesitations, repeated words, false starts and filler phrases. Listen to each one, keep or remove it, or remove them all in one step. Pauses shortens every silence longer than a threshold to the length you choose.
- **Verbatim transcription** - Local transcription now keeps "um", "uh", repeated words and cut-off words, and refines word timings against the audio so a cut lands cleanly between words. English captions hide filler words by default, with a Show Filler Words toggle in the Captions tab. The word aligner is a one-time 95 MB download.
- **Voice EQ** - Shape your microphone's tone clip by clip, from the Audio tab or a clip's menu. Start from Natural, Clear, Warm, Bright or Broadcas
```
</details>

---
### 📦 [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)
`⭐ Stars: 4,957` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.6.0](https://github.com/google-gemini/gemini-api-cli/releases/tag/v0.6.0) (2026-12-04)`

> **简介**：Gemini API 的（实验性）CLI

**💡 核心亮点更新 (中文)**：
* 将 `stream_function_call_arguments` 添加到 `GenerationConfig` ([4ead9fd](https://github.com/google-gemini/gemini-api-cli/commit/4ead9fde4747000fcd04da0f56c93bbdb0f47a6e))
* 将 `SystemInputStep` 添加到交互 API ([7c19270](https://github.com/google-gemini/gemini-api-cli/commit/7c1927033b92fdef68fdaa28e78314afd070d966))
* 将代理模板 (`client.agents.templates`) 和 `agents.update` 添加到 GenAI SDK ([3996165](https://github.com/google-gemini/gemini-api-cli/commit/399616531b6d3089ac63a79f8d3391eb7c15f9f2))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## [0.6.0](https://github.com/google-gemini/gemini-api-cli/compare/v0.5.1...v0.6.0) (2026-12-03)


### Features

* Add `stream_function_call_arguments` to `GenerationConfig` ([4ead9fd](https://github.com/google-gemini/gemini-api-cli/commit/4ead9fde4747000fcd04da0f56c93bbdb0f47a6e))
* Add `SystemInputStep` to the Interactions API ([7c19270](https://github.com/google-gemini/gemini-api-cli/commit/7c1927033b92fdef68fdaa28e78314afd070d966))
* add Agent Templates (`client.agents.templates`) and `agents.update` to the GenAI SDKs ([3996165](https://github.com/google-gemini/gemini-api-cli/commit/399616531b6d3089ac63a79f8d3391eb7c15f9f2))
* **cli:** support canonical environment runtime events and remove deprecated wire fields ([e4ca637](https://github.com/google-gemini/gemini-api-cli/commit/e4ca63761d7da8c2cb623febd9db0706c7fad3b3))
* **cli:** unframe SSE interaction errors and hint on agentic video rejections ([8c57edc](https://github.com/google-gemini/gemini-api-cli/commit/8c57edca258610a754e9bd166e8304bea224d278))

## Changelog
* e495b8849d901e1a3666d46c8b36d61117eae8fe Merge pull request #266 from google-gemini/release-please--branches--main
* c702fae53fa60f1afca8be7198e429ad9a8980c4 chore(main): release 0.6.0
* a5eeedfb2107b92fe46b112feb9ee97700d7ffbf ci(release): configure release-please and Copybara PR import for auto-releases
* 4ead9fde4747000fcd04da0f56c93bbdb0f47a6e feat: Add `stream_function_call_arguments` to `GenerationConfig`
* 8c57edca258610a754e9bd166e8304bea224d278 fe
```
</details>

---
### 📦 [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)
`⭐ Stars: 3,162` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.2.0](https://github.com/physicsdolphin/nv-uefi-unlocker/releases/tag/v2.2.0) (2026-11-30)`

> **简介**：适用于 Windows Linux Hackintosh 和所有 EFI 可启动系统 (Rust) 的 UEFI 预驱动程序 NVIDIA GPU 解锁器：SEC2 洗涤器 -> FWSEC/WPR2 -> 签名引导程序 -> V67 四写入负载，回读验证。在大多数 RTX 20 30 40 系列上经过验证。

**💡 核心亮点更新 (中文)**：
- **FWSEC 级（FWSEC-FALLBACK，[#89](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/89)/[#275](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/275)；rc5 并入自动族）**：失效发生在链最早的一级——FWSEC 点火（GSP 上建立 WPR2 的第一阶段）。触发指纹 = WPR2-never + 空窗残影 `0x1ffffe00/0` + `CPUCTL=0` + EXCI 低 16 位 `0x3ff`，含义 = **该机的 GSP Falcon FBIF→sysmem 孔径不送达**；动作 = 免 marker 单次函数级 FLR + BME 重臂 + **改走 VRAM staging** 重点火 FWSEC。
- **booter 级（STAGING-FALLBACK，[#74](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/74)/[#156](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/156)/[#191](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/191)）**：失效发生在后面的 booter 装载级——SEC2 从 ≥4GiB HIGH 带读宿主 DMA 的 WPR meta。触发 = 死于 `0x89`（第二次 magic 比对失败）且宿主侧 meta magic 完好 = **写已落盘、读未送达**（够不着的 HIGH 暂存带）；动作 = 单次**函数级 FLR + FWSEC 重点火 + 改走 LOW 带**重暂存再点火——rc2 修复重试载具：朴素的同轮 LOW 重试被 1e93 现场证伪（首轮 booter 跑完后引擎复位交不还 FBIF 写面，确定性 EIO），正确载具必须先 FLR 冷引擎。`0x91`（反向 sub-4GB 读锁，#16）与宿主 magic 损坏不触发；触发点上 PLM 从未开、零 payload 写，FLR 无状态可毁。
- 两条梯共性：**单次重试、无循环**，重试再败走原失败路径；手动 marker 三件套 2026-11-25 退役（自动梯覆盖全部失败类）。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# v2.2.0 —— v2.1.11 → v2.2.0 全量更新清单（509 提交；rc1-rc10 转正）

**本版 = 上一 stable v2.1.11（2026-11-08）之后的一切**：十个 pre-release（rc1-rc10）全量 + 台架季增量。509 条提交的组件分布：loader 80 / falcgen 58 / ssdiag 57 / maker+release 43 / docs 341（其中 evidence 141）/ sim 24 / txini 10 / assets 6 / bench 4。资产：`BOOTX64.EFI.2.2.0`（TX 事务版）、`BOOTX64.EFI.readonly.2.2.0`（只读负控版）、`nv-uefi-unlocker-v2.2.0.zip`（maker 全家桶，**不含 ssdiag**——杀软误报隔离政策）、`ssdiag-x86_64-windows-0.8.21.exe`、`falcgen-x86_64-windows-0.3.1.exe` + `falcgen-x86_64-linux-0.3.1`。校验和以 `SHA256SUMS.2.2.0` 为准。English full text below the Chinese section.

---

## 一、loader（BOOTX64.EFI）：2.1.11 → 2.2.0 逐版清单

### rc1/rc2 —— 两条全自动 fallback：FWSEC 级 + booter 级（针对不同流水级的机器特异性失效）
- **FWSEC 级（FWSEC-FALLBACK，[#89](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/89)/[#275](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/275)；rc5 并入自动族）**：失效发生在链最早的一级——FWSEC 点火（GSP 上建立 WPR2 的第一阶段）。触发指纹 = WPR2-never + 空窗残影 `0x1ffffe00/0` + `CPUCTL=0` + EXCI 低 16 位 `0x3ff`，含义 = **该机的 GSP Falcon FBIF→sysmem 孔径不送达**；动作 = 免 marker 单次函数级 FLR + BME 重臂 + **改走 VRAM staging** 重点火 FWSEC。
- **booter 级（STAGING-FALLBACK，[#74](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/74)/[#156](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/156)/[#191](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/191)）**：失效发生在后面的 booter 装载级——SEC2 从 ≥4GiB HIGH 带读宿主 DMA 的 WPR meta。触发 = 死于 `0x89`（第二次 magic 比对失败）且宿主侧 meta magic 完好 = **写已落盘、读未送达**（够不着的 HIGH 暂存带）；动作 = 单次**函数级 FLR + FWSE
```
</details>

---
### 📦 [Atlas-OS/Atlas](https://github.com/Atlas-OS/Atlas)
`⭐ Stars: 22,477` &nbsp;|&nbsp; `💻 语言: PowerShell` &nbsp;|&nbsp; `🏷️ 最新版本: [0.6.2](https://github.com/Atlas-OS/Atlas/releases/tag/0.6.2) (2026-11-27)`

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
`⭐ Stars: 3,380` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.26.10](https://github.com/Icalingua-plus-plus/Icalingua-plus-plus/releases/tag/v2.26.10) (2026-11-15)`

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
`⭐ Stars: 13,366` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v6.0.6](https://github.com/assimp/assimp/releases/tag/v6.0.6) (2026-11-09)`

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
### 📦 [ventoy/Ventoy](https://github.com/ventoy/Ventoy)
`⭐ Stars: 81,578` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.1.19](https://github.com/ventoy/Ventoy/releases/tag/v1.1.19) (2026-12-04)`

> **简介**：一种新的可启动 USB 解决方案。

**💡 核心亮点更新 (中文)**：
**变更日志**
1.修复1.1.18中引入的grub2模式回归。 (3772 3817)
2.修复Ubuntu Server 2204/2404/2604 (3810)的存储探测问题
3.修复Ventoy2Disk.sh中的数据同步问题(3806)
4.为VentoyPart ud添加清理服务

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**Changelog**
1. Fix the grub2 mode regression introduced in 1.1.18. (#3772 #3817)
2. Fix the storage probe issue for Ubuntu Server 2204/2404/2604 (#3810)
3. Fix the data sync issue in Ventoy2Disk.sh (#3806)
4. Add a cleanup service for VentoyPart udev rules files.
5. Fix the boot issue for nixos 2605+. (#3813)
6. Fix the boot issue for latest coreos. (#3797)
7. Fix the plugson check for conf replace setting. (#3793)





**SHA256**
```
7eaa775fc5ecaef75ee81b5f0e98c976560db8e1d4032190ea8d70144da1e4a9  ventoy-1.1.19-linux.tar.gz
3ef9d79c62c266f1eaadcd992b7c60fd77f2ec317e47a1fe1ad5359eb8685cc3  ventoy-1.1.19-livecd.iso
08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00  ventoy-1.1.19-windows.zip
```


<br><br>
------------------------------------------------------------------------------------------------------------------------
Wana boot and install OS through network? Welcome to my new project iVentoy.

About iVentoy https://www.iventoy.com/
iVentoy is an enhanced PXE/HTTP(s) Boot server software with **IPv4/IPv6 dual-stack** support.
Extremely easy to use, Many advanced features.
x86 Legacy BIOS, IA32 UEFI, x86_64 UEFI (Secure Boot), ARM64 UEFI (Secure Boot) and LoongArch64 UEFI mode supported.
120+ common types of OS supported (Windows/WinPE/Linux/Unix/VMware)
Turn any PC, laptop, server, NAS, or Raspberry Pi into a IPv4/IPv6 PXE/HTTP(s) Boot server instantly!
......


[![Download Ventoy](https://a.fsdn.com/con/app/sf-download-b
```
</details>

---

## <span id="-效率办公与创作">📝 效率办公与创作</span>

### 📦 [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM)
`⭐ Stars: 4,700` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.6](https://github.com/mxhm11cr/WSM/releases/tag/v0.2.6) (2026-12-06)`

> **简介**：在 Windows 桌面上运行 macOS 应用程序，并具有后台运行时和集成的应用程序窗口。

**💡 核心亮点更新 (中文)**：
- 键盘轮询从 8 毫秒降至 **1 毫秒**，提高了打字速度，而不会丢失字母。
- 在测试的工作流程中，滚动、视频和 Safari 感觉更加流畅。
- 新安装保留 macOS 动画，而不是启用“减少运动”。现有安装保留其当前设置。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
WSM 0.2.6 focuses on how Mac apps feel on the Windows desktop: approximately **60 fps app streaming**, much faster visible input response, sharper window handling and clearer explanations when an app cannot launch. It also fixes the 0.2.5 runtime-start regression and adds support paths for AMD PCs and Windows on ARM64.

**iOS Simulator is now a regular supported feature, no longer experimental.** A new working-device recording is embedded in the README.

WSM remains in active development. Performance, app compatibility and hardware coverage still vary.

##  Faster input and smoother app windows

QEMU now reads the screen when macOS presents a new frame and sends it promptly, avoiding the earlier wait across display refreshes. In development measurements:

| Measurement | Previous tested path | 0.2.6 |
| --- | --- | --- |
| Key press to visible pixels | About 200 ms | **31 ms median** |
| Click to visible pixels | — | **About 29 ms** |
| Full-screen content change | About 218 ms | **About 57 ms** |
| App window streaming | About 30 fps | **About 60 fps** |

- Keyboard polling drops from 8 ms to **1 ms**, improving fast typing without losing letters.
- Scrolling, video and Safari feel smoother in the tested workflows.
- New installs keep macOS animations instead of enabling Reduce Motion. Existing installations retain their current setting.
- Idle CPU usage outside the simulator workload is unchanged in the reported measurements.

These are measurements of
```
</details>

---
### 📦 [s1dashu/quiet-md](https://github.com/s1dashu/quiet-md)
`⭐ Stars: 3,585` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.2.3](https://github.com/s1dashu/quiet-md/releases/tag/v0.2.3) (2026-12-05)`

> **简介**：适用于 macOS、Windows 和 Linux 的超快本机笔记应用程序和富文本编辑器。使用 Rust + GPUI 构建。本地优先且设计精美。

**💡 核心亮点更新 (中文)**：
- 修复桌面版无法用 Google 登录同步的问题：0.2.2 在 macOS、Windows 和 Linux 上点「用 Google 登录」后，Google 都会报 `invalid_request`。升级到 0.2.3 后重新登录即可，本地文件不受影响。
- Fixes signing in to sync with Google on the desktop: in 0.2.2, Sign in with Google failed with `invalid_request` on macOS, Windows and Linux. Update to 0.2.3 and sign in again; your local files are untouched.
- macOS: Apple Silicon and Intel DMGs, Developer ID signed and notarized; the ZIPs are published for in-app updates and Homebrew (`brew install --cask quiet-md`).

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Quiet 0.2.3

## 中文

- 修复桌面版无法用 Google 登录同步的问题：0.2.2 在 macOS、Windows 和 Linux 上点「用 Google 登录」后，Google 都会报 `invalid_request`。升级到 0.2.3 后重新登录即可，本地文件不受影响。

## English

- Fixes signing in to sync with Google on the desktop: in 0.2.2, Sign in with Google failed with `invalid_request` on macOS, Windows and Linux. Update to 0.2.3 and sign in again; your local files are untouched.

## Packages / 安装包

- macOS: Apple Silicon and Intel DMGs, Developer ID signed and notarized; the ZIPs are published for in-app updates and Homebrew (`brew install --cask quiet-md`).
- Windows: x64 installer; unsigned, as before. It includes `quiet.exe` and, by default, adds it to your PATH.
- Linux: experimental x86_64 AppImage (glibc 2.35 baseline); in-app updates are supported when running the AppImage. Run it with `--cli`, or through a link named `quiet`, for the command-line tool.

Linux: `chmod +x quiet-md-0.2.3-x86_64.AppImage`, then run it. If FUSE is unavailable, run it with `--appimage-extract-and-run`.

All packages include SHA-256 checksums and detached Minisign signatures, verified with `packaging/update-key.pub`.

**Full changelog**: https://github.com/s1dashu/quiet-md/compare/v0.2.2...v0.2.3
```
</details>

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
`⭐ Stars: 9,402` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.1.1](https://github.com/huami1314/GestaltX/releases/tag/v1.1.1) (2026-11-13)`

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
`⭐ Stars: 87` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.1.5](https://github.com/RongleCat/grok-bot-anywhere/releases/tag/v0.1.5) (2026-11-13)`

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
`⭐ Stars: 2,122` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [spektralab-v2.4.2](https://github.com/JamesQiu2005/SpektraLab/releases/tag/spektralab-v2.4.2) (2026-11-18)`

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
`⭐ Stars: 10,128` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v2026.11.27](https://github.com/xiaoyang111222/cn-math-taxonomy/releases/tag/v2026.11.27) (2026-11-28)`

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
`⭐ Stars: 19,063` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.9.2](https://github.com/robbietilton/Compositor/releases/tag/v1.9.2) (2026-12-06)`

> **简介**：适用于 Mac 的 Photoshop 替代品

**💡 核心亮点更新 (中文)**：
- 更平滑、更快的液化和涂抹
- 修复了具有效果的图层上的滤镜和调整预览
- 图层效果更改可一步撤消

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- Smoother, faster Liquify and Smudge
- Fixed filter and adjustment previews on layers with effects
- Layer effect changes undo in one step
- Save prompt matches the tab's name
```
</details>

---
### 📦 [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop)
`⭐ Stars: 64,307` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v32.8.0](https://github.com/jgraph/drawio-desktop/releases/tag/v32.8.0) (2026-12-03)`

> **简介**：Draw.io 的官方电子版本

**💡 核心亮点更新 (中文)**：
- 使用电子44.12.0
- 发布新的 Fusion 界面：新安装从该界面开始，现有安装保留其界面并无需重新启动即可尝试，返回经典界面的方法位于 ... 菜单中
- 在 macOS 菜单栏中显示编辑器的菜单 [jgraph/drawio-desktop#2551]

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## Release Notes for 32.8.0

[Windows Installer](https://github.com/jgraph/drawio-desktop/releases/download/v32.8.0/draw.io-32.8.0-windows-installer.exe)
[Windows No Installer (zip)](https://github.com/jgraph/drawio-desktop/releases/download/v32.8.0/draw.io-32.8.0-windows.zip)
[macOS - Universal](https://github.com/jgraph/drawio-desktop/releases/download/v32.8.0/draw.io-universal-32.8.0.dmg)
Linux - [deb](https://github.com/jgraph/drawio-desktop/releases/download/v32.8.0/drawio-amd64-32.8.0.deb), [AppImage](https://github.com/jgraph/drawio-desktop/releases/download/v32.8.0/drawio-x86_64-32.8.0.AppImage) or [rpm](https://github.com/jgraph/drawio-desktop/releases/download/v32.8.0/drawio-x86_64-32.8.0.rpm)

**ChangeLog:**

- Uses electron 44.12.0
- Ships the new Fusion interface: new installs start with it, existing installs keep their interface and are offered to try it without a restart, and the way back to the Classic interface is in the ... menu
- Shows the menus of the editor in the macOS menu bar as well [jgraph/drawio-desktop#2551]
- Adds -f json to the command line export, with the same output as File > Export as > JSON; an unknown export format now fails instead of writing a PDF [jgraph/drawio-desktop#2591]
- Adds --optimize-svg to the command line export for smaller SVG files
- Adds --all-layers-bounds to the command line export, so images of single layers have the same size and line up [hediet/vscode-drawio#559]
- Opens a diagram file dropped onto the w
```
</details>

---
### 📦 [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)
`⭐ Stars: 98,292` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.5.0](https://github.com/Stirling-Tools/Stirling-PDF/releases/tag/v3.5.0) (2026-11-22)`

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
`⭐ Stars: 40,528` &nbsp;|&nbsp; `💻 语言: Java` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.27.4](https://github.com/halo-dev/halo/releases/tag/v2.27.4) (2026-12-04)`

> **简介**：Halo 是一款强大易用的开源建站工具，从个人博客、知识库，到企业官网、在线商城，Halo 都能助您轻松实现，一站式满足您的多样化建站需求。

**💡 核心亮点更新 (中文)**：
- 限制用户名和显示名称长度，修复长名称在控制台和用户中心的展示溢出 by  in #10563
- 修复了已知安全问题
- 修复系统初始化恢复时并发安装预置插件可能失败的问题 by  in #10495

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
**此版本包含安全更新，建议所有用户尽快升级。**

## 功能优化

- 限制用户名和显示名称长度，修复长名称在控制台和用户中心的展示溢出 by @ruibaby in #10563

## 问题修复

- 修复了已知安全问题
- 修复系统初始化恢复时并发安装预置插件可能失败的问题 by @ruibaby in #10495
- 修复邮箱验证等通知在连续触发时后续操作被跳过的问题 by @ruibaby in #10510
- 修复已安装主题被误判为本地开发状态的问题 by @ruibaby in #10514
- 修复插件批量卸载未先停用插件、单个失败会中断后续卸载的问题，并修复失败插件状态轮询 by @ruibaby in #10627
- 修复通知保留天数设置为 0 或负数时仍执行清理的问题 by @ruibaby in #10626
- 修复编辑器在段落开头按 Tab 无法进行首行缩进的问题 by @ruibaby in #10581
- 修复文章分类页加载时短暂显示空状态的问题 by @ruibaby in #10634
- 修复控制台弹窗位置、复选框组对齐、密钥选择空状态和附件策略标题的若干界面问题 by @ruibaby in #10602, #10635, #10576, #10621
- 修复系统初始化时管理员邮箱未规范化的问题 by @ruibaby in #10717

**Full Changelog**: https://github.com/halo-dev/halo/compare/v2.27.3...v2.27.4
```
</details>

---
### 📦 [emoacht/Monitorian](https://github.com/emoacht/Monitorian)
`⭐ Stars: 4,849` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [4.16.16-Installer](https://github.com/emoacht/Monitorian/releases/tag/4.16.16-Installer) (2026-12-03)`

> **简介**：轻松调节多台显示器亮度的 Windows 桌面工具

**💡 核心亮点更新 (中文)**：
- 修改灰区监视器的扫描功能

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
- Modify scan function for gray-area monitor
```
</details>

---
### 📦 [YerongAI/Office-Tool](https://github.com/YerongAI/Office-Tool)
`⭐ Stars: 14,868` &nbsp;|&nbsp; `💻 语言: PowerShell` &nbsp;|&nbsp; `🏷️ 最新版本: [v11.9.15.0](https://github.com/YerongAI/Office-Tool/releases/tag/v11.9.15.0) (2026-11-11)`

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
`⭐ Stars: 3,057` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.2.15](https://github.com/TDesktop-x64/tdesktop/releases/tag/v1.2.15) (2026-12-06)`

> **简介**：64Gram（非官方 Telegram 桌面）

**💡 核心亮点更新 (中文)**：
v1.2.15 (TDesktop v7.5.1)

1.【新增】等宽字体设置

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
v1.2.15 (TDesktop v7.5.1)

1. [New] Monospace font setting
```
</details>

---
### 📦 [microsoft/vscode](https://github.com/microsoft/vscode)
`⭐ Stars: 195,771` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [1.149.0](https://github.com/microsoft/vscode/releases/tag/1.149.0) (2026-12-02)`

> **简介**：视觉工作室代码

**💡 核心亮点更新 (中文)**：
https://code.visualstudio.com/updates/v1_149

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
https://code.visualstudio.com/updates/v1_149
```
</details>

---

## <span id="-影音媒体与下载">🎬 影音媒体与下载</span>

### 📦 [nihui/h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan)
`⭐ Stars: 2,222` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [20261205](https://github.com/nihui/h3-ncnn-vulkan/releases/tag/20261205) (2026-12-05)`

> **简介**：MiniMax-H3 的 ncnn 实现，用于从文本、关键帧或多模式参考生成视频和立体声音频

**💡 核心亮点更新 (中文)**：
<img width="2048" height="1689" alt="h3-ncnn-vulkan-20261205-update" src="https://github.com/user-attachments/assets/6d731462-5157-4183-bf6f-133fdc42aefc" />

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
<img width="2048" height="1689" alt="h3-ncnn-vulkan-20261205-update" src="https://github.com/user-attachments/assets/6d731462-5157-4183-bf6f-133fdc42aefc" />
```
</details>

---
### 📦 [mikf/gallery-dl](https://github.com/mikf/gallery-dl)
`⭐ Stars: 20,788` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.32.22](https://github.com/mikf/gallery-dl/releases/tag/v1.32.22) (2026-12-04)`

> **简介**：用于从多个图像托管站点下载图像库和集合的命令行程序

**💡 核心亮点更新 (中文)**：
- **补充**
- [porngifpic] 添加支持 ([`cb#687`](https://codeberg.org/mikf/gallery-dl/issues/687) [`pr#688`](https://codeberg.org/mikf/gallery-dl/pulls/688))
- [cgcosplay] 添加初始支持 ([`pr#663`](https://codeberg.org/mikf/gallery-dl/pulls/663))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Active development has moved to [Codeberg](https://codeberg.org/mikf/gallery-dl)\
(see [[Announcement] Moving to Codeberg](https://github.com/mikf/gallery-dl/issues/9374) for details)

https://codeberg.org/mikf/gallery-dl/releases/tag/v1.32.22

-------------------

### Extractors
- **Additions**
  - [porngifpic] add support ([`cb#687`](https://codeberg.org/mikf/gallery-dl/issues/687) [`pr#688`](https://codeberg.org/mikf/gallery-dl/pulls/688))
  - [cgcosplay] add initial support ([`pr#663`](https://codeberg.org/mikf/gallery-dl/pulls/663))
- **35photo**
  - improve error messages ([`cb#678`](https://codeberg.org/mikf/gallery-dl/issues/678))
- **Danbooru**
  - fix clearing session cookies ([`cb#690`](https://codeberg.org/mikf/gallery-dl/issues/690) [`cb#691`](https://codeberg.org/mikf/gallery-dl/issues/691))
- **e621**
  - implement extracting `verified` metadata ([`cb#674`](https://codeberg.org/mikf/gallery-dl/issues/674))
- **exhentai**
  - provide `original` metadata
- **gelbooru_v02**
  - make it simpler to specify `api_key` & `user_id`
- **hentaifoundry**
  - fix extracting full-sized images ([`cb#686`](https://codeberg.org/mikf/gallery-dl/issues/686))
- **imagefap**
  - prevent downloading duplicates ([`gh#9910`](https://github.com/mikf/gallery-dl/issues/9910))
- **imagetwist**
  - fix & update extractors ([`cb#671`](https://codeberg.org/mikf/gallery-dl/issues/671))
- **instagram**
  - fix overwriting `num` for `static-videos`
  - fix `cursor`
```
</details>

---
### 📦 [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager)
`⭐ Stars: 22,040` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v0.5.2](https://github.com/anefzaoui/misterdownloadmanager/releases/tag/v0.5.2) (2026-11-09)`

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
`⭐ Stars: 3,278` &nbsp;|&nbsp; `💻 语言: Swift` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.8](https://github.com/Kianuni/Erosion-CN/releases/tag/v1.0.8) (2026-11-28)`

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
`⭐ Stars: 320` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.7.2](https://github.com/ziyuanhuishequ/release-downloader/releases/tag/v1.7.2) (2026-12-02)`

> **简介**：批量下载 GitHub Release 并自动归档：免安装 exe（Windows/macOS）+ 浏览器扩展（Chrome/Edge/Firefox）。扩展国内免魔法直连 GitHub，下载走 20 条加速线路池 + 多线程分片，实测可破50M/S

**💡 核心亮点更新 (中文)**：
- `stop_then_resume_keeps_progress`：4MB 文件下到 31% 时点停止 → 断点必须在 →
- `norange_route_does_not_wipe_progress`：先造 31% 断点，再把「不吃 Range 的镜像」

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# v1.7.2 —— 修好「暂停再继续，有时从 0 重下」

有用户反馈：同一个 Release（`gityuanbao/liuxiaoyan-action` v58.1，三个 100~200MB 的大文件）
反复暂停、重启，**有些能接着下，有些直接从头开始**，没有规律。

## 一、为什么会时好时坏

桌面版一共三条下载路径，出问题的是「换到一条不支持断点续传的线路」和「合并途中被关掉」：

**① 镜像不吃 Range（主因）**
分片下载靠 `Range: bytes=a-b` 续传。有些镜像会把 Range 请求当普通请求处理、直接回
`200` 整包（不是 `206`）。旧代码一看到这个信号就认为「分片没法用了」，把 `.part0…7`
**全部删掉**，退回单连接从 0 开始 —— 断点就是这么没的。

而线路顺序**每次启动都按测速重排**：这次排第一的镜像恰好不支持 Range，这个文件就重下；
下次排第一的支持，就正常续传。所以用户看到的是「随机、时好时坏」。

**② 单连接也一样**
单连接路径下，明明磁盘上有 `.part`，只要对面回 `200`，旧代码就 `start = 0` + `File::create`，
把已有字节截断。小文件（<2MB，比如那个 `SHA256SUMS.txt`）走的就是这条路。

**③ 合并途中关程序**
分片下完要把 `.part0…7` 拼成成品。旧代码是「边拼边删分片」：拼到第 6 片时用户关掉程序，
磁盘上就剩半截 `.part` + 已经被删掉的前 6 片，下次启动只能把前 6 片重下 —— 进度条从 90%
掉回 10%，看起来也是「从头开始」。这个窗口只有一两秒，但三个大文件同时下、反复暂停时很容易撞上。

## 二、改了什么

| 位置 | 旧行为 | 新行为 |
| --- | --- | --- |
| 分片遇到 `RANGE_UNSUPPORTED` | 立刻删分片、回单连接 | **断点不动**，换下一条线路继续分片；连换三轮都不行才清 |
| 单连接遇到 `200`（有断点） | 截断 `.part`，从 0 写 | **不截断**，换下一条线路；真只剩最后一条才从 0 重来 |
| 合并分片 | 边拼边删分片 | 先写 `.<文件>.merging`，**整块写完再改名**，分片等改名成功后才删 |
| 清断点时 | 只删 `.part*` | 连 `.merging` 临时文件一起清，不在下载目录留垃圾 |

一句话：**除了「真的所有线路都不支持续传」和「文件确实换了版本」这两种情况，
任何时候都不再丢断点**。

## 三、验证

在 `rust/src/main.rs` 里加了两个真跑网络的回归测试（本地起一个 HTTP 服务，
一个端口支持 Range、一个端口故意返回 200）：

- `stop_then_resume_keeps_progress`：4MB 文件下到 31% 时点停止 → 断点必须在 →
  第二轮只补剩下的（断言「第二轮服务器吐出的字节数 < 文件总大小」），成品逐字节比对；
- `norange_route_does_not_wipe_progress`：先造 31% 断点，再把「不吃 Range 的镜像」
  排在第一条线路 → 必须自动跳到下一条接着下，成品正确、没有重下。

把修复临时回退成旧代码再跑，第二个测试立刻失败并报
`换到不吃 Range 的镜像把断点冲掉了：又拉了 4456448 字节（整文件 41
```
</details>

---
### 📦 [threerocks/sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video)
`⭐ Stars: 1,352` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.1.0](https://github.com/threerocks/sweety-handdraw-video/releases/tag/v3.1.0) (2026-11-11)`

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
`⭐ Stars: 34,456` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.0](https://github.com/KnifeLemon/Filee/releases/tag/v2.5.0) (2026-11-16)`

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
`⭐ Stars: 2,382` &nbsp;|&nbsp; `💻 语言: HTML` &nbsp;|&nbsp; `🏷️ 最新版本: [v6.7.3](https://github.com/paulrosen/abcjs/releases/tag/v6.7.3) (2026-11-18)`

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
`⭐ Stars: 27,231` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.24.3](https://github.com/LibreSpark/LibreTV/releases/tag/v2.24.3) (2026-12-06)`

> **简介**：一分钟搭建影视站，支持Docker等部署方式

**💡 核心亮点更新 (中文)**：
获取方式

Docker（多架构 linux/amd64 / linux/arm64）

```bash
docker pull docker.io/bestzwei/libretv:2.24.3
docker pull ghcr.io/librespark/libretv:2.24.3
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
docker pull docker.io/bestzwei/libretv:2.24.3
docker pull ghcr.io/librespark/libretv:2.24.3
```

两个 registry 的镜像内容一致（同一组 digest），`latest` 也指向本版本。

### 免 Docker（下方附件，Node 18+）

```bash
sha256sum -c SHA256SUMS
tar -xzf libretv-2.24.3-standalone.tar.gz -C libretv
cd libretv && PASSWORD=your-password PORT=8080 node server.js
```

预构建包与 CPU 架构无关（x86_64 / arm64 / armv7），环境变量与 Docker 部署一致。

> 镜像由 docker-publish 工作流在同一 tag 上构建，刚发布时可能还要 5–10 分钟才可拉取。

## 变更

完整对比：https://github.com/LibreSpark/LibreTV/compare/v2.24.2...v2.24.3
```
</details>

---
### 📦 [dyang886/Game-Cheats-Manager](https://github.com/dyang886/Game-Cheats-Manager)
`⭐ Stars: 17,290` &nbsp;|&nbsp; `💻 语言: C++` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.5](https://github.com/dyang886/Game-Cheats-Manager/releases/tag/v2.5.5) (2026-11-14)`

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
`⭐ Stars: 47,573` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2026.12.7-8826.gf4e6c4d](https://github.com/DIYgod/RSSHub/releases/tag/v2026.12.7-8826.gf4e6c4d) (2026-12-07)`

> **简介**：🧡 一切都是RSSible

**💡 核心亮点更新 (中文)**：
- f4e6c4d 修复(route/xueqiu): 使用 www 主机作为作品集页面 (#24153)
- f222d0a test(route/nhentai)：恢复 v2 API feed 测试 (#24151)
-ghcr.io/diygod/rsshub:f4e6c4d149f0dcebdec4ee7b2d881e58abd88f79

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
Source commit: f4e6c4d149f0dcebdec4ee7b2d881e58abd88f79

Changes since v2026.12.6-8825.ga9947d0:
- f4e6c4d fix(route/xueqiu): use www host for portfolio page (#24153)
- f222d0a test(route/nhentai): restore the v2 API feed test (#24151)

Published multi-platform images:
- ghcr.io/diygod/rsshub:f4e6c4d149f0dcebdec4ee7b2d881e58abd88f79
- ghcr.io/diygod/rsshub:chromium-bundled-f4e6c4d149f0dcebdec4ee7b2d881e58abd88f79
- diygod/rsshub:f4e6c4d149f0dcebdec4ee7b2d881e58abd88f79
- diygod/rsshub:chromium-bundled-f4e6c4d149f0dcebdec4ee7b2d881e58abd88f79

Use these commit-specific image tags to reproduce this release. Daily Docker tags may be updated by subsequent builds.
```
</details>

---
### 📦 [gyroflow/gyroflow](https://github.com/gyroflow/gyroflow)
`⭐ Stars: 9,819` &nbsp;|&nbsp; `💻 语言: Rust` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.7.1](https://github.com/gyroflow/gyroflow/releases/tag/v1.7.1) (2026-11-20)`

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
`⭐ Stars: 56,082` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.12.7](https://github.com/lyswhut/lx-music-desktop/releases/tag/v2.12.7) (2026-11-28)`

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
`⭐ Stars: 213,528` &nbsp;|&nbsp; `💻 语言: Python` &nbsp;|&nbsp; `🏷️ 最新版本: [2026.12.06](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.12.06) (2026-12-06)`

> **简介**：功能丰富的命令行音频/视频下载器

**💡 核心亮点更新 (中文)**：
- **实用程序**
- [弃用 `encodeArgument`](https://github.com/yt-dlp/yt-dlp/commit/7b9efbd9a908c2fb4ea983bc5ebb69bcde9c3f35) ([#17621](https://github.com/yt-dlp/yt-dlp/issues/17621)) [doe1080](https://github.com/doe1080)
- [弃用`long_to_bytes`和`bytes_to_long`](https://github.com/yt-dlp/yt-dlp/commit/c07411aa7533f96c5d7a31aeb16d92fdfc91022d) ([#17630](https://github.com/yt-dlp/yt-dlp/issues/17630)) 作者：[doe1080](https://github.com/doe1080)

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
[![Installation](https://img.shields.io/badge/-Which%20file%20to%20download%3F-white.svg?style=for-the-badge)](https://github.com/yt-dlp/yt-dlp#installation "Installation instructions") [![Discord](https://img.shields.io/discord/807245652072857610?color=blue&labelColor=555555&label=&logo=discord&style=for-the-badge)](https://discord.gg/H5MNcFW63r "Discord") [![Donate](https://img.shields.io/badge/_-Donate-red.svg?logo=githubsponsors&labelColor=555555&style=for-the-badge)](https://github.com/yt-dlp/yt-dlp/blob/master/Maintainers.md#maintainers "Donate") [![Documentation](https://img.shields.io/badge/-Docs-brightgreen.svg?style=for-the-badge&logo=GitBook&labelColor=555555)](https://github.com/yt-dlp/yt-dlp/tree/2026.12.06#readme "Documentation") [![Nightly](https://img.shields.io/badge/Nightly%20builds-purple.svg?style=for-the-badge)](https://github.com/yt-dlp/yt-dlp-nightly-builds/releases/latest "Nightly builds") [![Master](https://img.shields.io/badge/Master%20builds-lightblue.svg?style=for-the-badge)](https://github.com/yt-dlp/yt-dlp-master-builds/releases/latest "Master builds")

#### A description of the various files is in the [README](https://github.com/yt-dlp/yt-dlp#release-files)

The zipimport Unix executable and release tarball contain code licensed under ISC and MIT. The PyInstaller-bundled executables are subject to these and other licenses, all of which are compiled in [THIRD_PARTY_LICENSES.txt](https://github.com/yt-dlp/yt-dlp/blob/8e2116f51251506f0f041f089695a3
```
</details>

---
### 📦 [obsproject/obs-studio](https://github.com/obsproject/obs-studio)
`⭐ Stars: 80,657` &nbsp;|&nbsp; `💻 语言: C` &nbsp;|&nbsp; `🏷️ 最新版本: [33.0.3](https://github.com/obsproject/obs-studio/releases/tag/33.0.3) (2026-11-22)`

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
`⭐ Stars: 5,690` &nbsp;|&nbsp; `💻 语言: CSS` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.2.0](https://github.com/jerrykuku/luci-theme-argon/releases/tag/v3.2.0) (2026-11-24)`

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
`⭐ Stars: 2,885` &nbsp;|&nbsp; `💻 语言: Makefile` &nbsp;|&nbsp; `🏷️ 最新版本: [12.95.1](https://github.com/LibreELEC/LibreELEC.tv/releases/tag/12.95.1) (2026-11-14)`

> **简介**：刚好够 KODI 运行的操作系统

**💡 核心亮点更新 (中文)**：
该版本未提供详细更新说明。

---
### 📦 [agalwood/Motrix](https://github.com/agalwood/Motrix)
`⭐ Stars: 59,266` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.2](https://github.com/agalwood/Motrix/releases/tag/v2.5.2) (2026-12-02)`

> **简介**：功能齐全的下载管理器。

**💡 核心亮点更新 (中文)**：
* 修复（媒体）：在显示下载预览之前检查视频工具 https://github.com/agalwood/Motrix/pull/2594
* 修复（引擎）：改进 Windows 探针恢复并通过 https://github.com/agalwood/Motrix/pull/2595 刷新过时的 aria2 DNS
* 杂务（发布）：在 https://github.com/agalwood/Motrix/pull/2596 中准备 2.5.2

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
# Motrix 2.5.2

English | [简体中文](https://github.com/agalwood/Motrix/blob/main/docs/release-notes/2.5.2.zh-CN.md)

## Changes since 2.5.1

- **Windows engine probes (#2595):** Retry transient aria2 launch failures with bounded backoff. Preserve Windows loader status codes in notifications and diagnostic reports so persistent startup failures are easier to identify.
- **DNS refresh after network changes (#2595):** Refresh the running aria2 engine’s stale DNS entries before adding, resuming or retrying downloads when interfaces, resolvers or the route change, including TUN interfaces. The heartbeat also checks for changes. The effective resolver choice and certificate verification remain intact.
- **Video tool setup (#2594):** Check whether yt-dlp is ready before showing a video preview. New Task offers setup instructions and an Open settings action when the tool is missing or disabled; a failed tool check can be retried from the form.
- **Media preferences (#2594):** Open settings scrolls to and focuses Media tools. Quality/subtitle selection, its optional 60-second timeout, and the default format are grouped under yt-dlp Advanced options on Desktop and Server. Existing saved preferences are retained; all 26 locales and both guides are updated.

The bundled engine remains aria2 1.37.0-motrix.27. Dependency versions are unchanged from 2.5.1, including vscode-jsonrpc 9.0.3 and the minimatch 11.0.8 security fixes.

## Media setup

The yt-dlp extractor is opt-in and requires a work
```
</details>

---
### 📦 [subhra74/xdm](https://github.com/subhra74/xdm)
`⭐ Stars: 9,080` &nbsp;|&nbsp; `💻 语言: Kotlin` &nbsp;|&nbsp; `🏷️ 最新版本: [9.0.12](https://github.com/subhra74/xdm/releases/tag/9.0.12) (2026-11-22)`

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

## <span id="-网络与代理技术">🌐 网络与代理技术</span>

### 📦 [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)
`⭐ Stars: 39,119` &nbsp;|&nbsp; `💻 语言: TypeScript` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.0.1](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.1) (2026-12-02)`

> **简介**：网络范围内的广告和跟踪器阻止 DNS 服务器

**💡 核心亮点更新 (中文)**：
- 新网页界面中的深色主题颜色已与设计系统保持一致，包括仪表板图表、通知、下拉菜单和工具提示。
- 当指针越过行与其卡片之间的间隙时，新 Web 界面中的交互式卡片将变得无法访问 (#8779)。
- 新 Web 界面中的查询日志搜索被过时的响应重置为单独的引用 (#8776)。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
It’s not always the big issues: sometimes what you need is a few fixes and tweaks to pump up the overall stability 🔩

## Full changelog

See also the [v1.0.1 GitHub milestone][ms-v1.0.1].

### Changed

- Dark theme colors in the new web interface have been aligned with the design system, including dashboard charts, notifications, dropdowns, and tooltips.

### Fixed

- Interactive cards in the new web interface becoming unreachable when the pointer crossed the gap between a row and its card (#8779).

- The query log search in the new web interface being reset to a lone quote by a stale response (#8776).

- DNS rewrites to the same domain being rejected by the new web interface (#8775).

- Rapid changes to global blocked services in the new web interface silently overwriting each other (#8769).

- Query log error on shutdown (#8770).

- The selected filter chips in the new web interface being hard to tell apart from the unselected ones (#8745).

- The custom filtering rules editor in the new web interface no longer being resizable (#8730).

- The dashboard percentages in the new web interface being formatted with a different number of decimals in each card (#8763).

- The *Log out* button in the new web interface being shown when authentication is disabled (#8746).

- The access settings in the new web interface resetting each other when one of them was saved (#8748).

- The query log in the new web interface crashing on queries received over DNS
```
</details>

---
### 📦 [SagerNet/sing-box](https://github.com/SagerNet/sing-box)
`⭐ Stars: 40,667` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v1.14.8](https://github.com/SagerNet/sing-box/releases/tag/v1.14.8) (2026-12-06)`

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
`⭐ Stars: 11,058` &nbsp;|&nbsp; `💻 语言: JavaScript` &nbsp;|&nbsp; `🏷️ 最新版本: [2.44.41](https://github.com/sub-store-org/Sub-Store/releases/tag/2.44.41) (2026-12-06)`

> **简介**：QX、Loon、Surge、Stash、Egern 和 Shadowrocket 的高级订阅管理器！

**💡 核心亮点更新 (中文)**：
* fix: 修复 mihomo VLESS 下行 REALITY ([1c9b036](https://github.com/sub-store-org/Sub-Store/commit/1c9b036))

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## <small>2.44.41 (2026-12-06)</small>

* fix: 修复 mihomo VLESS 下行 REALITY ([1c9b036](https://github.com/sub-store-org/Sub-Store/commit/1c9b036))
```
</details>

---
### 📦 [enfein/mieru](https://github.com/enfein/mieru)
`⭐ Stars: 2,852` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v3.40.0](https://github.com/enfein/mieru/releases/tag/v3.40.0) (2026-11-23)`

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
`⭐ Stars: 15,943` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [v2.5.17](https://github.com/v2rayA/v2rayA/releases/tag/v2.5.17) (2026-12-03)`

> **简介**：一个基于 Xray 的核心的 Web 客户端，在 Linux、Windows 和 macOS 上具有全局透明代理。

**💡 核心亮点更新 (中文)**：
* 修复：在 https://github.com/v2rayA/v2rayA/pull/2145 中取消对开始/停止和页面退出的 HTTP 延迟检查
* 修复（iptables）：在 https://github.com/v2rayA/v2rayA/pull/2147 中阐明旧版 nftables 的 DNS 重定向优先级
* 修复：在 https://github.com/v2rayA/v2rayA/pull/2132 中丢弃过时的 GeoIP 缓存生成

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
## What's Changed
* ci: close submissions that check an admission box by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2143
* fix: cancel HTTP latency checks on Start/Stop and page exit by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2145
* fix(iptables): spell out the DNS redirect priority for older nftables by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2147
* fix: discard obsolete GeoIP cache generations by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2132
* fix(tun): leave loopback proxy nodes out of the physical host routes by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2149
* chore(deps-dev): bump vitest to 5.1.1 for @vitest/mocker advisories by @Zakkaus in https://github.com/v2rayA/v2rayA/pull/2150
* fix(core): update mipstack to prevent TCP retransmission panic by @find-deer-by-dust in https://github.com/v2rayA/v2rayA/pull/2159
* fix: redirect LAN DNS to the resolver in nftables TPROXY mode by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2154
* chore(deps): bump cross-spawn from 7.0.6 to 7.1.2 in /gui by @dependabot[bot] in https://github.com/v2rayA/v2rayA/pull/2162
* Show provider titles on subscription cards by @wywywywycloud in https://github.com/v2rayA/v2rayA/pull/2156
* chore(deps): bump github.com/pion/dtls/v3 from 3.1.5 to 3.1.14 in /core by @dependabot[bot] in https://github.com/v2rayA/v2rayA/pull/2164
* chore(deps): bump terser from 5.51.2 to 5.51.4 in /gui by @dependabot[bot] in https://github.com/v2rayA/v2ray
```
</details>

---
### 📦 [HyNetworks/hysteria](https://github.com/HyNetworks/hysteria)
`⭐ Stars: 23,331` &nbsp;|&nbsp; `💻 语言: Go` &nbsp;|&nbsp; `🏷️ 最新版本: [app/v2.14.0](https://github.com/HyNetworks/hysteria/releases/tag/app/v2.14.0) (2026-11-15)`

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
`⭐ Stars: 10,451` &nbsp;|&nbsp; `💻 语言: PHP` &nbsp;|&nbsp; `🏷️ 最新版本: [26.3.0](https://github.com/Anankke/SSPanel-UIM/releases/tag/26.3.0) (2026-11-13)`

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
`⭐ Stars: 21,196` &nbsp;|&nbsp; `💻 语言: Other` &nbsp;|&nbsp; `🏷️ 最新版本: [202612062204](https://github.com/Loyalsoldier/v2ray-rules-dat/releases/tag/202612062204) (2026-12-06)`

> **简介**：🦄 🎃 👻 V2Ray 路由规则文件加强版，可代替 V2Ray 官方 geoip.dat 和 geosite.dat，适用于 V2Ray、Xray-core、mihomo(Clash-Meta)、hysteria、Trojan-Go 和 leaf。Enhanced edition of V2Ray rules dat files, applicable to V2Ray, Xray-core, mihomo(Clash-Meta), hysteria, Trojan-Go and leaf.

**💡 核心亮点更新 (中文)**：
该版本未提供详细更新说明。

---
### 📦 [Openwrt-Passwall/openwrt-passwall](https://github.com/Openwrt-Passwall/openwrt-passwall)
`⭐ Stars: 10,055` &nbsp;|&nbsp; `💻 语言: Lua` &nbsp;|&nbsp; `🏷️ 最新版本: [26.12.1-1](https://github.com/Openwrt-Passwall/openwrt-passwall/releases/tag/26.12.1-1) (2026-12-01)`

> **简介**：暂无项目描述

**💡 核心亮点更新 (中文)**：
* 请按照 [openwrt-passwall-build](https://github.com/moetayuko/openwrt-passwall-build) 仓库的说明，将其提供的软件源添加到设备中，然后直接使用包管理器安装。
* 从 [SourceForge](https://sourceforge.net/projects/openwrt-passwall-build/files/) 下载预构建的软件包。
* 将文件上传到您的设备，使用 Shell 命令进行安装。

<details>
<summary>🔍 点击展开查看官方原版 Release 说明 (Raw Notes)</summary>

```markdown
![](https://img.shields.io/github/downloads/Openwrt-Passwall/openwrt-passwall/26.12.1-1/total?style=flat-square)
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
  Firmware built on official OpenWrt 25.12, ImmortalWrt 25.12 a
```
</details>

---
### 📦 [netchx/netch](https://github.com/netchx/netch)
`⭐ Stars: 17,973` &nbsp;|&nbsp; `💻 语言: C#` &nbsp;|&nbsp; `🏷️ 最新版本: [2.1.4](https://github.com/netchx/netch/releases/tag/2.1.4) (2026-11-30)`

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
<summary>⚠️ 点击展开已放弃维护或超过 1 年停更的仓库清单 (141 个)</summary>

| 仓库名称 | Stars | 状态说明 | 操作建议 |
| :--- | :---: | :--- | :---: |
| [remotely-save/remotely-save](https://github.com/remotely-save/remotely-save) | 8,391 | 超过 756 天无代码提交 | [进入取消 Star](https://github.com/remotely-save/remotely-save) |
| [NanmiCoder/MediaCrawler](https://github.com/NanmiCoder/MediaCrawler) | 72,128 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/NanmiCoder/MediaCrawler) |
| [nexu-io/nexu](https://github.com/nexu-io/nexu) | 3,297 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/nexu-io/nexu) |
| [cityflow-project/CityFlow](https://github.com/cityflow-project/CityFlow) | 1,037 | 超过 474 天无代码提交 | [进入取消 Star](https://github.com/cityflow-project/CityFlow) |
| [facebookresearch/demucs](https://github.com/facebookresearch/demucs) | 10,438 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/facebookresearch/demucs) |
| [fufankeji/DeepSeek-OCR-Web](https://github.com/fufankeji/DeepSeek-OCR-Web) | 569 | 超过 405 天无代码提交 | [进入取消 Star](https://github.com/fufankeji/DeepSeek-OCR-Web) |
| [JimmyLv/awesome-nano-banana](https://github.com/JimmyLv/awesome-nano-banana) | 8,779 | 超过 454 天无代码提交 | [进入取消 Star](https://github.com/JimmyLv/awesome-nano-banana) |
| [btjawa/BiliTools](https://github.com/btjawa/BiliTools) | 4,960 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/btjawa/BiliTools) |
| [ehang-io/nps](https://github.com/ehang-io/nps) | 34,260 | 超过 921 天无代码提交 | [进入取消 Star](https://github.com/ehang-io/nps) |
| [kkangert/kspider](https://github.com/kkangert/kspider) | 1,260 | 超过 840 天无代码提交 | [进入取消 Star](https://github.com/kkangert/kspider) |
| [xenova/whisper-web](https://github.com/xenova/whisper-web) | 3,344 | 超过 796 天无代码提交 | [进入取消 Star](https://github.com/xenova/whisper-web) |
| [shadowsocks/luci-app-shadowsocks](https://github.com/shadowsocks/luci-app-shadowsocks) | 1,148 | 超过 1288 天无代码提交 | [进入取消 Star](https://github.com/shadowsocks/luci-app-shadowsocks) |
| [sinaptik-ai/pandas-ai](https://github.com/sinaptik-ai/pandas-ai) | 23,980 | 超过 404 天无代码提交 | [进入取消 Star](https://github.com/sinaptik-ai/pandas-ai) |
| [adithya-s-k/marker-api](https://github.com/adithya-s-k/marker-api) | 979 | 超过 782 天无代码提交 | [进入取消 Star](https://github.com/adithya-s-k/marker-api) |
| [yuchannslv5/warpflare](https://github.com/yuchannslv5/warpflare) | 334 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/yuchannslv5/warpflare) |
| [vvbbnn00/WARP-Clash-API](https://github.com/vvbbnn00/WARP-Clash-API) | 8,782 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/vvbbnn00/WARP-Clash-API) |
| [chika0801/hysteria-install](https://github.com/chika0801/hysteria-install) | 178 | 超过 885 天无代码提交 | [进入取消 Star](https://github.com/chika0801/hysteria-install) |
| [bohanwood/debi](https://github.com/bohanwood/debi) | 1,770 | 超过 375 天无代码提交 | [进入取消 Star](https://github.com/bohanwood/debi) |
| [yeahwu/InstallOS](https://github.com/yeahwu/InstallOS) | 86 | 超过 1642 天无代码提交 | [进入取消 Star](https://github.com/yeahwu/InstallOS) |
| [bulianglin/psub](https://github.com/bulianglin/psub) | 1,756 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/bulianglin/psub) |
| [chatchat-space/Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) | 38,722 | 超过 392 天无代码提交 | [进入取消 Star](https://github.com/chatchat-space/Langchain-Chatchat) |
| [lizongying/my-tv](https://github.com/lizongying/my-tv) | 31,966 | 超过 900 天无代码提交 | [进入取消 Star](https://github.com/lizongying/my-tv) |
| [joevess/IPTV](https://github.com/joevess/IPTV) | 10,267 | 超过 705 天无代码提交 | [进入取消 Star](https://github.com/joevess/IPTV) |
| [lecepin/WeChatVideoDownloader](https://github.com/lecepin/WeChatVideoDownloader) | 4,654 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/lecepin/WeChatVideoDownloader) |
| [hiroi-sora/Umi-OCR](https://github.com/hiroi-sora/Umi-OCR) | 49,286 | 超过 381 天无代码提交 | [进入取消 Star](https://github.com/hiroi-sora/Umi-OCR) |
| [linexjlin/GPTs](https://github.com/linexjlin/GPTs) | 32,013 | 超过 801 天无代码提交 | [进入取消 Star](https://github.com/linexjlin/GPTs) |
| [imDazui/Tvlist-awesome-m3u-m3u8](https://github.com/imDazui/Tvlist-awesome-m3u-m3u8) | 30,581 | 超过 387 天无代码提交 | [进入取消 Star](https://github.com/imDazui/Tvlist-awesome-m3u-m3u8) |
| [lxfater/Awesome-GPTs](https://github.com/lxfater/Awesome-GPTs) | 1,155 | 超过 1111 天无代码提交 | [进入取消 Star](https://github.com/lxfater/Awesome-GPTs) |
| [ClashDotNetFramework/experimental-clash](https://github.com/ClashDotNetFramework/experimental-clash) | 238 | 超过 1826 天无代码提交 | [进入取消 Star](https://github.com/ClashDotNetFramework/experimental-clash) |
| [zzzgydi/clash-verge](https://github.com/zzzgydi/clash-verge) | 21,816 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/zzzgydi/clash-verge) |
| [ddgth/cf2dns](https://github.com/ddgth/cf2dns) | 5,218 | 超过 700 天无代码提交 | [进入取消 Star](https://github.com/ddgth/cf2dns) |
| [zizifn/edgetunnel](https://github.com/zizifn/edgetunnel) | 9,362 | 超过 740 天无代码提交 | [进入取消 Star](https://github.com/zizifn/edgetunnel) |
| [missuo/Hysteria2](https://github.com/missuo/Hysteria2) | 204 | 超过 830 天无代码提交 | [进入取消 Star](https://github.com/missuo/Hysteria2) |
| [Misaka-blog/hysteria-install](https://github.com/Misaka-blog/hysteria-install) | 631 | 超过 962 天无代码提交 | [进入取消 Star](https://github.com/Misaka-blog/hysteria-install) |
| [MatsuriDayo/nekoray](https://github.com/MatsuriDayo/nekoray) | 15,191 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/MatsuriDayo/nekoray) |
| [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | 28,795 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/blackmatrix7/ios_rule_script) |
| [FranzKafkaYu/x-ui](https://github.com/FranzKafkaYu/x-ui) | 8,405 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/FranzKafkaYu/x-ui) |
| [rwv/chinese-dos-games](https://github.com/rwv/chinese-dos-games) | 10,367 | 超过 851 天无代码提交 | [进入取消 Star](https://github.com/rwv/chinese-dos-games) |
| [getumbrel/llama-gpt](https://github.com/getumbrel/llama-gpt) | 10,921 | 超过 957 天无代码提交 | [进入取消 Star](https://github.com/getumbrel/llama-gpt) |
| [WangWenBin2017/OpenWrt-SSRPLUS](https://github.com/WangWenBin2017/OpenWrt-SSRPLUS) | 559 | 超过 644 天无代码提交 | [进入取消 Star](https://github.com/WangWenBin2017/OpenWrt-SSRPLUS) |
| [prompt-engineering/click-prompt](https://github.com/prompt-engineering/click-prompt) | 2,383 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/prompt-engineering/click-prompt) |
| [AutodeskAILab/Building-GAN](https://github.com/AutodeskAILab/Building-GAN) | 101 | 超过 1647 天无代码提交 | [进入取消 Star](https://github.com/AutodeskAILab/Building-GAN) |
| [novicezk/midjourney-proxy](https://github.com/novicezk/midjourney-proxy) | 5,374 | 超过 491 天无代码提交 | [进入取消 Star](https://github.com/novicezk/midjourney-proxy) |
| [adams549659584/go-proxy-bingai](https://github.com/adams549659584/go-proxy-bingai) | 8,370 | 超过 992 天无代码提交 | [进入取消 Star](https://github.com/adams549659584/go-proxy-bingai) |
| [tryptech/obs-zoom-and-follow](https://github.com/tryptech/obs-zoom-and-follow) | 440 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/tryptech/obs-zoom-and-follow) |
| [XingangPan/DragGAN](https://github.com/XingangPan/DragGAN) | 35,819 | 超过 932 天无代码提交 | [进入取消 Star](https://github.com/XingangPan/DragGAN) |
| [lewangdev/faster-whisper-youtube](https://github.com/lewangdev/faster-whisper-youtube) | 558 | 超过 1205 天无代码提交 | [进入取消 Star](https://github.com/lewangdev/faster-whisper-youtube) |
| [artidoro/qlora](https://github.com/artidoro/qlora) | 11,077 | 超过 909 天无代码提交 | [进入取消 Star](https://github.com/artidoro/qlora) |
| [langgenius/webapp-conversation](https://github.com/langgenius/webapp-conversation) | 1,094 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/langgenius/webapp-conversation) |
| [3andne/restls](https://github.com/3andne/restls) | 380 | 超过 1128 天无代码提交 | [进入取消 Star](https://github.com/3andne/restls) |
| [jtsang4/claude-to-chatgpt](https://github.com/jtsang4/claude-to-chatgpt) | 1,296 | 超过 841 天无代码提交 | [进入取消 Star](https://github.com/jtsang4/claude-to-chatgpt) |
| [yorunning/clash-conf](https://github.com/yorunning/clash-conf) | 104 | 超过 873 天无代码提交 | [进入取消 Star](https://github.com/yorunning/clash-conf) |
| [svc-develop-team/so-vits-svc](https://github.com/svc-develop-team/so-vits-svc) | 28,013 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/svc-develop-team/so-vits-svc) |
| [xiaye13579/BBLL](https://github.com/xiaye13579/BBLL) | 17,515 | 超过 647 天无代码提交 | [进入取消 Star](https://github.com/xiaye13579/BBLL) |
| [camenduru/MiniGPT-4-colab](https://github.com/camenduru/MiniGPT-4-colab) | 120 | 超过 1225 天无代码提交 | [进入取消 Star](https://github.com/camenduru/MiniGPT-4-colab) |
| [Vision-CAIR/MiniGPT-4](https://github.com/Vision-CAIR/MiniGPT-4) | 25,537 | 超过 826 天无代码提交 | [进入取消 Star](https://github.com/Vision-CAIR/MiniGPT-4) |
| [acheong08/ChatGPT](https://github.com/acheong08/ChatGPT) | 28,030 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/acheong08/ChatGPT) |
| [microsoft/JARVIS](https://github.com/microsoft/JARVIS) | 25,861 | 超过 495 天无代码提交 | [进入取消 Star](https://github.com/microsoft/JARVIS) |
| [choephix/auto-gpt-webui](https://github.com/choephix/auto-gpt-webui) | 116 | 超过 993 天无代码提交 | [进入取消 Star](https://github.com/choephix/auto-gpt-webui) |
| [facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything) | 55,226 | 超过 809 天无代码提交 | [进入取消 Star](https://github.com/facebookresearch/segment-anything) |
| [zai-org/ChatGLM-6B](https://github.com/zai-org/ChatGLM-6B) | 40,809 | 超过 893 天无代码提交 | [进入取消 Star](https://github.com/zai-org/ChatGLM-6B) |
| [ihciah/shadow-tls](https://github.com/ihciah/shadow-tls) | 2,680 | 超过 590 天无代码提交 | [进入取消 Star](https://github.com/ihciah/shadow-tls) |
| [jxbbb/ADAPT](https://github.com/jxbbb/ADAPT) | 421 | 超过 909 天无代码提交 | [进入取消 Star](https://github.com/jxbbb/ADAPT) |
| [mayooear/ai-pdf-chatbot-langchain](https://github.com/mayooear/ai-pdf-chatbot-langchain) | 16,570 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/mayooear/ai-pdf-chatbot-langchain) |
| [lencx/ChatGPT](https://github.com/lencx/ChatGPT) | 54,696 | 超过 829 天无代码提交 | [进入取消 Star](https://github.com/lencx/ChatGPT) |
| [nekohasekai/SagerNet](https://github.com/nekohasekai/SagerNet) | 56 | 超过 1792 天无代码提交 | [进入取消 Star](https://github.com/nekohasekai/SagerNet) |
| [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) | 7,598 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/P3TERX/Actions-OpenWrt) |
| [R86S/R86S-QuickInstaller](https://github.com/R86S/R86S-QuickInstaller) | 64 | 超过 1213 天无代码提交 | [进入取消 Star](https://github.com/R86S/R86S-QuickInstaller) |
| [WeNeedHome/SummaryOfLoanSuspension](https://github.com/WeNeedHome/SummaryOfLoanSuspension) | 20,300 | 超过 877 天无代码提交 | [进入取消 Star](https://github.com/WeNeedHome/SummaryOfLoanSuspension) |
| [zanzhz1101/LingMaxDNS](https://github.com/zanzhz1101/LingMaxDNS) | 23 | 超过 1608 天无代码提交 | [进入取消 Star](https://github.com/zanzhz1101/LingMaxDNS) |
| [IrineSistiana/mosdns-cn](https://github.com/IrineSistiana/mosdns-cn) | 324 | 超过 1649 天无代码提交 | [进入取消 Star](https://github.com/IrineSistiana/mosdns-cn) |
| [chika0801/Xray-install](https://github.com/chika0801/Xray-install) | 272 | 超过 1101 天无代码提交 | [进入取消 Star](https://github.com/chika0801/Xray-install) |
| [scutan90/DeepLearning-500-questions](https://github.com/scutan90/DeepLearning-500-questions) | 57,750 | 超过 893 天无代码提交 | [进入取消 Star](https://github.com/scutan90/DeepLearning-500-questions) |
| [Chikage0o0/Linux-NetSpeed](https://github.com/Chikage0o0/Linux-NetSpeed) | 3,729 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/Chikage0o0/Linux-NetSpeed) |
| [KFERMercer/OpenWrt-CI](https://github.com/KFERMercer/OpenWrt-CI) | 1,402 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/KFERMercer/OpenWrt-CI) |
| [qTox/qTox](https://github.com/qTox/qTox) | 4,972 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/qTox/qTox) |
| [quericy/one-key-ikev2-vpn](https://github.com/quericy/one-key-ikev2-vpn) | 2,104 | 超过 2212 天无代码提交 | [进入取消 Star](https://github.com/quericy/one-key-ikev2-vpn) |
| [riverscn/openwrt-iptvhelper](https://github.com/riverscn/openwrt-iptvhelper) | 371 | 超过 1928 天无代码提交 | [进入取消 Star](https://github.com/riverscn/openwrt-iptvhelper) |
| [frainzy1477/luci-app-clash](https://github.com/frainzy1477/luci-app-clash) | 1,619 | 超过 1718 天无代码提交 | [进入取消 Star](https://github.com/frainzy1477/luci-app-clash) |
| [Sanster/IOPaint](https://github.com/Sanster/IOPaint) | 23,284 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/Sanster/IOPaint) |
| [LANDrop/LANDrop](https://github.com/LANDrop/LANDrop) | 6,000 | 超过 845 天无代码提交 | [进入取消 Star](https://github.com/LANDrop/LANDrop) |
| [saveweb/review-2021](https://github.com/saveweb/review-2021) | 754 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/saveweb/review-2021) |
| [iranee/qnap-aliyunpan-webdav](https://github.com/iranee/qnap-aliyunpan-webdav) | 272 | 超过 1520 天无代码提交 | [进入取消 Star](https://github.com/iranee/qnap-aliyunpan-webdav) |
| [haoel/haoel.github.io](https://github.com/haoel/haoel.github.io) | 13,089 | 超过 1305 天无代码提交 | [进入取消 Star](https://github.com/haoel/haoel.github.io) |
| [tindy2013/stairspeedtest-reborn](https://github.com/tindy2013/stairspeedtest-reborn) | 3,814 | 超过 1277 天无代码提交 | [进入取消 Star](https://github.com/tindy2013/stairspeedtest-reborn) |
| [P3TERX/warp.sh](https://github.com/P3TERX/warp.sh) | 3,913 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/P3TERX/warp.sh) |
| [TheMRLL/WinXray](https://github.com/TheMRLL/WinXray) | 2,782 | 超过 1014 天无代码提交 | [进入取消 Star](https://github.com/TheMRLL/WinXray) |
| [Mikubill/cowtransfer-uploader](https://github.com/Mikubill/cowtransfer-uploader) | 447 | 超过 1761 天无代码提交 | [进入取消 Star](https://github.com/Mikubill/cowtransfer-uploader) |
| [281677160/build-actions](https://github.com/281677160/build-actions) | 388 | 超过 496 天无代码提交 | [进入取消 Star](https://github.com/281677160/build-actions) |
| [vaxilu/x-ui](https://github.com/vaxilu/x-ui) | 19,063 | 超过 839 天无代码提交 | [进入取消 Star](https://github.com/vaxilu/x-ui) |
| [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 38,010 | 超过 852 天无代码提交 | [进入取消 Star](https://github.com/xinntao/Real-ESRGAN) |
| [zu1k/proxypool](https://github.com/zu1k/proxypool) | 4,038 | 超过 1336 天无代码提交 | [进入取消 Star](https://github.com/zu1k/proxypool) |
| [TachibanaYoshino/AnimeGAN](https://github.com/TachibanaYoshino/AnimeGAN) | 4,614 | 超过 1586 天无代码提交 | [进入取消 Star](https://github.com/TachibanaYoshino/AnimeGAN) |
| [yuanzhoulvpi2017/tiny_python](https://github.com/yuanzhoulvpi2017/tiny_python) | 173 | 超过 1401 天无代码提交 | [进入取消 Star](https://github.com/yuanzhoulvpi2017/tiny_python) |
| [haiibo/OpenWrt](https://github.com/haiibo/OpenWrt) | 3,157 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/haiibo/OpenWrt) |
| [VergilGao/openwrt-packages](https://github.com/VergilGao/openwrt-packages) | 11 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/VergilGao/openwrt-packages) |
| [VergilGao/openwrt-compiler](https://github.com/VergilGao/openwrt-compiler) | 13 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/VergilGao/openwrt-compiler) |
| [OpenELEC/OpenELEC.tv](https://github.com/OpenELEC/OpenELEC.tv) | 1,621 | 超过 3383 天无代码提交 | [进入取消 Star](https://github.com/OpenELEC/OpenELEC.tv) |
| [github/copilot-docs](https://github.com/github/copilot-docs) | 23,136 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/github/copilot-docs) |
| [Kiougar/luci-wrtbwmon](https://github.com/Kiougar/luci-wrtbwmon) | 355 | 超过 1900 天无代码提交 | [进入取消 Star](https://github.com/Kiougar/luci-wrtbwmon) |
| [EtherDream/jsproxy](https://github.com/EtherDream/jsproxy) | 9,312 | 超过 980 天无代码提交 | [进入取消 Star](https://github.com/EtherDream/jsproxy) |
| [cheat-engine/cheat-engine](https://github.com/cheat-engine/cheat-engine) | 19,578 | 超过 597 天无代码提交 | [进入取消 Star](https://github.com/cheat-engine/cheat-engine) |
| [ffffffff0x/Dork-Admin](https://github.com/ffffffff0x/Dork-Admin) | 1,912 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/ffffffff0x/Dork-Admin) |
| [ffffffff0x/Digital-Privacy](https://github.com/ffffffff0x/Digital-Privacy) | 4,934 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/ffffffff0x/Digital-Privacy) |
| [Autodesk/civilconnection](https://github.com/Autodesk/civilconnection) | 122 | 超过 1466 天无代码提交 | [进入取消 Star](https://github.com/Autodesk/civilconnection) |
| [0xHJK/CleanApps](https://github.com/0xHJK/CleanApps) | 165 | 超过 1932 天无代码提交 | [进入取消 Star](https://github.com/0xHJK/CleanApps) |
| [KANIKIG/Multi-EasyGost](https://github.com/KANIKIG/Multi-EasyGost) | 1,936 | 超过 980 天无代码提交 | [进入取消 Star](https://github.com/KANIKIG/Multi-EasyGost) |
| [Kurokosama/AutoBuild-OpenWRT](https://github.com/Kurokosama/AutoBuild-OpenWRT) | 88 | 超过 1619 天无代码提交 | [进入取消 Star](https://github.com/Kurokosama/AutoBuild-OpenWRT) |
| [differentrain/DeletionTool](https://github.com/differentrain/DeletionTool) | 94 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/differentrain/DeletionTool) |
| [hideuvpn/android-google-play-store](https://github.com/hideuvpn/android-google-play-store) | 3,732 | 超过 1601 天无代码提交 | [进入取消 Star](https://github.com/hideuvpn/android-google-play-store) |
| [XJP-GIT/AntiZhaPian](https://github.com/XJP-GIT/AntiZhaPian) | 3,159 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/XJP-GIT/AntiZhaPian) |
| [jerrykuku/luci-app-ttnode](https://github.com/jerrykuku/luci-app-ttnode) | 89 | 超过 1777 天无代码提交 | [进入取消 Star](https://github.com/jerrykuku/luci-app-ttnode) |
| [KevinSHIT/NaiveSharp](https://github.com/KevinSHIT/NaiveSharp) | 97 | 超过 2222 天无代码提交 | [进入取消 Star](https://github.com/KevinSHIT/NaiveSharp) |
| [prasmussen/gdrive](https://github.com/prasmussen/gdrive) | 8,935 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/prasmussen/gdrive) |
| [tostercx/GTAO_Booster_PoC](https://github.com/tostercx/GTAO_Booster_PoC) | 2,859 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/tostercx/GTAO_Booster_PoC) |
| [ilxp/luci-app-ikoolproxy](https://github.com/ilxp/luci-app-ikoolproxy) | 501 | 超过 632 天无代码提交 | [进入取消 Star](https://github.com/ilxp/luci-app-ikoolproxy) |
| [kiddin9/luci-app-dnsfilter](https://github.com/kiddin9/luci-app-dnsfilter) | 123 | 超过 666 天无代码提交 | [进入取消 Star](https://github.com/kiddin9/luci-app-dnsfilter) |
| [h31105/deployX.sh](https://github.com/h31105/deployX.sh) | 416 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/h31105/deployX.sh) |
| [jerrykuku/openwrt-package](https://github.com/jerrykuku/openwrt-package) | 147 | 超过 1129 天无代码提交 | [进入取消 Star](https://github.com/jerrykuku/openwrt-package) |
| [frainzy1477/luci-app-trojan](https://github.com/frainzy1477/luci-app-trojan) | 120 | 超过 2036 天无代码提交 | [进入取消 Star](https://github.com/frainzy1477/luci-app-trojan) |
| [atrandys/xray](https://github.com/atrandys/xray) | 88 | 超过 1744 天无代码提交 | [进入取消 Star](https://github.com/atrandys/xray) |
| [v2board/v2board](https://github.com/v2board/v2board) | 5,067 | 超过 993 天无代码提交 | [进入取消 Star](https://github.com/v2board/v2board) |
| [ShadowsocksR-Live/iShadowsocksR](https://github.com/ShadowsocksR-Live/iShadowsocksR) | 600 | 超过 951 天无代码提交 | [进入取消 Star](https://github.com/ShadowsocksR-Live/iShadowsocksR) |
| [SuperNG6/Aria2-Trackers](https://github.com/SuperNG6/Aria2-Trackers) | 308 | 超过 2143 天无代码提交 | [进入取消 Star](https://github.com/SuperNG6/Aria2-Trackers) |
| [kakaruoterl/vless_install](https://github.com/kakaruoterl/vless_install) | 29 | 超过 2300 天无代码提交 | [进入取消 Star](https://github.com/kakaruoterl/vless_install) |
| [stupidloud/nanopi-openwrt](https://github.com/stupidloud/nanopi-openwrt) | 5,502 | 超过 964 天无代码提交 | [进入取消 Star](https://github.com/stupidloud/nanopi-openwrt) |
| [atrandys/trojan](https://github.com/atrandys/trojan) | 1,055 | 超过 1333 天无代码提交 | [进入取消 Star](https://github.com/atrandys/trojan) |
| [programthink/zhao](https://github.com/programthink/zhao) | 14,187 | 超过 1953 天无代码提交 | [进入取消 Star](https://github.com/programthink/zhao) |
| [RPRX/v2ray-vless](https://github.com/RPRX/v2ray-vless) | 389 | 超过 1379 天无代码提交 | [进入取消 Star](https://github.com/RPRX/v2ray-vless) |
| [h2y/Shadowrocket-ADBlock-Rules](https://github.com/h2y/Shadowrocket-ADBlock-Rules) | 16,733 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/h2y/Shadowrocket-ADBlock-Rules) |
| [p4gefau1t/trojan-go](https://github.com/p4gefau1t/trojan-go) | 8,381 | 超过 876 天无代码提交 | [进入取消 Star](https://github.com/p4gefau1t/trojan-go) |
| [Jrohy/trojan](https://github.com/Jrohy/trojan) | 5,618 | 超过 966 天无代码提交 | [进入取消 Star](https://github.com/Jrohy/trojan) |
| [mellow-io/mellow](https://github.com/mellow-io/mellow) | 3,533 | 超过 1457 天无代码提交 | [进入取消 Star](https://github.com/mellow-io/mellow) |
| [Dawneng/luci-theme-atmaterial](https://github.com/Dawneng/luci-theme-atmaterial) | 11 | 超过 1509 天无代码提交 | [进入取消 Star](https://github.com/Dawneng/luci-theme-atmaterial) |
| [trojan-gfw/igniter](https://github.com/trojan-gfw/igniter) | 3,270 | 超过 1106 天无代码提交 | [进入取消 Star](https://github.com/trojan-gfw/igniter) |
| [openwrt-develop/luci-theme-atmaterial](https://github.com/openwrt-develop/luci-theme-atmaterial) | 68 | 超过 2454 天无代码提交 | [进入取消 Star](https://github.com/openwrt-develop/luci-theme-atmaterial) |
| [trojan-gfw/trojan-quickstart](https://github.com/trojan-gfw/trojan-quickstart) | 243 | 超过 2055 天无代码提交 | [进入取消 Star](https://github.com/trojan-gfw/trojan-quickstart) |
| [FunctionClub/ZBench](https://github.com/FunctionClub/ZBench) | 1,169 | 超过 2086 天无代码提交 | [进入取消 Star](https://github.com/FunctionClub/ZBench) |
| [veekxt/v2ray-template](https://github.com/veekxt/v2ray-template) | 747 | 超过 2298 天无代码提交 | [进入取消 Star](https://github.com/veekxt/v2ray-template) |
| [HMBSbige/ShadowsocksR-Windows](https://github.com/HMBSbige/ShadowsocksR-Windows) | 6,879 | 作者已正式归档 (Archived) | [进入取消 Star](https://github.com/HMBSbige/ShadowsocksR-Windows) |
| [trojan-gfw/trojan](https://github.com/trojan-gfw/trojan) | 19,750 | 超过 838 天无代码提交 | [进入取消 Star](https://github.com/trojan-gfw/trojan) |
</details>
