# Atrium 本地开发日志（DEVLOG）

个人开发分支 `local` 的开发记录（2026-12-04 由 `master` 更名），用于 Agent 会话上下文被压缩或丢失后快速恢复现场。

约定：

- 新记录追加在文件顶部（最新在前），不覆盖历史。
- 上游同步必须写明合并区间（`<old>..<new>`）与提交数。
- 只记录事实与结论，不搬运大段代码；文件用仓库相对路径。
- 每条至少覆盖：做了什么、上游新增了什么、冲突如何解决、经验教训、待办。
- **本文件对外可见**（随 `local` 推到个人 fork），写法遵守 `.qoder/rules/privacy-redaction.md`：不写绝对路径、具体应用名与可执行文件路径、`identity`/PID、硬件型号、精确 OS 构建号与账号信息；但错误码、状态位、时序与耗时照旧保留。

---

## 2026-12-07 · 台前调度卡片统一尺寸（本地保留 + 提上游 issue）

- 现象：卡片框同为 172×112 DIP，但 `StageManager::PoseOf` 用 `min(kBoxW/w, kBoxH/h)` 等比缩放并居中——宽窗口撑满宽度、近方形窗口只能撑满高度，于是某张卡片看起来"小半截"，整列左右边缘不齐。
- 做法：改成两轴各自铺满（`w = kBoxW * 0.93^j`、`h = kBoxH * 0.93^j`），叠放的后排仍按 0.93 递减；每张卡片严格同尺寸，不裁切、不留底板。代价是各向异性：16:9 窗口横向压 ~14%，近方形窗口横向拉 ~1.5 倍（文字偏宽）。
- 上游：issue #356 已改用中文（标题与正文），并补充备选方案——若拉伸不宜作默认，就在台前调度设置页加「窗口缩略图策略」：`stageCardFit` 取 `contain | stretch | cover | letterbox`（等比 / 拉伸 / 裁剪 / 留白），需按四侧约定补齐 C++、C#、schema、SETTINGS-PROTOCOL。作者确认后再按流程基于 `upstream/main` 从同名分支提 PR，本方案先留在 `local`（提交 `306cde8`）。
- 经验一：停掉 `release` 里的副本后，guard 会很快把主进程拉起来，重新锁住 `release\Atrium\Atrium.exe`，promote 的 robocopy 会无限重试而卡住；卡住时先看 `robocopy` 进程是否还在跑。
- 经验二：robocopy 被手工中断时返回 1，脚本的 `if ($LASTEXITCODE -ge 8)` 判不出异常，仍会打印 `release ready`；之后必须用 `Get-FileHash` 比对 `dist`/`release` 的 `Atrium.exe`，不能只看脚本输出。

---

## 2026-12-07 · 同步上游 v3.2.0（10 个提交）并更新本机版本

### 1. 同步 `5f90b89..1169372`（10 个提交，tag `v3.2.0`）

- 合并为 `bb8d03d`。上游主线内容：游戏运行时暂停 Atrium（`pauseDuringGames`）、宽度滑块在工作区上限内可见（#343）、边缘召唤/显示器宽度/开始布局同步、休眠全屏截图生命周期、托盘交接加固、设置页英文文案泄漏修正、README 配图改版。
- 6 处冲突，逐处按「上游实现 + 本地语义」裁决：
  - `native/core/settings.cpp`：保留本地 `edgeSoftness`/`edgeLightBoost` 的 clamp，宽度上限取上游 `8000`（本地原为 `4000`）。
  - `settings/Atrium.Settings/BarSettings.Json.cs`：同上，`Width` 上限改 `200..8000`（schema 侧上游已同步为 `max 8000`，四侧一致）。
  - `native/core/shell/tray_actions.cpp`：判定谓词保留本地 `ShouldTryExeForeground(action, allowProgramWake)`（左键/双击先唤出已存在窗口，右键与双击续点不唤），但 `ForegroundExisting` 采用上游新增的 `targetPid` 形参。
  - `native/core/shell/wechat_source.h`：`WeChatRow` 同时保留本地 `official` 注释语义与上游新增 `selfSent`；徽标求和保留本地单参 `SumWeChatUnread(rows)`，追加上游 `AcknowledgeWeChatUnread`/`ComputeWeChatBadgeUnread` 声明。
  - `native/core/shell/wechat_source.cpp`：`PublishInstanceRows` 整段采用上游前台已读/开窗摘要闪烁实现；本地「徽标不计官方号」语义下沉到 `ComputeWeChatBadgeUnread`——抑制条件改为恒含 `r.official`，`blockOfficial` 只作用于通知卡片，形参改无名并加注释说明。
  - `settings/Atrium.Settings/MainWindow.Extras.cs`：保留本地 `_stPinned`/`_stIcon` 控件字段，采用上游 `StackItemsGroup` + `_stFolderVms`/`_stFileVms`/`_stackIconCache` 的新分组列表；本地旧的 `_stList`/`_stFileList`/`_stCount`/`_stFileCount` 已无引用，随上游移除。

### 2. 构建与验证

