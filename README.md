# Codex&GPT桌宠数据中心 | 你桌面的龙娘小助手

在桌面查看 Codex 任务状态、完成提醒、账户额度和 Token 用量，也可以让白龙陪你一起工作。支持仅卡片使用，人物动画按需下载。

**[Windows 首次安装](https://github.com/Wunsch2048/codex-bailong-desktop-pet/releases/download/v1.11.0/bailong-desktop-pet-1.11.0-setup.exe)** | **[程序更新](https://github.com/Wunsch2048/codex-bailong-desktop-pet/releases/latest)** | [Linux 预览版](#linux--niri--kde) | [macOS 社区版](#macos)

Windows 当前公开版 **v1.11.0**。在线安装器直接获取最新累计程序；已有用户可在“设置 → 维护 → 软件更新”升级，无需逐个安装旧补丁。升级保留设置、统计和已下载素材。

![白龙桌宠封面](docs/media/cover.png)

**[下载 macOS 社区版 1.11.0-mac.1](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases/tag/v1.11.0-mac.1)**

<a name="macos"></a>

## macOS 社区版

macOS 社区版由 [Kki1ds](https://github.com/Kki1ds) 在本 fork 维护，不是上游官方版本，上游作者没有 Mac，未在 Mac 上验证。界面、数据和动画与 Windows 版共用同一套代码，macOS 专属的部分（路径、Codex 发现、钥匙串、登录启动、窗口行为、构建）集中在独立模块中，Windows 行为不变。完整说明见 [docs/MACOS.md](docs/MACOS.md)。

| 项目 | macOS 社区版 |
| --- | --- |
| 当前版本 | [1.11.0-mac.1（预发布）](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases/tag/v1.11.0-mac.1)，基于上游 v1.11.0（`bc3fc577`） |
| 测试环境 | M1 Pro，macOS 27.2.1，双屏，ChatGPT.app 内置 Codex CLI |
| 不在范围内 | Intel Mac 未测试；不声明兼容所有 macOS 版本（最低设为 macOS 12） |

### 下载

| 文件 | 用法 |
| --- | --- |
| [Apple Silicon DMG](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases/download/v1.11.0-mac.1/BailongEnhanced-1.11.0-mac.1-macos-arm64.dmg) | 双击打开，把 `BailongEnhanced.app` 拖到旁边的“Applications”文件夹 |
| [SHA-256 校验文件](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases/download/v1.11.0-mac.1/BailongEnhanced-1.11.0-mac.1-macos-arm64.dmg.sha256) | 在下载目录运行 `shasum -a 256 -c BailongEnhanced-1.11.0-mac.1-macos-arm64.dmg.sha256` |

DMG 约 78.7 MB，自带 Python 与 Qt。本机需有 Codex 桌面端（ChatGPT.app）或 Codex CLI。安装包只含卡片，人物动画可在「设置 → 角色与素材」下载，校验后使用。

应用使用 ad-hoc 签名，未公证。首次打开时会提示无法验证开发者：在 Finder 中右键 .app 选择“打开”，或在 系统设置 → 隐私与安全性 中点“仍要打开”。

### 数据与隐私

设置和统计保存在 `~/Library/Application Support/BailongEnhanced`，源码运行和 .app 共用；升级时用新版替换旧版即可，设置和已下载的动画保留。桌宠不修改 Codex 的配置和登录凭据；闲聊密钥存放在登录钥匙串中，不写入文件。安装包不含账号、会话、个人设置或凭据。

### 本版更新

同步上游 v1.9.0 至 v1.11.0：任务状态换用新图标，完成提醒单独计数；周额度分段估算，历史额度图标出容量估算；柱状图悬停显示成本；数据面板重新排版，切换页面和会话的过渡更连贯。菜单栏图标单击打开菜单，找回组件请在菜单中选择或再次打开应用。110 组自动回归及 Mac 原生窗口、全屏让位验收通过，详见 [1.11.0-mac.1 验收记录](docs/releases/v1.11.0-mac.1.md)。

### 已知限制

- 没有应用内更新，不要在 macOS 上使用上游的 Windows 安装器或补丁包；新版请到本仓库 Releases 下载。
- 不支持 WSL 连接来源（Windows 专属），设置中不显示该选项。
- 人物显示时与卡片的前后顺序、混合缩放、普通桌面空间切换、注销再登录自动启动及公开轻量和高清素材包完整下载仍待人工验收。
- 其余限制见 [docs/MACOS.md](docs/MACOS.md#已知限制)。

### 维护范围

尽力维护，不承诺跟进每个上游版本：上游发布次版本或主版本（例如 1.1.0、2.0.0）时，同步代码、在 Mac 上实测并发布新的 macOS 包；补丁版本一般不单独跟进，影响使用的严重问题除外。macOS 相关问题请在 [本仓库 Issues](https://github.com/Kki1ds/codex-bailong-desktop-pet/issues) 反馈；Windows 版问题请到上游。

### 从源码运行

```bash
brew install python@3.12
/opt/homebrew/opt/python@3.12/bin/python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-enhanced.txt
.venv/bin/python app/enhanced.py
```

本机构建 .app：`.venv/bin/python build_macos.py --cards-only`，加 `--dmg` 同时生成安装镜像，详见 [docs/MACOS.md](docs/MACOS.md#构建-app)。

## 最近更新

### v1.11.0

- **任务状态**　卡片和胶囊换用新图标，区分思考、执行、回复和等待协作。需要你确认或输入时优先提示。完成提醒单独计数，点标题旁的勾号即可标为已读。
- **会话与动效**　修复旧会话恢复工作时短任务漏报、翻页跳回和会话行重复的问题。切换会话和页面时过渡更连贯，卡片变高或变矮时图表和数字不再从头播放。修复切页期间误触按钮、仅显示卡片时位置跳动和角色隐藏后计时器频繁唤醒的问题。
- **Codex 联动**　点击标题可打开商店版或独立安装的 Codex。实时通道受限时，可用已启用并信任的本机钩子显示上下文压缩。手动压缩保留已有的未读提醒。
- **额度与账号**　当前周期跟随最新有效重置时间，切换套餐后历史周期也保留最后一次有效读数。修复切换套餐后沿用旧额度、切换数据目录后带入旧提醒的问题，过滤无关额度和异常读数。
- **托盘额度**　修复额度有余量时托盘仍显示空圈的问题。连接恢复后自动补发最新图标，5 小时额度暂不可用时优先显示同次读到的周额度。
- **Token 与成本**　修复周期交界重复计数、协作子会话首笔成本漏算、日志改写后旧用量残留，以及回合结束后旧速率仍在更新的问题。
- **数据面板**　调整日报、模型、额度、成本和日历的排版，修复日期筛选、回合排序和明细刷新问题。待计价用量不再显示为零元，今日数字不再被提示文字挤成省略号。
- **聊天与设置**　整理服务和模型选项。修复连续请求偶发卡住、切换服务失败后发送目标不一致、长消息截断、重试丢失原回复和连接期间丢失草稿的问题。恢复设置时一并恢复备份中的窗口位置，兼容 Linux 的 niri 桌面。
- **Credits 价表**　适配官方价表说明调整，恢复刷新并保留历史价格。
- **Windows 安装与更新**　程序或数据通过 NTFS 目录联接迁到其他盘后，沿用已核验的目录和原有统计库。

升级后，受影响的历史周期和项目成本会随后台刷新重新核算，保留原始 Token 记录。

[查看 v1.11.0 完整更新与下载](https://github.com/Wunsch2048/codex-bailong-desktop-pet/releases/tag/v1.11.0)

## 主要功能

- **任务联动**：查看思考、编辑、命令执行等状态，接收完成提醒，点击会话名跳转。
- **额度与统计**：额度环、重置倒计时、Token 柱线图、实时速率、日报和项目成本估算。
- **桌宠与卡片**：胶囊、正常卡片和大卡片切换；35 个动作、贴边收纳、四种走动方式及八套主题。
- **日常使用**：托盘找回、全屏让位、集成闲聊、连接诊断、应用内更新和版本回退。

<details>
<summary>查看界面与动效</summary>

![状态卡片](docs/media/update-1.4.0/status-bailong.png)

| 胶囊展开 | 日报展开与收回 |
| --- | --- |
| ![胶囊展开](docs/report/assets/胶囊展开正常.gif) | ![日报动效](docs/report/assets/日报展开收回.gif) |

配图使用合成示例数据，历史界面与当前版本可能略有区别。

</details>

[完整功能与使用说明](docs/使用说明.md) | [全部版本记录](docs/releases)

## 安装与连接

1. 运行顶部的 Windows 在线安装器，无需 Python 或管理员权限。
2. 在本机安装并登录 Codex，发送一次消息，桌宠会自动发现本机数据。
3. 需要人物时，在设置的素材页下载轻量或高清动画；只用卡片可以跳过。
4. 没有数据时，打开“设置 → Codex → 检测连接与额度”。

仅支持 Windows x64。离线安装、程序位置和数据目录见[快速部署](docs/快速部署说明.txt)；WSL 用户见 [WSL 接入](docs/WSL.md)。闲聊需要自行配置模型服务。

Token 与速率统计覆盖本机可读取的记录；项目成本是 API 等价估算，不是订阅实际扣费。更多口径见[使用说明](docs/使用说明.md#数据和能力的范围)。

## 其他平台

### Linux / niri / KDE

Linux 适配源码已合入主分支，预览包由 [helantianshen](https://github.com/helantianshen/codex-bailong-desktop-pet#linux--niri--kde) 社区维护。当前预览 **v1.4.2-linux-preview.5** 面向 CachyOS/Arch x86_64，要求 **glibc ≥ 2.44**；支持 niri 原生 Wayland 与 KDE Plasma X11/XWayland，不代表覆盖所有发行版。

[下载预览包](https://github.com/helantianshen/codex-bailong-desktop-pet/releases/tag/v1.4.2-linux-preview.5) | [Linux 运行说明](docs/LINUX.md) | [KDE 说明](docs/KDE.md) | [包体与限制](docs/LINUX_PACKAGE.md)

### macOS

部分 macOS 适配源码已合入主分支，安装包仍由社区维护。

[Kki1ds 社区版](https://github.com/Kki1ds/codex-bailong-desktop-pet)提供 Apple Silicon DMG，未公证、无应用内更新。[下载与安装说明](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases)以维护者仓库为准。

社区包由对应作者测试和发布，平台问题请前往对应仓库反馈；Windows 安装器和程序补丁不适用于 Linux 或 macOS。

## 安全反馈

微软已完成对提交的 **1.2.1 样本**的复核并移除该样本检测。结论限于该文件；其他版本、文件及卡巴斯基反馈仍需分别核查。[详细进展与处理建议](docs/安全反馈.md)

<details>
<summary>微软复核结果（已脱敏）</summary>

<img src="docs/media/security/defender-1.2.1-review-redacted.png" alt="微软对1.2.1提交样本的复核结果，敏感字段已遮挡" width="560">

用户提供的截图已脱敏并整理版面，邮箱、提交编号和精确提交时间已遮挡。判定文字已对照原图核对。

</details>

## 文档与反馈

[使用说明](docs/使用说明.md) | [开发与构建](docs/DEVELOPMENT.md) | [维护规范](docs/维护规范验证入口.md) | [迭代历史](docs/迭代历史.txt) · [旧版专项记录](docs/archive) | [提交问题](https://github.com/Wunsch2048/codex-bailong-desktop-pet/issues/new/choose)

反馈请附版本、系统缩放和复现步骤，并去掉截图、日志中的私密信息。

## 来源与许可

基于 [jingh12312-rgb/bailong-desktop-pet](https://github.com/jingh12312-rgb/bailong-desktop-pet) 改造。角色形象、原有动作及基础程序来自原项目，增强内容见版本记录。

本项目未统一采用 MIT 许可。发布者获得的公开再分发授权不自动授予访问者商业使用或再分发权；详见 [NOTICE](NOTICE.md)、[原素材说明](docs/upstream/ASSETS.md)及各依赖许可证。

本项目为独立第三方程序，与 OpenAI、Codex 官方无隶属关系。
