# macOS 社区版维护交接

给接手维护 macOS 社区版的人（或 Claude）。用户手册见 [MACOS.md](MACOS.md)；上游遗留的 HANDOFF.md / AGENTS.md 针对 Windows 版，不适用于 macOS 发布。

## 第二批上游 PR：窗口行为（2026-12-16）

- [上游 #36](https://github.com/Wunsch2048/codex-bailong-desktop-pet/pull/36)：分支 `macos-pr4-window`，提交 `af65420`，基于上游 main `f8577f5`（v1.11.0），单个提交。2026-12-16 提交，等待上游审阅。fork 上同一提交的 Source checks（Windows、Linux）均通过。分支用临时 worktree 制作，只从 fork main 挑窗口相关的 hunk，没有合并 fork 历史。
- 包含：
  - `mac_native.py` 全文。
  - `pet`、`daily_report`、`panel_transition`、`hover_hints`、`compact_bubble` 里的 overlay 和 refresh 调用。
  - `surface_policy` 的 Mac 分支（不含 Codex 前台检测）。
  - `desktop`：FullScreenGuard、`sync_full_screen`、面板激活、`hide_card_companions`，以及托盘不接 `recover`。
  - `enhanced`：raise 环境变量、accessory app、浅色方案、`on_reopen`、tooltip、仅限 Windows 的参数提示。
  - `desktop_core` 的让位模式归一。
  - `desktop_settings` 里全屏那一组选项和说明。
  - `roaming_window`、`settings_controls`（减少动态效果）、`popup_motion`（Cocoa 用普通 QMenu），以及 `present_barrier` 的 win32 判断。
- 留在 fork、属于后续「系统服务」一批的内容：
  - `surface_policy.poll_mac_focus`：「仅在 Codex 前台时显示」，依赖 `codex_mac.BUNDLE_ID`。
  - `codex_mac`、`mac_keychain`、`secret_isolation`、`codex_startup` 的 LaunchAgent、`codex_live_status` 的 Unix socket、`codex_connection` 的 Mac CLI 查找、`desktop_services`、`autostart`、`chat_config`、`chat_window` 的 KEY_NOTE、`update_controller` 和 `update_widgets` 的 UNSUPPORTED 守卫。
  - `desktop_settings` 里的非全屏部分：「登录 macOS 时启动」、隐藏 WSL 行、CLI 选择框、更新说明。
  - 构建脚本和文档是第三批。
- PR 与 fork 代码的差异（上游合入后，下次同步时按此处理）：
  - `surface_policy.stack_roots` 改为在开头判断 `(self.api is None and self.mac is None)` 再返回。Mac 上的行为与 fork 相同，冲突时取上游写法。
  - 测试重新分组：`test_macos_160` 的漫游几何 4 项和 `test_mac_platform_services.MacContextMenuTests` 移到新的 `test_mac_window`；`test_macos_upgrade` 去掉了 Codex 前台和素材路径两项。合入后，fork 里重复的用例可以删掉。
  - 三个 Mac 模块已加入上游 `check_source.py` 的 `MODULES`，由 Windows CI 运行，其中仅限 macOS 的用例会跳过。fork 的 `--macos` 列表要去重。
- 踩坑记录：
  - 上游 `check_source.py` 会在每个模块进程里把 `settings_controls._system_motion_enabled` 全局替换成返回 True 的桩。fork 靠在运行器里豁免 `test_mac_full_screen` 绕开；PR 里的减少动态效果测试改为加载一份全新的 `settings_controls` 副本，不依赖运行器。
  - `status_indicator.unread` 是 `(session, turn)` 元组列表，不是集合。实机探针如果写成集合，`conversation_roster.selection` 会因为 `reversed(set)` 抛错，而 offscreen 单测发现不了。
  - 用合成的 `QContextMenuEvent` 探右键菜单，本分支和 fork 各 5 次里都有 1 次菜单刚弹出就关闭，属于事件时机问题，不是代码差异。上游 main（`f8577f5`）同一操作会在 `popup_motion.py:143` 段错误退出（exit 139）。
  - 上游 main 在 Mac 上还有两处问题，要等系统服务一批修：没有 `APPDATA` 时 `autostart_enabled()` 抛 KeyError（不是 OSError）；`SecretStore` 调用 `ctypes.windll`，保存密钥时抛 AttributeError。
- Mac 验收，用本分支源码、隔离数据目录、拦截音效：
  - 与上游 main 对照：测试从 1260 项增加到 1281 项，9 个模块、18 项失败两边相同。`test_report_cold_surface` 由失败变为通过。
  - 实机探针：右键菜单、三档层级、全屏让位开关、全屏期间的未读提醒、展开收回后的 alpha 和 ignoresMouseEvents、collectionBehavior。
  - FullScreenGuard 扫描：中位数 0.32 ms，p95 0.46 ms，线程 CPU 0.14 ms（2 块屏、18 个窗口）。
  - 实际切换桌面空间这次没有手动复测。
- 探针脚本在 scratchpad 的 `repro/`（会话临时目录，可能被清理）：`rightclick_probe.py`、`rightclick_repeat.sh`、`layers_probe.py`、`fullscreen_probe.py`、`recheck_probe.py`、`unread_spaces_probe.py`、`degraded_probe.py`，以及按 hunk 切补丁的 `hunks.py`。

## 1.11.0 同步（2026-12-16）

- 分支 `codex/macos-1.11.0` 在 fork main `bb16ec1`（含 PR #7 的 1.10.0 同步）上合并上游 main `f8577f5`（发布标签 v1.11.0 为 `bc3fc57`，期间还有 v1.10.1），Mac 版本由 `version.py` 推出 1.11.0-mac.1。1.10.0-mac.1 没有公开发布，下一个公开版直接用 1.11.0-mac.1。2026-12-16 经用户确认，通过 fork PR #8 以合并提交方式并入 main，同日经用户授权公开为预发布 1.11.0-mac.1（标签指向 `3245b1b`，从 `release/macos-1.11.0-20261216-011804` 上传，匿名下载逐字节一致）。合并时 Windows、Linux CI 通过，macOS 任务仍在排队等 GitHub 运行机器。
- 6 处冲突的处理：
  - `storage_locations.install_root`、`index_maintenance.plain`、`codex_startup` 的 `data_dir` 和 `install_root`：上游已改成跨平台写法（`default_data_dir()`、`system_alias` 加 `reparse`），以上游为准。fork 的 `platform_paths.install_root` 因此没有调用者，已删除。
  - `desktop_settings`：沿用上游 `program_updates_supported` 的写法，保留 Mac 的「到本仓库 Releases 下载新版」提示。
  - `tools/check_source.py`：上游在默认列表里加了 4 个模块，`--macos` 列表也一并加入，在 Mac 上都能通过。
  - `test_conversation_navigation`：上游新增的两个 Windows 应用商店启动测试在 Mac 上跳过。
- 自动合并后另需处理：
  - `test_storage_locations` 的 `import sys` 被合并去掉了，已补回。
  - `test_session_lifecycle_review` 新增的两个 Windows 启动测试在 macOS 上跳过，因为 Mac 通过 `codex_mac` 打开 Codex。Linux 仍照常运行。
  - 上游把 `codex_connection.py`、`codex_live_status.py` 改成了 LF，fork 一侧也改回 LF。与 upstream 相比，`git diff --stat` 和加 `--ignore-cr-at-eol` 的结果一致。
- 审计：fork 删掉的上游代码行与 1.10.0 相比没有增加，只有检查列表那一行换成了新写法。上游新增的 Win32 调用（`PeekNamedPipe`、`winreg`、PowerShell、应用商店启动）都在平台判断之后。Mac 的实时状态仍走 `_run_unix`，打开 Codex 和识别桌面进程走 `codex_mac`。这次没有新增菜单或弹窗类。
- 验证：`check_source.py --macos` 110 组、1307 项通过，`compileall` 通过。真实 Cocoa 下的右键胶囊探针结果：菜单 7 项正常弹出；点「退出桌宠」后退出码为 0，错误日志为空；主目录没有生成 BailongEnhanced。探针拦截了 afplay，过程静音。
- 测试包 `release/macos-1.11.0-20261216-004720`：`codesign --verify --deep --strict` 通过，sha256 校验通过，版本 1.11.0-mac.1，arm64，DMG 78,722,388 字节。包内的 `popup_motion` 带有 cocoa 判断，`platform_paths` 不再定义 `install_root`。用隔离数据目录冷启动冻结包，12 秒后仍在运行，错误日志为空。
- 实机探针（2026-12-16）：在 M1 Pro 双屏上从源码启动，数据目录隔离，在进程内向真实 Cocoa 窗口发送事件，并用 `CGWindowListCopyWindowInfo` 读取系统的窗口顺序，全程拦截 afplay。
  - 三档层级：置顶时卡片的 NSWindow 层级为 8，在其他 9 个普通窗口之前；普通为 0；置底为 -1，排在全部 9 个普通窗口之后。切回置顶后恢复 8。置顶时打开数据面板，面板层级为 8，排在卡片前面。
  - 菜单栏菜单内容完整：查看状态、和白龙聊天…、桌宠设置…、隐藏全部组件、找回组件并关闭穿透、退出桌宠。
  - 全屏让位：由另一个进程在卡片所在的屏幕上进入原生全屏。开启让位时，卡片在全屏期间隐藏，也不在屏幕窗口列表中，退出全屏后恢复。关闭让位时，卡片一直显示在全屏应用上。全屏窗口在另一块屏幕时不让位，与「仅限桌宠所在屏幕」的规则一致。
  - 数据面板的日报、额度页，以及卡片的截图显示正常。额度窗口为 4320 分钟时，卡片标签显示成「4320...」。这是上游按分钟命名非 5 小时、一周窗口造成的，不是 Mac 专属问题。
  - 隔离目录里没有人物动画，用户日常也隐藏人物，所以置顶时人物与卡片的前后顺序这次没有测到。
- 用户实机点按（2026-12-16）：测试包右键胶囊正常；v1.11 新的状态提醒和界面动效看起来自然。
- 菜单栏图标双击不能找回组件。设置了 `setContextMenu` 后，第一下单击就会弹出原生菜单并进入菜单跟踪，第二下只会关掉菜单，Qt 收不到 `DoubleClick`。`desktop.py` 里只认双击的 `reasons` 判断从最初的 Mac 移植（`cbe2f80`）起就没有生效过。经用户确认按 macOS 习惯处理：Mac 上不连接托盘的 `activated` 恢复，改用菜单里的「找回组件并关闭穿透」或再次打开 App 来找回，并修正了 `docs/MACOS.md` 的说明。回归测试为 `test_macos_upgrade.test_menu_bar_clicks_never_recover_and_menu_offers_recovery`，去掉修复后会失败。
- 发布前还要做：人物显示时置顶的前后顺序（需先下载动画）。另外，`test_desktop` 在 Mac 上有 3 个失败、4 个错误，与本次改动无关，它也不在 `--macos` 列表和 CI 里。

## 1.10.0 同步（2026-12-03）

- 分支 `codex/macos-1.10.0` 合并上游 main `96c3c02`（发布标签 v1.10.0 为 `9394b91`），Mac 版本由 `version.py` 推出 1.10.0-mac.1。2026-12-16 经用户确认，通过 fork PR #7 以合并提交方式并入 main，尚未发布。CI 上 Windows、Linux 偶有超时或进程意外退出，同一提交重跑可通过；macOS 任务多次因 GitHub 没有空闲的 arm64 运行机器未能开始，Mac 以本地 `check_source.py --macos` 和真机右键验收为准。
- 上游已收下 PR #30、#31：`platform_paths.app_root()`（只有真实 `Name.app/Contents/MacOS` 才映射到 Resources）、`storage_locations.system_alias()`、`typography` 的 Mac 备用字体、FFmpeg 选择框和 afplay 点击音效，合并时这些地方都以上游实现为准。`platform_paths.py` 只在上游函数之外叠加 fork 的 `install_root`、LaunchAgent 系列和 `background_python`。
- 上游 v1.10.0 在置顶时用 `WindowAPI.stack_topmost_below` 把人物和卡片保持在相邻层级，并在 `record_state` 里定时修正。Mac 由 AppKit 窗口层级和 `can_raise_bubble` 处理置顶，所以 `stack_roots` 先判断 `self.api is None`，再走 Mac 分支，置顶时直接返回；`sync_attached_panel_stack` 对没有 Windows API 的置顶同样直接返回。这个顺序还能让上游用假对象构造的 `test_surface_policy` 不用改。
- 托盘菜单改用上游的 `popup_motion.ContextMenu`，同时保留 Mac 菜单栏点击不触发恢复的规则。菜单栏菜单走原生 NSMenu，还没在真机上点开核对。
- 测试包右键胶囊会闪退（2026-12-15 用户实测）：上游 1.9.0 起右键菜单改用 `AnimatedContextMenu`（Python 继承的 QMenu）。在 PySide6 6.9.2 + Cocoa 下，调用它的 `exec` 时 `QMenu::exec` 拿到空对象，进程在菜单出现前就 SIGSEGV 退出。用最小脚本可以稳定复现，普通 `QMenu` 不会。修复：`ContextMenu` 在 `cocoa` 上与 Windows 一样返回普通 `QMenu`，Linux 仍用动画菜单。回归测试在 `test_mac_platform_services.MacContextMenuTests`，去掉修复后会失败。离屏测试测不到这类崩溃，以后上游新增菜单或弹窗类，需要在真实 Cocoa 下实际弹出一次。
- 上游新增的 `native_coordinates` 只用 Win32 API，所有调用点都有 `sys.platform=='win32'` 判断。`requirements-enhanced.txt` 里 `comtypes` 已限定为 Windows 安装。
- 合并后有 4 个共享文件被 `ignore-cr-at-eol` 合成了混合换行，按上游改回 LF。与 upstream 相比，`git diff --stat` 和加 `--ignore-cr-at-eol` 的结果一致。
- 验证：`check_source.py --macos` 99 组、1156 项通过；`compileall` 通过；隔离 LOCALAPPDATA 的源码启动 12 秒后仍在运行，错误日志为空，主目录没有生成 BailongEnhanced。`test_surface_policy` 测试收尾时会打印 `DesktopPet already deleted`，纯上游代码在 Mac 上同样会出现，不影响结果。
- 发布前还要做：原生窗口三档层级和置顶下人物、卡片的前后顺序，菜单栏菜单，全屏让位，冻结包和 DMG，以及额度估算新界面在 Mac 上的显示。

## 1.8.0 同步（2026-11-18）

- 1.8.0-mac.1 合并上游 main `752f0893`，对应发布标签 v1.8.0（`cb130091`）。fork PR #4 已合入，预发布标签指向 `5f8b2bc`。两份附件已匿名下载核验，见 [验收记录](releases/v1.8.0-mac.1.md)。
- `surface_policy` 共享窗口状态和前台开关。Cocoa 用 `mac_native` 设置 AppKit 层级；Qt 的置底标志在 Mac 上不生效。Qt 显示、重建窗口或切换鼠标穿透后重新应用层级。浮窗跟随所属卡片，置底编辑时临时使用正常层。遍历浮窗前用 `shiboken6.isValid` 排除底层已释放的 Qt 对象；离屏测试不访问 NSView。
- 用户主动打开聊天和设置时，先解除卡片的鼠标穿透，再请求键盘焦点。Cocoa 会拒绝让仍处于输入穿透状态的窗口成为 key window。用实际 `NSWindow.isKeyWindow` 和设置数值输入验证。
- Mac 只在开启「仅在 Codex 前台时显示」时查询 AppKit 前台 bundle ID。全屏让位优先；退出全屏后按当前前台状态和用户设置恢复。继续保留 Mac 原生菜单栏入口及主动打开设置、聊天时的输入焦点。
- 素材页的归档续传走 `MaterialStore`，与 `UpdateController` 的程序和动画补丁入口独立。保留 Mac 补丁守卫，续传后的素材仍需完整校验。

## 1.7.0 同步（2026-11-14）

- 维护基线为上游 v1.7.0（14fc85a4）加已合并的 macOS 路径 PR #28（817ee63），Mac 版本 1.7.0-mac.1（`MAC_VERSION` 由 `version.py` 的 1.7.0 推出）。分支 `codex/macos-1.7.0`，验证见 [1.7.0-mac.1 验证记录](releases/v1.7.0-mac.1.md)。
- `platform_paths.py` 现为上游与 fork 共有文件：上游提供 `data_dir(fallback)` / `local_appdata(fallback)`（Windows/Linux 保持原 LOCALAPPDATA 表达式，`enhanced.py` 以 `data_dir(ROOT)` 调用），fork 在同一文件保留 LaunchAgent 系列（`install_root` 已在 1.11.0 同步时删除，改用上游 `storage_locations.install_root`）、`background_python`、`app_root`、`NO_WINDOW`、`BUNDLE_ID`。下次合并以上游函数为准，只叠加 fork 辅助函数。
- `codex_connection.data_home` 的 WSL 守卫已由上游 #28 实现（清理引号、空白、变量展开后再判断 `\\wsl$` 路径），fork 不再有独立改动。
- 应用内更新：上游 `app_updates.program_updates_supported()` 已在非 Windows 返回 False；设置页只用它判断，macOS 文案保留；`update_controller.UNSUPPORTED` 仍整体关闭 macOS 的检查与下载（含动画补丁），不要删。
- 上游 1.7.0 新增 `cryptography`（ChatGPT 套餐的 ID Token 验签），本地 `.venv` 需按 requirements 补装，否则冻结包缺依赖。ChatGPT 套餐凭据在 Mac 上经 `desktop_services.SecretStore` 落到登录钥匙串，服务名与闲聊密钥相同（账户名 `active`），尚未在 Mac 实测。
- fork 在共用文件中的改动（下次同步需逐条保留或确认上游已等价处理）：
  - `panel_transition.present_barrier`：先判断 `sys.platform == 'win32'` 再调用 DWM。测试会把 `platformName` 模拟成 windows，非 Windows 主机上没有 `ctypes.windll`。
  - `test_upgrade_settings`：macOS 上把临时目录 resolve 到 `/private/var`，否则部署路径保护把 `/var` 系统别名当成链接拒绝（被测的是 Windows 部署逻辑，生产规则不变）。
  - `test_update_integration.UpdateCancellationTests`：与同文件其他用例一样，用 `update_controller.UNSUPPORTED=False` 夹具测试 Windows 更新流程。
  - `test_linked_cards` 互补混合用例：非 Windows 的 alpha 下限为 253（Windows 仍为 254）。Apple Silicon 光栅路径在混合中段恒定少 2 个最低位，与权重无关；把 `CompositionMode_Plus` 改回 source-over 的变异测试会降到 246 而失败，仍能拦截原缺陷。
  - `check_source.py --macos`：Mac 追加列表去掉已在上游 MODULES 中的模块，避免 `test_enhanced_core` 重复执行。
- 共享文件按上游换行统一：上游 1.7.0 已把部分文件改回 LF（如 `enhanced.py`、`hover_hints.py`、`panel_transition.py`），合并后用脚本比较每个共享文件与 upstream 的换行风格，混排的直接按上游转换。

## 1.6.0 移植（2026-11-08 合并并发布 1.6.0-mac.1 预发布）

- 当前维护基线为上游 v1.6.0（18a9ba43）及发布后首页提交 214d1534，Mac 版本 1.6.0-mac.1，公开入口为 v1.6.0-mac.1 预发布。
- 新增前台窗口几何读取用于窗口避让：AppKit 前台 PID、Quartz 普通可见窗口边界，仅取所在屏幕交集；不查询标题或截图。Retina 坐标保持全局逻辑点，不再除以 DPR。
- 新版 API 价表、计价设置和额度 CLI 启动失败记录必须通过 platform_paths.data_dir；上游新文件若写 `LOCALAPPDATA` 回退主目录，Mac 会在 `~` 下建 BailongEnhanced，合并后需 grep 检查。所有自动测试都设置了 LOCALAPPDATA，回归须清空环境变量断言 Application Support。
- 上游自 v1.6.0 起以 CRLF 提交，fork 原为 LF。合并后共享文件按上游换行统一（与上游仅换行不同的文件直接取上游字节），否则会混排且 PR 差异被换行淹没；Mac 独有文件保持 LF。检查：`git diff --stat 214d153 HEAD` 应与加 `--ignore-cr-at-eol` 时接近。
- 旧库整理在 Mac 复用 storage_locations.plain，仅规范化系统别名，继续拒绝用户链接。
- 新速率/服务状态浮窗继承 HintBubble，已共用 mac_native.overlay；活动区编辑器在卡片内部，无需另建原生窗口。
- Mac 检查入口：`.venv/bin/python tools/check_source.py --macos`。Windows 安装事务、历史安装清理及 PE 裁剪留在 Windows job；减少动态效果测试不使用强制启用动效的夹具。
- 验证及人工验收结果见 [候选验证记录](releases/v1.6.0-mac.1.md)。PR #2 经用户确认以合并提交方式并入 main（保留上游合并历史，不要 squash）；用户授权在高清素材、Chrome 前台窗口避让路线和性能对照未验收时发布，这些已列入 Release 已知限制，下次发布前优先补测。

## 1.2.1 移植记录（2026-10-30）

- 当前维护基线为上游 v1.2.1（c725ede），Mac 版本 1.2.1-mac.1。验证见 docs/releases/v1.2.1-mac.1.md。
- Mac 仅提供通用全屏让位：开关对应 off/game_video，非关闭旧模式统一迁移为 game_video，完成提醒不抢回显示。
- 当前 macOS 的 Chrome 将原生全屏拆成工具栏和内容窗口；检测需按同一 PID 合并矩形覆盖，不能只比较单个窗口。必须保留普通最大化留下菜单栏间隙的反例。
- storage_locations 的用户目录必须走 platform_paths；仅规范化 /var、/tmp、/etc 的系统别名，继续拒绝用户符号链接。
- 原生 HWND/GDI 测试的 platformName 模拟不会提供 WinDLL；跨平台过渡测试需要单独模拟 native_landing.publish，Windows ABI 测试只在 Windows 执行。
- GitHub macOS runner 可能开启减少动态效果；断言中间动画帧的测试须显式固定 motion_enabled，另保留减少动态效果测试。
- Mac 菜单栏使用原生 tooltip，不安装 Win32 鼠标钩子；卡片提示窗口仍注册 mac_native.overlay。

## 仓库与分支

- 本仓库是上游 Wunsch2048/codex-bailong-desktop-pet 的 fork。`main` = 上游代码 + macOS 移植 + macOS 版 README。
- 保留 Windows 与上游的全部文件，便于干净同步；个人调整用配置隐藏，不删除代码。
- `macos-1-platform`、`macos-2-window`、`macos-3-build` 三个分支对应上游 PR #7 至 #9，已于 2026-10-25 被上游关闭。`macos-3-build` 被上游 README 链接过：不要 force-push，不要删除这三个分支。
- 上游作者在 issue #5 中邀请基于最新 main 分批合入 macOS 源码，约定顺序为路径、窗口行为、构建脚本与文档。路径一批已作为 #28、#30、#31 合入；窗口行为一批为上游 #36（分支 `macos-pr4-window`）。Codex 联动与系统服务不属于这三批，需另提一批。DMG 继续在本 fork 发布。
- 终端里的 `gh` 默认仓库可能指向上游，务必带 `-R Kki1ds/codex-bailong-desktop-pet`。

## 维护策略

- 只跟上游次版本和主版本（1.1.0、2.0.0 等）；补丁版本只在严重问题时跟。尽力维护。
- 每个 Release 注明基于的上游版本、测试设备和已知限制。

## 发布流程

1. `git remote add upstream https://github.com/Wunsch2048/codex-bailong-desktop-pet.git`（如未添加），`git fetch upstream`。
2. `git merge -X ignore-cr-at-eol upstream/main`，逐个解决冲突，不整文件覆盖。
3. 对照下面“合并时必须保留的 Mac 专属代码”逐项检查。
4. 在 Mac（Apple Silicon）上实测：测试、源码启动、全屏让位、Codex 联动、登录启动等，见 MACOS.md 验收记录。
5. `build_macos.py` 从 `app/version.py` 派生 `MAC_VERSION`（形如 `{上游版本}-mac.N`）。同步新上游版本时从 `-mac.1` 开始，同一上游版本再次发布时递增 N。记录基线提交和验收结果，公开版入口在发布后更新。
6. `python build_macos.py --cards-only --dmg`，产物在 `release/macos-<版本>-<时间>/`，含 .dmg 与 .sha256；脚本不会删除旧构建。
7. 发布以当轮用户授权为准。获准发布后创建草稿、上传校验完整的资产，再公开为预发布。
8. 不要向 Release 以外的位置上传安装包；仓库里不提交构建产物、凭据或日志。

## 合并时必须保留的 Mac 专属代码

- `KeychainStore.read()` / `remove()`（闲聊密钥走登录钥匙串）。
- `typography.py` 中的 `platform_paths.app_root()`（冻结应用的资源路径；上游已合入，确认没有被改回 `Path(__file__)` 即可）。
- `codex_connection.wsl_supported()` 守卫：macOS 上不显示、不使用 WSL 来源，不调用 wsl.exe。
- `FullScreenGuard`：跳过 `AquaAppearanceHelper`，并跳过所有者位于 `/System/Library` 下的窗口（否则切换外观时的淡入淡出会误触发让位）。
- `desktop_services.py` 的分支顺序：先 macOS，再 WSL，最后 Windows；`update_controller.py` 的 macOS UNSUPPORTED 守卫（应用内更新在 macOS 关闭）。
- `surface_policy.stack_roots`：先判断 `self.api is None` 再走 Mac 分支，Mac 置顶时直接返回，其余层级调用 `mac_native.stack_card`；`desktop.sync_attached_panel_stack` 在没有 Windows API 且置顶时直接返回。上游的 `stack_topmost_below` 只给 Windows 用。
- `desktop.py` 托盘：Mac 上不把托盘 `activated` 接到 `recover()`。菜单栏图标的每次点击都会打开原生菜单，收不到双击；找回组件靠菜单项或再次打开 App。上游改托盘激活逻辑时保留这个平台判断。
- `popup_motion.ContextMenu`：`cocoa` 平台返回普通 `QMenu`，不要用 `AnimatedContextMenu`（会在 `QMenu::exec` 里闪退）。
- 应用标识 `BUNDLE_ID = io.github.wunsch2048.bailong-enhanced`（在 `platform_paths.py`），不要改，否则登录项、钥匙串授权和数据目录都会受影响。

## 已报给上游、fork 暂自行修复的共用代码

同步上游时逐条查看上游是否已修：已修则改用上游实现并删除 fork 改动，保留回归测试作为验证；未修则保留 fork 改动。

- [上游 #25](https://github.com/Wunsch2048/codex-bailong-desktop-pet/issues/25)（2026-11-08 提交）：Codex 在 `task_complete` 后为同一 turn 补写后台命令的 `item_completed`，会话被重新判为执行中。**上游 v1.7.0 已修复**（`Session.completed_turn` 及 `item_completed` 分支同 turn 忽略），1.7.0 同步时 `enhanced_core.py` 改为与上游字节一致，删除 fork 的 `b99f6a6` 改动；fork 回归测试保留在 `test_enhanced_core`（`test_late_tool_completion_after_complete_emits_nothing`，为避免与上游同名用例互相覆盖而改名；`test_tail_seeded_completion_ignores_late_tool_record`），继续由 `check_source.py --macos` 执行。目前没有 fork 自行修复的共用代码。

## 给用户的命令规则

- 在 Mac 上给用户的命令用 `python`，绝不用 `python3`：`python` 是 Homebrew Python 3.12，系统 `python3` 是 3.9 且 pip 证书损坏。
- 别名在非交互 shell（脚本、Remote Control）里不生效，那里请写 `/opt/homebrew/bin/python3.12`。
- `pip install` 需要加 `-i https://pypi.org/simple`。

## 环境事实

- 签名：只有免费 Apple 开发者账号，没有 Developer ID，无法公证；发布的 dmg 为 ad-hoc 签名，用户需右键打开。
- 云端（Linux）会话只能离屏跑测试，不能验证窗口行为；全屏让位、钥匙串、登录启动必须在真实 Mac 上由用户验收。
- 上游已在 README 中指向本 fork 的 macOS 版。作者没有 Mac，只能核对 Windows 和 Linux 不受影响，所以分批合入的 PR 要把 Mac 逻辑放在平台判断里，并附 Windows、Linux CI 结果和 Mac 实测记录。
- 性能结论按版本与场景重新测量；本次短场景数据见发布说明，不沿用旧版约 37% CPU 的记录。