- `build.ps1 -Ninja` 127 步通过；`-Tests` 增量 80 步编译出全部测试产物。
- 首次 `SettingsChecks` 报 `4-way key mismatch ... missing=[widgetLocation*, pauseDuringGames]`，仍是未带 `-Tests` 沿用旧 `display_settings_tests.exe` 的老问题；补建后 **136 keys (4-way) / 818 C++<->C# 差分 / 19 sliders** 全通过。
- 原生测试 `ctest -R "WeChat|Messenger|Tray|Settings"` 共 99 项：`-j 8` 时 `PersistenceRecoveryTest.SettingsCorruptAndFuture` 偶发失败（并行临时目录竞争），`-j 1` 串行 99/99 通过，单独复跑也通过。
- promote 到 `release`（脚本识别 `v3.2.0`）：`dist`/`release` 的 `Atrium.exe` 写入时间与大小一致，两个进程均自 `release` 启动，`core.log` 有 `catalog: 253 apps`、托盘项解析正常，无 error/crash。

### 3. 收尾与待办

- 卸载注册表已按用户确认同步为 `Atrium 3.2.0` / `3.2.0`（`InstallLocation` 由程序自身指向 `release`，无需手写）。
- 游戏暂停（`pauseDuringGames`）与宽度滑块上限属于上游新能力，本机尚未实测。

### 4. 经验

- 上游 `ShouldAllowExeForegroundFallback(bool)` 只是本地 `ShouldTryExeForeground(action, bool)` 的降级版（丢掉 action 维度）；合并时保留本地谓词、只吸收上游新增的 `targetPid` 形参，可同时拿到「右键不唤窗」语义与更严格的进程匹配。
- 徽标这类“求和口径”冲突不要在两个实现间二选一：把本地口径（官方号永不计数）下沉到上游新函数内部，既保留上游前台已读能力，也不丢本地修复。

---

## 2026-12-04 · 同步上游 10 个提交；托盘面板 span 宽度方案落到 `local`

### 1. 同步 `90fab69..5f90b89`（10 个提交）

- 合并为 `0b9fc0d`。冲突只有 `native/core/ui/tray_panel.cpp` 一处：本地 `158bec8` 的“每次刷新都重算列数”已被上游 PR #280（`98cc9d7`）的 `reflowOnRefresh_` 首次刷新定形取代，取上游版本。
- 工作区未提交的 span 方案（`tray_panel.cpp`/`.h` + 设置中心 `TrayScene`）先 stash 后 pop；pop 时两个文件各有一处**纯注释**冲突（`std::exchange` 那行已自动合并），取本地措辞——宽度改由 span 决定后，注释里“列数决定宽度”的说法不再成立。恢复后与 stash 内容 diff 为空。

### 2. 构建与验证

- `build.ps1 -Ninja` 78 步通过（上游新增 `system_search*`、`taskbar_audio*` 等模块）。
- 首次 `SettingsChecks` 失败：`4-way key mismatch (Settings.ToJson vs schema): missing=[taskbarAppVolume,taskbarAppVolumeStep]`。根因不是合并遗漏：C++ `settings.cpp`、C# `BarSettings`、schema 三侧都有这两个键，是**未带 `-Tests`** 构建沿用了旧的 `display_settings_tests.exe`（4-way 里 `Settings.ToJson` 来自该 C++ 产物）。带 `-Tests` 重编后 129 keys(4-way)/791 差分/19 sliders 通过。
- promote 到 `release`：`Atrium.exe` 与 `dist` 哈希一致，两个进程均自 `release` 启动（启动时间晚于二进制写入），`core.log` 有 `catalog: 352 Windows settings and system tools` / `catalog: 252 apps`，无 error/crash。
- 卸载注册表 `DisplayName`/`DisplayVersion` 同步为 `3.1.0`（`InstallLocation` 已由程序自身指向 `release`）。

### 3. 提交

- span 宽度方案（`Pad()`/`SpanPx()`/`Place()` + `TrayScene` 预览同规则）3 个文件作为一个提交进 `local`；与已合入上游的 PR #280 是两个不同问题（#280 管“面板打开期间不许变宽变窄”，本方案管“左缘锚定托盘入口”）。
- 待办：若作者对“左缘锚定托盘入口”的效果感兴趣，按流程先提 issue 再谈 PR。

### 4. 经验

- 上游新增设置键后，本地 `SettingsChecks` 可能用旧测试产物误报“设置键缺失”：看到 `missing=[...]` 先比 `native/build/**/display_settings_tests.exe` 与 `native/core/settings.cpp` 的时间戳，再判断是否真的缺键，别急着改 C# 侧。
- stash pop 的冲突解决若用了 `git add`，这些文件会停在 Staged；要让工作区回到“仅未暂存改动”，用 `git restore --staged -- <files>`，不影响文件内容。

---

## 2026-12-04 · 个人开发分支 master → local（同名推送 origin）

- 背景：统一 fork 二开约定——个人开发分支固定命名为 `local`，不再占用 `master`/`main` 这类易与上游镜像混淆的名字；本仓库因历史原因一直用 `master`，本次迁移。
- 做法：`git branch -m master local`（工作区未提交改动原样保留）→ `git push -u origin local`；校验 `HEAD` 与 `origin/local` 均为 `0d8a0dd`。
- 现状：`local` 跟踪 `origin/local`；`main` 仍只跟踪 `upstream/main`（只快进）；`origin/master` 经用户确认后已删除（`git push origin --delete master`），删除前已校验它是 `local` 的祖先（`local..origin/master` 为 0 个提交），无历史丢失。
- 同步更新：`.qoder/rules/branch-strategy.md`、`.qoder/rules/privacy-redaction.md`、`.qoder/skills/atrium-local-build-install/SKILL.md` 中所有 `master` 引用改为 `local`（`.qoder/` 已在 `.git/info/exclude`，不随仓库分发）。
- 注意：`.github/workflows/build.yml` 只在 `main` 上触发，推 `local` 不会跑 CI，合入上游后仍需本地构建验证。
- 经验：分支改名用 `git branch -m` 不会动工作区与未提交改动；推新分支后必须 `git push -u origin local` 重建跟踪关系，否则旧跟踪仍指向 `origin/master`，后续 `git push` 会被全局 pre-push 钩子的同名推送校验拦住。
- 收尾：删除远端 `master` 后 `git fetch origin --prune`；远端只剩 `main`、`local` 与历史 PR 分支。

