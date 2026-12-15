# macOS 窗口行为上游 PR（2026-12-16）

第二批「窗口行为」已作为[上游 #36](https://github.com/Wunsch2048/codex-bailong-desktop-pet/pull/36)提交，分支 `macos-pr4-window`（`af65420`），基于上游 v1.11.0。fork 上的 Windows 和 Linux CI 均通过，Mac 源码检查对照上游 main 没有新增失败，实机探针通过。范围、与 fork 代码的差异、踩坑和后续批次（系统服务、构建脚本与文档）见 [docs/MACOS_MAINTAINER.md](docs/MACOS_MAINTAINER.md) 的「第二批上游 PR：窗口行为」。上游合入后，下次同步按那里的说明处理冲突和重复测试。

# macOS 1.11.0 同步（2026-12-16）

分支 `codex/macos-1.11.0` 在 fork main 上合并上游 main `f8577f5`（v1.11.0），2026-12-16 通过 fork PR #8 以合并提交方式并入 main，同日公开 [1.11.0-mac.1](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases/tag/v1.11.0-mac.1) 预发布，标签指向 `3245b1b`，DMG 和校验文件已匿名下载核验。验收记录见 [docs/releases/v1.11.0-mac.1.md](docs/releases/v1.11.0-mac.1.md)。1.10.0-mac.1 没有公开发布，下一个公开版直接用 1.11.0-mac.1。`check_source.py --macos` 已全部通过，真实 Cocoa 下的右键胶囊探针也正常。测试包在 `release/macos-1.11.0-20261216-004720`，签名和校验已核对。实机探针已验证三档窗口层级、菜单栏菜单内容和全屏让位；用户实机确认测试包右键正常，新的状态提醒和动效自然。菜单栏图标双击不能找回组件，这是最初 Mac 移植就有的问题；经用户确认按 macOS 习惯处理，点击图标只打开菜单，找回组件用菜单项或再次打开 App。人物前后顺序还没测。冲突处理、跳过的 Windows 专用测试和发布前待办见 docs/MACOS_MAINTAINER.md 的「1.11.0 同步」。

# macOS 1.10.0 同步（2026-12-03）

分支 `codex/macos-1.10.0` 合并上游 main `96c3c02`（v1.10.0），2026-12-16 通过 fork PR #7 以合并提交方式并入 main，未单独发布。源码检查和隔离启动已通过。2026-12-15 用户实测发现右键胶囊闪退，原因是上游的动画右键菜单在 Cocoa 下会让 `QMenu::exec` 崩溃；Mac 已改回普通菜单并补了回归测试，详见维护说明。修复后的测试包 `release/macos-1.10.0-20261215-172201` 已由用户在真机右键胶囊确认正常（2026-12-16）；`release/macos-1.10.0-20261203-194143` 是会闪退的旧包，不要再用。菜单栏菜单、三种窗口层级、全屏让位和新的额度估算界面还没在真机逐项验收。冲突处理、置顶层级的 Mac 分支和发布前待办见 docs/MACOS_MAINTAINER.md 的「1.10.0 同步」。

# macOS 1.8.0 社区预发布（2026-11-18）

分支 `codex/macos-1.8.0` 已通过 PR #4 合入 fork main。[1.8.0-mac.1](https://github.com/Kki1ds/codex-bailong-desktop-pet/releases/tag/v1.8.0-mac.1) 指向 `5f8b2bc`，DMG 和校验文件已匿名下载核验。合并源码、签名镜像和验证结果见 [1.8.0-mac.1 验收记录](docs/releases/v1.8.0-mac.1.md)。

# macOS 1.7.0 同步（2026-11-14）

分支 codex/macos-1.7.0，同步上游 v1.7.0（817ee63，含已合并的 macOS 路径 PR #28）。维护与验证见 docs/MACOS_MAINTAINER.md 和 docs/releases/v1.7.0-mac.1.md。

# macOS 1.6.0 移植候选（2026-11-07）

分支 codex/macos-1.6.0，同步上游 214d1534。交付终点为 fork main 的 PR，用户安排独立审核；不合并、不实装、不发布。当前公开入口继续保留 1.2.1-mac.1。维护与验证见 docs/MACOS_MAINTAINER.md 和 docs/releases/v1.6.0-mac.1.md。

速率过期回归在 Mac 托管环境的固定 60ms 等待偶发早于定时器投递，改为最长 2 秒的条件等待，仍不注入新数据或手动调用过期处理器。

远端 CI 的 macos-14 标签在任务启动前返回 unsupported（无执行步骤），已迁移 macos-15 Apple Silicon runner；不将该基础设施失败算作测试失败。

本轮确认的新故障：自动价表/计价偏好绕开 Mac 数据目录；旧库整理拒绝 /var 系统别名，令索引线程提前退出。前者改用 platform_paths，后者复用既有严格路径规则。回归覆盖默认/隔离目录、系统别名和用户链接拒绝。上游 motion_enabled 已改为无缓存入口，Mac 系统策略测试改清 _system_motion_enabled 缓存，并避开 CI 的强制动效夹具。Windows ABI 测试保留在原平台执行。

# macOS 1.2.1 交接（2026-10-30）

Mac 移植基于上游 c725ede，维护和本次验收见 docs/MACOS_MAINTAINER.md 与 docs/releases/v1.2.1-mac.1.md。Chrome 的原生全屏可能拆成同 PID 的多个窗口，需合并矩形覆盖后判断；旧的单窗口精确尺寸比较会漏检。Mac 完成提醒不打断全屏，旧版 Windows 的提醒优先级不适用于该通用模式。上游交接见下节；更早的上游历史已由上游移出 HANDOFF，可在仓库历史中查看。

# 上游交接

当前公开候选 v1.9.0。累计改动见 docs/releases/v1.9.0.md。