---

## 2026-12-02 · 托盘面板改为“从托盘入口铺到 bar 右端”；跟进 PR #280 评审

### 1. 面板左缘改为锚定托盘入口（`master`，未提交）

- 现象：20 个图标时面板 5 栏，左缘仍不在托盘入口 `^` 上方；用户再次反馈“还是不对齐”。
- 根因：`TrayPanel::Place()` 一直用 `PopupRect(bar_, Size(), PopupAlign::Right)`，右缘钉在 bar 右端、左缘由列宽倒推；只有列数刚好填满“托盘入口左缘 → bar 右端”那段时才看起来对齐（本机约 6 栏）。
- 改动：新增 `SpanPx()`（托盘入口左缘到 bar 右端的物理像素）与 `Pad()`；面板宽度直接取这一段，列数由这段宽度反算（4~6），左右余量由 `Pad()` 吸收；侧边栏、拿不到入口或窄于 4 栏时退回原行为。设置中心托盘预览 `TrayScene` 同步同一规则。`Open()` 增加一行几何日志。
- 验证：`build.ps1 -Ninja` 通过，`SettingsChecks` 119 keys(4-way)/732 差分/18 sliders 通过；promote 到 `release` 并重启，日志 `render: started` 正常。

### 2. PR #280 评审意见：重排限定在会话首次刷新

- 作者意见：`Refresh()` 每次模型更新都重算 `columns_`，面板打开期间图标增减会让面板在用户手下变宽变窄，违反 `columns_` “一次会话内固定”的约定；要求用 `reflowOnRefresh_` + `std::exchange` 限定到首次刷新，并更新头文件注释。
- 处理：分支 `fix/tray-panel-columns` 上提交 `78e3e37`（`Open()` 置位、`Refresh()` 用 `std::exchange` 消费、注释改为 settled at the first refresh），已同名推送 `origin/fix/tray-panel-columns` 并在 PR 留言；`master` 同步采用同样的守卫形式，方便以后与上游重合。
- 验证：在 `.qoder/worktrees/pr280` 工作树（不动 `master` 未提交改动）冷构建 `build.ps1 -Ninja` 通过（`dist ready`，EXIT=0）。
- 待办：等作者复核；若要压成单个提交需改写 `22d1100` 并强推，须先征得同意。

---

## 2026-12-01 · 向上游提 PR #280（问题 1：托盘面板列数重算）

- 上游回复 issue #276：问题 1 采用方案 A、欢迎提 PR；问题 2 决定保持镜像模式现状（理由：接管模式默认开启已能覆盖；镜像模式下点不到时拉主窗口对部分应用语义不对，同程序多开还可能拉起另一个实例），因此本地问题 2 的改动**不提 PR**，只保留在 `master`。
- 分支：`fix/tray-panel-columns`，基于 `upstream/main`（`--no-track`），cherry-pick 本地 `158bec8`，单文件 `native/core/ui/tray_panel.cpp`（+7）。
- 验证：该分支 `build.ps1 -Ninja` 通过；`tray_click_tests` / `shell_taskbar_tests` / `icon_cache_tests` 退出码 0。
- PR：wynter-yaxley/atrium-desktop#280（base `main`），按仓库模板写了 What / How it was verified / Checklist；硬件按既定的对外脱敏规则只写显示器数量、分辨率与「Intel 集显」。
- 已回到 `master` 并重新构建 `dist`，使构建产物与本机运行版本一致（`release` 未动、未重启）。
- 待办：等作者复核。若合并，下次同步上游时本地托盘面板改动会与上游版本重合（改动一致，应无冲突）。

---

## 2026-12-01 · 重写 master 历史清除已泄露文本（远端分支重建）

- 背景：`master` 已公开推送到个人 fork，历史提交里的 `DEVLOG.md` 仍残留绝对路径与具体应用名（当前版本已改，历史未改）。
- 做法：用 `git filter-branch --index-filter` 只重写 `main..master` 的 45 个提交里的 `DEVLOG.md` blob，命中处换成占位符；`main`、tag `v3.1.0` 与其它分支均未动。
- 远端：先删 `origin/master` 再整条重新推送（现为 `184eb49`），已校验远端 ref 与本地一致。
- 校验：`git log -p master -- DEVLOG.md` 中绝对路径、具体应用名、相关可执行文件名命中数均为 0。
- 影响：这 45 个提交的哈希均变化，本文件此前的短哈希引用随之失效；新旧对应关系在 `.qoder/commit-map.txt`（不随仓库分发）。本机保留 `backup/pre-redact` 分支作为旧历史备份。
- 已知残留：GitHub 上旧提交变成不可达对象，可能仍可凭完整 SHA 访问直到服务端 GC；要彻底清除需联系 GitHub 支持。

---

## 2026-12-01 · DEVLOG 自身纳入脱敏范围

- 背景：`master` 会推送到个人 fork（公开），`DEVLOG.md` 因此也是对外内容，与 issue/PR 适用同一套规则。
- 已回改：构建验证里的绝对路径 → 仓库相对路径（`dist\Atrium`）；某个托盘缺陷证据里的具体应用名 → 泛化描述。
- 保留：分辨率（`3840x2160` 等）与图标数、耗时、错误码——它们是复现与结论的必要依据，规则已允许保留分辨率。
- 约定：文件头新增一条“本文件对外可见”的写法约束，后续条目按同样粒度写。
- 历史提交里仍有旧文本（路径与应用名），已按下一步历史重写处理（见上方条目）。

---

## 2026-12-01 · 对外内容脱敏：issue #276 回改与规则固化

- 用户要求：提交代码/issue 时，如非必要不暴露本机软硬件信息，避免个人信息泄露。
- 回改已经公开的 issue #276：应用名与可执行文件路径 → `<app>` / `<path>\<app>.exe`，进程标识（`identity=uid:…`）→ `<redacted>`，精确 OS 构建号 → `Windows 11 26H2`，显卡具体型号 → `Intel 集显`，虚拟显示器型号与用户目录实际路径 → 泛化描述；错误码（`0x80040201`）、状态位（`offscreen=1` / `enabled=0`）、耗时全部保留，不影响复现。
- 新增规则 `.qoder/rules/privacy-redaction.md`：分类脱敏表 + 必须保留的证据字段 + 日志片段写法 + 提交前自查清单。`.qoder/` 已在 `.git/info/exclude`，规则文件不随仓库分发。
- 仓库自查：`DEVLOG.md` / `docs/` / `.github/` 无用户名、内网地址、硬件型号与完整安装路径；本文件先前那条具体应用名已改为泛化描述。`docs/TRAY.md` 里的上游构建号属于原文，不改。

---

## 2026-12-01 · 托盘面板两处上游既有缺陷：列数晚一拍、首次点击弹原生溢出区

两者都是上游既有实现（`tray_panel.cpp` / `tray_actions.cpp` 两侧都没改过），与 v3.1.0 无关。

### 1. 面板列数用的是上一次快照（5 栏而非 6 栏）

- 现象：面板先以 5 栏显示 21 个图标（最后一行只有 1 个），左边缘与托盘入口 `^` 不对齐；下一次打开变 6 栏就对齐了。
- 根因：`TrayPanel::Open()` 先 `icons_ = model_.Icons(), columns_ = Cols()` 把列数**冻结**在打开瞬间的旧列表上（当时 20 个），随后 `model_.Refresh()` 异步才拿到真实的 21 个；`Refresh()` 只重建 `icons_`，从不重算 `columns_`。`tray_panel.h` 的注释写明冻结是为了“新增图标不重排已有行”。
- 日志：`09:47:04 panel opened (20 icons)` → 刷新后 21 个；`09:59:44 panel opened (21 icons)` → 6 栏。
- 修复：`Refresh()` 重建列表后重算列数，但只在**指针不在任何图标上、且无弹出会话**时重排，避免悬停中的行跳动。

### 2. 首次点击面板图标弹出了系统原生托盘

- 根因：`RunClickJob()` 在“没观察到响应”时无条件兜底 `ShowOverflow()`，后者 `Invoke` Explorer 的溢出箭头，把原生溢出区弹出来。
- 日志（某个只活在溢出区的应用）：`uia-invoke hr=0x80040201`（UIA_E_ELEMENTNOTAVAILABLE）→ `legacy-default` 同样失败 → `overflow chevron hr=0` → `click end result=system-tray elapsed=359 ms`；随后再点同一图标 141 ms `observed`，因为溢出区已被打开、元素可用了。图标 `offscreen=1 enabled=0 overflowExists=0`，即只存在于未展开的原生溢出区。
- 附带发现：面板点击传 `allowProgramWake=false`，所以「唤出应用已有窗口」这步被整段跳过，直接落到弹原生托盘；只有通知卡片的点击才允许。
- 修复：新增 `tray::ShouldTryExeForeground(action, allowProgramWake)`（`tray_click.h`），左键/双击一律允许先 `ForegroundExisting`（只显示已存在的窗口，从不启动程序，无系统 UI），失败才仍走原来的 `ShowOverflow`；右键与双击延续不动。删掉 `tray_target.h` 的旧谓词 `ShouldAllowExeForegroundFallback`，`native/tests/tray_click.cpp` 断言同步为 5 条新用例。

### 验证

- `build.ps1 -Ninja -Tests` 通过；`tray_click_tests` → `tray dispatch: all scenarios passed`（exit 0）。
- 已 promote 到 `release\Atrium` 并重启。

### 开启「接管托盘图标」（trayHost）后的实测

- `settings.json` 的 `trayHost` 由 `false` 改为 `true`（备份 `settings.json.bak-trayhost`）。重启后 `tray host: on, apps asked to add their icons again`，宿主列出了全部应用图标（含之前点不动的那个），`Explorer's taskbar came first; moved back (first again)` 说明抢占与保序正常。
- 干净退出：`11:11:49 tray host: off` → `11:11:49 core: exited`，用户确认**原生托盘图标仍在**。历史那次“退出后原生托盘清空”未复现，因此不实施“销毁宿主前广播 `TaskbarCreated`”的兜底修复。
- 由此修正旧结论：那次清空更可能是强杀 Atrium（连带 guard 子进程）+ `hideTaskbar` 遗留 `ABS_AUTOHIDE` 叠加所致，而非析构未广播 `TaskbarCreated`。

### 待办

- [x] 实测：面板列数已随真实图标数重算；开启托盘接管后图标点击改走宿主直投路径，不再依赖 UIA 隔空点击。
- [x] 退出实测：原生托盘图标正常保留，无需额外兜底。
- [x] 已推送：`da4fee5..71a91a2` → `origin/master`。
- [x] 已提上游 issue：wynter-yaxley/atrium-desktop#276（中文，附两处根因、`0x80040201` / `result=system-tray` 日志证据、本地改法；无仓库权限，`bug` 标签加不上）。等作者回复后再决定是否拆 PR。

---

## 2026-12-01 · 上游同步 v3.1.0：本地 genie 改造退役，改用上游实现

**合并**：`e7d4066..f54b69e`（4 个提交，68 个文件，tag `v3.1.0`）；合并提交 `df7852f`

### 上游带来什么

- `dd1bd71` 独立实现了 issue #263 的同一批 genie 问题：`LargePictureMax()` 按显示器分辨率取快照（钳位 1600–3840）、`Prime()` 预就位（快照与 swap chain 提前上 GPU）、`poured` 标记、`EVENT_SYSTEM_FOREGROUND` 即时 `Hold`、图缓存 `SetMaxBytes(128MB)`、`CoversMonitor`/`SameSize` 辅助函数。
- `aba786f`：Win+D 组件堆叠 (#251)、隐藏 overlay/MSIX 过滤 (#254)、Win 键系统 Start 透传 (#253)。
- `dd1bd71` 另含 launchpad 新增应用选择器、游戏规则、托盘与图标修复。
- `native/CMakeLists.txt` 版本 3.0.0 → 3.1.0。

### 冲突裁决（用户决定：采用上游实现）

本地 master 已有一整套并行 genie 改造（`Armed` 预提交、去掉 `window==held_` 早退、`GA_ROOTOWNER`、租赁式 `Hold`、`kGenieCoverTimeoutMs=500`、`genie-tuning.txt` 实时调参）。两套实现语义重复，用户选择以**上游 v3.1.0 为准**：

| 文件 | 处理 |
|---|---|
| `native/core/render/genie_mesh.h` | 取上游：`kGenieRestoreSettleMs=110` + `restoreMaxHoldMs=400` + `coverTimeoutMs=120` 取代本地 minHold/maxHold 320 |
| `native/core/ui/genie_minimize.cpp` | 取上游：`Prime()` 取代 `Armed`，`poured`、`Foreground`、`LargePictureMax` 取代硬编码 `kLargeMax` |
| `native/core/ui/genie_minimize.h` | 取上游 |
| `native/tests/genie_mesh.cpp` | 取上游断言（settle 语义） |
| `native/core/render/genie_renderer.h` | 手工删掉本地 `case GenieFlightPhase::Armed`（枚举已不存在），上游 `primes` 字段保留 |

本地未冲突的成果全部保留：设置中心备份/搜索、微信角标、玻璃边缘参数、文件堆栈固定展开、`folderStack*`/`edgeSoftness`/`edgeLightBoost` 设置键。

### 验证

- `tools/build.ps1 -Ninja -Tests` 169 步全通过，`dist ready: dist\Atrium`。
- `genie_mesh_tests` / `shell_taskbar_tests` / `icon_cache_tests` / `tray_click_tests` / `win_key_tests` / `display_settings_tests` / `app_processes_tests` 全退出码 0。
- `tests/SettingsChecks`：119 键 4-way、732 差分用例、18 slider 全通过。

### 经验教训

1. 本地长期维护的改造一旦上游也实现同一特性，冲突就不再是“同行不同段”，而是整段替代；此时必须先查上游是否已覆盖本地每一项修复（本次上游仍保留 `window != held_` 早退与 flight 前 `Release`），再决定退役范围。
2. 取上游文件后必须反查本地新增符号的残留引用：`genie_renderer.h` 的 `case Armed` 不属于冲突块，靠 `git grep` 才挖出来。
3. `.qoder/scripts/genie-tuning.ps1` 与运行时 `genie-tuning.txt` 已随本地实现退役，保留文件但不再生效。

### 待办

- [x] promote 到 `release\Atrium`（`robocopy /MIR` 后 dist/release 的 `Atrium.exe` SHA-256 一致，两进程从 release 运行，`core.log` 出现 `catalog: 251 apps`，无 error/crash）。
- [ ] 真机复测：窗口按钮最小化是否仍偶发一帧空白、还原是否仍糊。上游 `kGenieRestoreSettleMs` 保持 110 ms 未改（用户决定先按上游原生值验收）。
- [x] 版本号同步到卸载注册表：`DisplayName = Atrium 3.1.0`、`DisplayVersion = 3.1.0`（`InstallLocation`/`UninstallString` 原已指向 release）。

---

## 2026-11-30 · 窗口按钮最小化：从“从不接管”到 100% 接管

**提交**：`69df9d8`、`7ccf658`、`f9c2493`

- 日志证据（修复前）：每次都是 `went down without it (picture 0, held 0)`，一次 `minimize flight` 都没有——genie 从未启动，用户看到的是 Windows 自带动画。
- 三层原因逐一修：
  1. `Minimizing` 要求 `window == held_`，而 `held_` 只由 300ms 一轮的 watch 设置 → 刚切过来的窗口永远不满足（`69df9d8` 去掉该前置条件，事件时当场 Hold）。
  2. watch 会把“非前台、非最小化、无飞行”的窗口快照每 300ms 删掉，切走再切回就没有图（`7ccf658` 只删已销毁窗口，缓存上线提到 128MB，抓图间隔改为 300ms/800ms/4s）。
  3. `Minimizing` 现在把事件窗口解析到 `GA_ROOTOWNER`（`f9c2493`），并给每个 flight 打日志（窗口 + 图片尺寸）。
- 修复后日志（09:52 起）：每次 `minimize flight for 0x..., picture 3840x2160 / 2264x1342`，无 `went down without it`。接管率 100%。
- 待办：用户确认窗口按钮路径是否仍有“窗口先消失”的 1 帧空白；若有，下一步在鼠标停在标题栏按钮区时（`atButtons`）预提交快照到 overlay，按下时只切可见性。

---

## 2026-11-30 · 窗口按钮最小化「先闪一下」：系统动画叠在 genie 下面

**提交**：`4e8086b`

- 现象：点窗口自带的 minimize 按钮，会先闪一下才开始缩小；任务栏点图标不闪。
- 根因：两条路径不同。任务栏走 `Minimize()`：先 Hold（禁用窗口 DWM 过渡）→ Arm → 抓图 → `waitForCover=true`，overlay 画好后才让窗口消失。窗口按钮走 `EVENT_SYSTEM_MINIMIZESTART` 的 `Minimizing()`，原代码在启动 flight 前先 `Release(window)`（恢复过渡），Windows 于是自己把窗口缩下去，与 genie 叠加 → 一闪。
- 修复：硬件路径不再提前 `Release`，保持过渡禁用，由 flight 落地时统一释放（与任务栏路径一致）；无图/无图标时才释放并退回系统动画；软件回退路径仍先释放。
- 待办：用户确认窗口按钮路径是否不再闪；若仍有 1 帧空白，下一步在 MINIMIZESTART 前预提交一帧 overlay。

---

## 2026-11-30 · genie「糊一下」的真正根因：快照被限制在 1600 px

**提交**：`a712137`

- 用户实测：hold 加到 600 ms 仍然糊，约 1.5 s 才清晰——1.5 s 恰好是整段 restore 动画的时长，说明糊的是动画自己画的图，不是窗口重绘慢。
- 根因：快照走 `snapshots_.Request(root, 64, 64, 0, kLargeMax)`，`kLargeMax = 1600` 是 large 图每边像素上限；3840x2160 的窗口被降采样到 1600x900，落地时再放大 2.4 倍 → 整段动画都是糊的。
- 修复：`kLargeMax` 1600 → 3840（4K 窗口 1:1）；调参文件 `-Reset` 回编译默认 hold 280/320。
- 教训：先看“糊的持续时间是否等于动画时长”，能快速区分“画的图糊”与“窗口重绘慢”；前者是快照分辨率问题，延长 hold 只会让糊更久。
- 待办：用户确认清晰后，把 hold 调回 110–150 并固化。

---

## 2026-11-30 · genie 恢复时序改为实时可调（不再重建试参数）

**提交**：`836ffeb`

- 用户反馈：hold 提到 280 ms 后仍「糊一下才清晰」；这类观感参数需要反复试，改为实时调参。
- 新增：watch tick（300 ms）重读 `%LOCALAPPDATA%\Atrium\genie-tuning.txt`（`flightMs`/`dissolveMs`/`restoreHoldMs`/`restoreMaxHoldMs`，`key=value`），保存即生效；无文件时用编译默认值；日志打印 `genie: tuning ...`。
- 配套脚本：`.qoder/scripts/genie-tuning.ps1 -HoldMs 600 -MaxHoldMs 700`（`-Reset` 回默认）。
- 当前实测值：`restoreHoldMs=600` / `restoreMaxHoldMs=700`，待用户判断是否还糊；不糊再逐步下调。
- 待办：确定最终 hold 后写回 `kGenieRestoreMinHoldMs`；若 600 ms 仍糊，说明不是时间因素，转查快照分辨率与 overlay 层序。

---

## 2026-11-30 · genie 问题收敛，向上游建 issue 交流（#263）

**Issue**：wynter-yaxley/atrium-desktop#263

### 比上游原版做得好的（本地 master，未提 PR）

1. restore 结束闪屏：新增 `kGenieRestoreMinHoldMs = 280` / `kGenieRestoreMaxHoldMs = 320`，内容观察到位后快照先保持再淡出。
2. 4K 窗口整段模糊：`kLargeMax` 1600 → 3840（原版 3840x2160 被降到 1600x900 再放大 2.4x）。
3. 窗口按钮最小化完全不接管：去掉 `window == held_` 早退、事件 HWND 用 `GA_ROOTOWNER` 解析、`Watch` 只在窗口销毁时删快照（128MB 预算），抓图间隔 300/800/4000 ms。
4. overlay 预就位：`Arm()` 每 150 ms 跟随前台窗口，`Publish` 跳过相同的 `SetWindowPos`。
5. `Hold()` 改为看 transition lease（修掉 restore 释放 lease 而 `held_` 仍留着、后续 Hold 全部提前返回的 bug）。
6. `kGenieCoverTimeoutMs` 50 → 500：Hold 真正生效后窗口瞬间消失，任务栏路径必须等首帧。
7. 本机调参工具 `genie-tuning.txt`（flight/dissolve/restore hold/buttonHold），不入上游。

### 仍未解决

- 窗口按钮最小化仍偶发闪：`first frame` 与 `window went down` 常在 0–3 ms 内先后（均 20–39 ms），预提交（`Armed` α=0）只降低概率，不确定。
- `SendMessageTimeoutW(SC_RESTORE)` 同步阻塞主循环，restore 阶段有 62–95 ms 帧间隙。
- 预提交曾引入“完全无动画”回归（`HasActiveHardwareMinimize` 把 `Armed` 算作活动动画），已修。

### 交流

- 已向上游提交 issue #263：三个可复现问题、本地六项修复、两项提问（是否接受 PR、跨进程有无更稳的时序手段）。等作者回复后再决定 PR 拆分。

---

## 2026-11-30 · genie 恢复首帧模糊：延长快照保持

**提交**：`f7c01ee`

- 用户复测：放大结束不再“闪屏”，但恢复后的首帧偏糊，等一下才清晰。
- 归因：窗口恢复时 DWM 先呈现最小化期间保留的低分辨率缩略图，应用重绘后才替换；110 ms 的保持盖不住这段。
- 调整：`kGenieRestoreMinHoldMs` 110 → 280 ms，`kGenieRestoreMaxHoldMs` 180 → 320 ms（上限必须大于下限）；dissolve 不变，仍跟随速度设置。
- 代价：normal 速度下 restore 总时长约 560+280+160 ≈ 1000 ms（原 816 ms）；`genie_mesh_tests.exe` 仍全部通过。
- 待办：若仍见模糊，下一步在 hold 期间用 WGC 采样判断窗口内容稳定后再淡出，而不是固定时间。

---

## 2026-11-30 · genie 恢复闪屏修复 + release 运行副本与构建解耦

**提交**：`2cd5808`（genie 修复）、`77a25a5`（`.gitignore` 加 `release/`）

### 做了什么

- 定位放大（restore）结束闪屏：pour 落地时就 Raise 窗口，但窗口自己的首帧还没进合成；旧实现对
  `IsWindowVisible && !IsIconic && !IsWindowCloaked` 立即判真（状态位 ≠ 已绘制），约 16 ms 后就开始
  160 ms 淡出，淡出撞上 62–95 ms 的帧间隙或窗口重绘，就露白/切旧图 → 一次闪。
- 修复：新增 `kGenieRestoreMinHoldMs = 110`，内容观察到后仍保持快照至少 110 ms 再淡出；dissolve 时长仍跟随 genieSpeed。
- 单测同步：`native/tests/genie_mesh.cpp` 三组 restore 断言改为新语义，`genie_mesh_tests.exe` 全部通过。
- 新增 `release\Atrium` 运行副本：`dist` 只是构建输出（每次 build 被清空），`.qoder/scripts/promote-release.ps1`
  负责停 release/dist 下的 `Atrium`/`Atrium.Settings` → `robocopy /MIR` → 重启。开发编译期间旧版本继续可用。
- skill `atrium-local-build-install` 同步为「构建到 dist → promote 到 release」。

### 远端变化

- `upstream/main` 仍是 `e7d4066`，behind 0；genie 没有新的上游实现变化（最近仍是 `29398e6`/`e790c7e`）。

### 经验教训

1. 「内容就绪」不能用窗口状态位判定：`IsWindowVisible`/`!IsIconic` 在 `ShowWindow` 后同步为真，不代表 DWM 里已经有内容。
2. `SendMessageTimeoutW(WM_SYSCOMMAND, SC_RESTORE)` 是同步调用，会卡住 genie 主循环（日志最长 gap 95 ms），是 dissolve 掉帧的来源之一。
3. 构建输出（`dist`）与运行副本（`release`）必须分开；否则每次 build 清空目录直接打断本机使用。
4. `Atrium.Settings` 是独立进程，停 `Atrium` 不会停它；从 dist 启动过的设置窗口会锁住 `dist/Atrium`。

### 待办

- [ ] 真机复测放大闪屏是否消失（待用户确认）。
- [ ] 若仍闪，把 `SC_RESTORE` 改成不阻塞的 `ShowWindowAsync` 再验证（恢复兼容性需单独测）。

---

## 2026-11-30 · 分支策略收敛为单分支（feature 合入 master）

**合并提交**：`17cf3cb`（`git merge feature/settings-backup-search`，无冲突）

### 做了什么

- 把设置中心备份/搜索线（含上游 #249/#250 合并、genie 多采样优化）整体并入 `master`，38 个文件变化。
- 6 个未提交评审修复经 `stash` → 切换 `master` → `merge` → `stash pop` 完整保留，仍在工作区未提交。
- 采用「单分支」策略：`master` 是唯一开发分支，功能开发、上游合并、构建、个人方案全在这里，不再为单个需求开分支。
- 同步更新 `.qoder/rules/branch-strategy.md` 与长期记忆。

### 当前分支格局

| 分支 | 角色 |
|---|---|
| `master` | 唯一开发分支（本地全部工作） |
| `main` | 上游镜像，跟踪 `upstream/main`，只快进 |
| `feature/settings-backup-search`、`perf/genie-multisample-squeeze` | 已合入 master 的历史分支，可随时本地删除 |
| `origin/*` | 个人 fork 上的同名分支，仅备份或提 PR 时使用 |

### 经验教训

1. 合并前仍有未提交改动时：`stash push` → 切到目标分支 → `merge` → `stash pop`；本次无冲突重放。
2. `master` 与 feature 已分叉（master 多了 DEVLOG 提交）时，合并产生 merge commit，不会丢失 `DEVLOG.md`。
3. 单分支模式下「每次开发前同步上游」仍是硬规则，否则构建使用的是过期代码。

### 待办

- [x] 6 个评审修复已提交（`155fb60`：备份文件识别、搜索跳转与侧栏收集、状态卡主题/超时、关闭清理、材质测试）。
- [ ] 可选：本地删除已合入的 `feature/settings-backup-search`、`perf/genie-multisample-squeeze`。

---

## 2026-11-30 · 合并 upstream/main（#249/#250）并搭建分支与构建流程

**分支**：`feature/settings-backup-search`（设置中心备份/搜索线），合并提交 `2b9c0da`；已于同日合入 `master`（`17cf3cb`）
**上游区间**：`f176c3a..e7d4066`（49 个提交）

### 做了什么

- 拉取 `upstream/main`（wynter-yaxley/atrium-desktop）并合入 `feature/settings-backup-search`，保留本地 6 个未提交的评审修复。
- 解决 6 处合并冲突，并补上游重构造成的三处编译适配。
- 原生构建 156 步通过、`dotnet publish` 通过，`dist/Atrium` 刷新；`tests/SettingsChecks` 核心断言通过。
- 重启本机 Atrium（从 `dist/Atrium` 运行），`core.log` 正常（托盘枚举、`catalog: 251 apps`）。
- 建立分支策略：`main` 跟踪 `upstream/main`（只快进）；新建 `master` 作为个人主分支（基于 `e7d4066`）。
- 固化本机编译安装技能 `.qoder/skills/atrium-local-build-install/SKILL.md` 与分支约定 `.qoder/rules/branch-strategy.md`（`.qoder/` 已被 `.git/info/exclude` 忽略）。

### 上游新增（摘要）

- #249/#250：图标管线加固、托盘 IPC/身份、启动器 SSOT、WPN 门控、堆栈与提示 UX；新增 `native/core/shell/desktop_agent_*`、`launchpad_categories*`、`native/core/ui/quad_sampling.h`、`settings/Atrium.Settings/NativeFileDialog.cs`、`StartInspector.*`。
- #246：WPN store 监听替代 1Hz 轮询；#247：启动传工作目录；#220：UU Remote 启动器匹配；#240：倾斜堆栈标签。
- `BarSettings` 的 JSON 读写拆到新文件 `settings/Atrium.Settings/BarSettings.Json.cs`，`BarSettings.cs` 只留属性与 `Clamp`。

### 冲突与解决

| 文件 | 原因 | 解决 |
|---|---|---|
| `locales/ru.json`、`locales/tr.json` | 双方在同一位置追加词条 | 两侧词条全保留，前段末行补逗号，`JSON.parse` 校验 |
| `native/core/ui/canvas.cpp` | 上游把多采样判断抽到 `quad_sampling.h` | 采用上游实现（本地 4:1 压缩判断已被吸收） |
| `settings/Atrium.Settings/BarSettings.cs` | 上游删除 ToJson/FromJson（移至 `.Json.cs`） | 删除旧块、保留 `NormalizeGenieSpeed`/`Clamp`；本地新增键手工移植到 `BarSettings.Json.cs` |
| `settings/Atrium.Settings/MainWindow.Extras.cs` | 双方在同一字段声明行追加开关 | 合并声明：`_lpHideLabelsSwitch` + `_stPinned`/`_stIcon` |
| `tests/SettingsChecks/SettingsChecks.csproj` | 双方各加一个 Compile 项 | 两项都保留：`PinnedApp.cs` + `NativeFileDialog.cs` |

### 合并后的编译适配

- `MainWindow.System.cs`：上游新代码 `Status.IsOpen = false` → 本分支自定义状态卡改用 `HideStatus()`。
- `SystemPage.xaml.cs`：恢复 `internal Panel Sections => RootStack;`，备份页通过 `MainSystem.Sections` 挂载。
- `BarSettings.Json.cs`：补回 `edgeSoftness`、`edgeLightBoost`、`folderStackIcon`、`folderStackPinned` 的序列化与反序列化。

### 经验教训

1. 合并前先 `git stash push`，合并完成后 `stash pop`；本次两次 pop 都干净重放。
2. 冲突块含 `=======` 行时 `SearchReplace` 会解析失败，改用一次性 node 脚本按「保留双方 / 取上游」重写，处理完删除脚本。
3. 上游拆文件时（`BarSettings.cs` → `BarSettings.Json.cs`），Git 只对「块」报冲突；本地新增字段可能整体落在被删除的一侧，必须逐个字段确认是否已移植。
4. `App.xaml` 报 `Unknown type 'ContinuousSurface'` 或 `WMC1509 No LocalAssembly`，通常是 C# 编译失败的级联，先修第一个 `CS####` 错误。
5. `tools/build.ps1` 会比对 `CMakeCache.txt` 的生成器，与既有 `-Ninja` 缓存不一致时删除整个构建目录并全量重编；固定用 `-Ninja`。
6. CMake/Ninja 不在 PATH，需前置 VS BuildTools 的 `Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin` 与 `...\CMake\Ninja`；`vcvars64` 由 `build.ps1` 自动加载。
7. 本机「安装」= 覆盖 `dist\Atrium`（注册表卸载项指向该目录）；构建前必须停掉 `Atrium` 进程，否则报 `dist/Atrium is in use`。
8. 构建未加 `-Tests` 时，`SettingsChecks` 末尾会因缺少 `display_settings_tests.exe` 抛异常，但核心断言已通过。

### 待办（2026-11-30 更新）

- [x] 分支去向：已并入 `master`（`17cf3cb`），原「决定该分支去向」条目归档。
- [x] `DEVLOG.md` 不再需要 cherry-pick 到其它分支（已收敛为单分支）。
- [x] `feature/settings-backup-search` 的 6 个评审修复（备份文件识别、搜索跳转与侧栏收集、状态卡主题/超时、关闭清理、材质测试）已提交为 `155fb60`，待在真机回归时抽查。