# 排错与已知限制

先看本轮的 PID、日志修改时间和 JSON `heartbeat`。游戏退出后留存的成功状态不是当前证据。

## 只剩 UI、世界全黑

先看 OptiScaler 日志里 `DLSSFeatureDx12::EvaluateInternal` 的结果，**不要只看 `InitDLSS _CreateFeature` 是否 Success**。

```text
[I] DLSSFeatureDx12::InitDLSS _CreateFeature result: NVSDK_NGX_Result_Success
[E] DLSSFeatureDx12::EvaluateInternal _EvaluateFeature result: BAD00001
[I] IFeature_Dx11wDx12::Evaluate DLSS-NR: ... (upscale ok: false, enabled: true)
```

`BAD00001` 是 NGX 的 FeatureNotSupported：超分特征创建成功但每帧执行被拒，桥接拿不到超分输出，世界画面为空；Skyrim 的 UI 之后单独绘制，所以只剩顶部一条。

**然后马上看解锁器日志 `RTXMFG-skyrimse-*.log`（游戏目录）里有没有：**

```text
Unified GPU selection: family=conflict; restart required
```

有这一行，就是 MFG Unlocker 1.6.1 / 1.7.0 的 GPU 选择被 Community Shaders 的 D3D11 设备打成了 conflict，之后它对每个 D3D12 Evaluate 返回 `kRejected`（= `BAD00001`）。这与 DLSS SR 版本、预设无关：

- 2026-10-21：SR 310.9.16 + MFG Unlocker 1.6.1 → 黑屏（当时误判为 310.9.16 / Preset M）。
- 2026-10-24：SR **310.5.2** + MFG Unlocker 1.6.1 → 同样黑屏。
- 2026-11-10：SR 310.9.16 + MFG Unlocker 1.7.0 → 黑屏；用 [`scripts/Patch-MFGUnlockerConflict.ps1`](../scripts/Patch-MFGUnlockerConflict.ps1) 修补后 → `upscale ok: true`，NR 运行，3X 生效。
- 2026-11-27（新触发途径）：升级到 2026-11 月新版 `OptiScaler`（实测 `dashdogy/OptiScaler@mfgunlocker-v1.7.2`, commit `7f382da`）→ **同样只剩 UI、3D 全黑、每帧 `BAD00001`**。原因是新版在 `LibraryLoad_Hooks.cpp` 将 `HookOriginalNvngxOnly` 改为 `!pathInsideExePath`，拦截了系统 `_nvngx.dll`，把 CS 侧 D3D11 `sl.common.dll` 误导回 `OptiScaler.dll`，使同一个 `nvngx_dlss.dll (310.9.16)` 先跑 `NGXCubinD3D12::Init` 又被 `NGXCubinD3D11::Init` 污染上下文；同时新版还会拦截本地 `sl.dlss_g.dll`，令 MFG Unlocker 报 `DLSS-G wrapper resolver returned a foreign entry, skipping its detour`。同期测试未修补的 **MFG Unlocker `v1.7.2`（`1.7.2.19`）** 也会对 CS 侧 D3D11 `sl.interposer.dll (2.10.3)` 的 `slSetD3DDevice`（`targetRva=0x76C0`）重新触发 `family=conflict`（`gpuSelectionFailure=201`），把 4070 锁死在 2X（`forcedMaximumMultiplier=2`, `patchedNgxCandidates=0`）。
- 只有 RTX40MFGCore 1.2（没有这段逻辑）与修补版 MFG Unlocker 1.7.0 + `v0.2.0-dlssnr` 系列 `OptiScaler.dll` 一直正常。

处理：使用修补版 MFG Unlocker 1.7.0（[`scripts/Patch-MFGUnlockerConflict.ps1`](../scripts/Patch-MFGUnlockerConflict.ps1)）搭配 `v0.2.0-dlssnr` 系列 `OptiScaler.dll`，并确保 `OptiScaler\plugins\` 下**不要放置 `nvngx_dlssnr.dll`**；或退回 RTX40MFGCore 1.2 + DLSSG 310.7.0 + FG Streamline 2.12.0 的基线。**换预设、换 SR 版本、开 Spoofing 都修不了这个问题。**

若没有 `family=conflict` 且日志中也无 `NGXCubinD3D11::Init` 交叉污染却仍是 `BAD00001`，才继续按版本组合排查，并保留本轮两份日志。

## 切屏冻结、`RSYNC: NVCPL 'Force ON'` 与着色器编译假死

如果游戏并非黑屏，而是在切屏回焦或加载场景后彻底停止出帧（且 `OptiScaler.log` 末尾停在 `RSYNC`），先查两件事：

1. **驱动强制垂直同步触发 `RSYNC` 死锁**：
   - 日志特征：
     ```text
     RSYNC: GSYNC FS OFF is 1, VSync enabled is 1, DRS VSync mode is Force ON, fullscreen iFlip is 1
     RSYNC: Blocked for warmup for 50 ms
     ```
   - 原因：无边框窗口下若 G-SYNC 实际未接管（例如只勾了全屏 G-SYNC，或挂载虚拟屏/串流屏），而 NVIDIA 控制面板又给 `SkyrimSE.exe` 强制锁了 **垂直同步 = 开 (`Force ON`)**，切屏回焦时会触发 Streamline `RSYNC` 强同步并在 DX11→DX12 + 3X MFG 队列下憋死。
   - 处理：将 NVIDIA 控制面板 `SkyrimSE.exe` 的 **垂直同步** 改为 **“使用 3D 应用程序设置”**（或关）；`SkyrimPrefs.ini` 设 `iVSyncPresentInterval=0`；`SSEDisplayTweaks.ini` 设 `SwapBufferCount=3`、`MaxFrameLatency=0`（避免与 Streamline 动态 `SetMaximumFrameLatency` 互抢）。若显示器支持 G-SYNC，勾选 **“为窗口和全屏模式启用”**。
2. **CS 2.0 / Bottled Shaders 着色器编译爆内存假死**：
   - 在 6 核 CPU + 16 GB RAM 机器上，CS 2.0 / BS 2.0.3 默认 12 线程并发编译多个大型 `PhysicalSky\Volumetrics.cs.hlsl` 着色器会瞬间吃光内存导致系统剧烈换页、看似永久冻结（进度条长期停在 `0`）。
   - 处理：在 `SettingsUser.json` 的 `Advanced` 中把 `Compiler Threads` 降为 `4`、`Background Compiler Threads` 降为 `2`，并先在主菜单静候编译落盘后再读档或切屏。

## 升级 CS 2.0 / Bottled Shaders 后 3X MFG 反复重置或输出超过刷新率

- **关闭 `Reverse Z-Buffer`**：BS 2.0.3 默认开启 `Reverse Z-Buffer`，会将深度缓冲翻倍为 64-bit 并反转深度，向 OptiScaler 传入 `DepthInverted: true` 且加大 12 GB 显存压力。在 `SettingsUser.json` 中设 `"Reverse Z-Buffer": { "EnableReverseZ": false }`。
- **确保 `[DLSSG] UseGamesReflexMarkers = false`**：设为 `true` 会导致 CS 2.0 与 OptiScaler 的双 Streamline Reflex 帧号失步，狂刷 `Frame count jumped too much!` 与 `eDLSSGStatusFailReflexNotDetectedAtRuntime`。
- **3X MFG 精准防超刷限帧**：关闭驱动强制 VSync 后，未限帧的 3X MFG 输出很容易超过屏幕刷新率。`SSEDisplayTweaks.ini` 的 `[Render] FramerateLimit` Hook 在引擎 DX11 `Present`（位于 OptiScaler 桥接与 DLSS-G 之前），因此限制的是 **原生帧率（Base FPS）**，输出 = `FramerateLimit × 3`：
  - 按 `floor((刷新率 - 余量) / 3)` 设置（例如 130 Hz 设 `42` → 126 FPS；144 Hz 设 `46` → 138 FPS），并保持 `UIFramerateLimit=0` 使菜单同样不超刷。
  - `OptiScaler.ini` 的 `[Framerate] FramerateLimit` 走 Reflex 限制总输出帧率，在 Ada + MFG Unlocker + `DisableFlipMetering=true` + `UseGamesReflexMarkers=false` 下需实测 OSD 确认计帧倍率，不如 `SSEDisplayTweaks` 限原生帧确定。

## 游戏卡死（未响应），但不是黑屏

先判断卡在哪里，再决定动 DLSS 还是动别的模组。游戏未响应后，用 Windows SDK 的 `cdb.exe` 非侵入附加抓一次堆栈（只读，不改进程）：

```powershell
& 'C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\cdb.exe' -pv -p (Get-Process SkyrimSE).Id `
  -c '!runaway 1;~0kL 25;~*kL 12;qd' > stacks.txt
```

注意：启动和读档时短暂"未响应"是正常的，至少等 30 秒以上再判断。

2026-11-10 本机两次卡死，堆栈完全一致：

```text
主线程   SkyrimSE+0x5acc05 → +0x5af4f4 → hdtsmp64 → SkyrimSoulsRE → +0x5b35c7 → WaitForSingleObject
工作线程 po3_Tweaks!...+0x322e1 → SkyrimSE+0x5d1020（空转，CPU 占满）
         ↑ 由 SkyrimSE+0x5d8265 调用
```

用 Address Library（`version-1-5-97-0.bin`）换算：`0x5d8265` = ID **36359**（`Actor::UpdateMovement`）+ 0xF5，正是 po3 Tweaks 的 **ToggleCollision Fix** 在 `RELOCATION_ID(36359, 37350) + 0xF0` 写入的 call；被调用的原函数 ID 36248 在 +0x60 处空转，主线程一直在等它所在的任务。DLSS-G、Streamline、驱动线程都处于正常等待，与 DLSS/MFG 无关。

该 Fix 会在角色移动更新时临时改写被碰撞物体的碰撞过滤器，然后恢复。它只是让控制台 `tcl` 可以作用于选中的单个物体，对正常游玩没有作用。处理：在 `po3_Tweaks.ini` 设 `ToggleCollision Fix = false`，重启后确认 `po3_Tweaks.log` 不再出现 `Installed toggle collision fix`。

这一条是本机的堆栈证据，不代表 po3 Tweaks 对所有整合包都会卡死；关闭后若在别处卡死，按同样方法重新抓堆栈，不要凭印象猜。

## 没有 OptiScaler 菜单

- 确认从正确的 MO2 实例启动 SKSE，而不是 Steam 直接启动游戏。
- MO2 的 Data 视图里应有 `SKSE\Plugins\OptiScaler.dll` 和 `OptiScaler_preload.txt`，文件名拼写和扩展名须正确。
- 已验证的预加载器日志 `d3dx9_42.log` 会记录 `found plugin "OptiScaler" for preloading`，随后加载成功。
- “只有某个 d3dx9_42.dll”不足以证明加载器版本和功能正确。未知文件先核实，不覆盖。
- Insert 是模板中设置的菜单键；出现菜单不等于模型或 FG 已运行。

## Upscaling 已勾选，仍没有 DLSS 输入

检查实际获胜的 `CommunityShaders\SettingsUser.json`：

```json
{ "Disable at Boot": { "Upscaling": false } }
```

这是局部字段，不可覆盖整个配置。再确认 `CommunityShaders.log` 加载了 Upscaling，Upscaling UI 选择 DLSS，且自带帧生成关闭。

本机曾经正是被 `Disable at Boot.Upscaling=true` 阻止。不能把 MO2 的启用勾选当作 CS 内部功能已启用。

## NR 模型找不到/无法初始化

- 必须同时有 `DLSSNR\nvngx.dll_dlssnr.dll` 和 `DLSSNR\nvngx_dlssnr.dll`。
- forwarder 不是模型，原有 `nvngx_dlss.dll` 也不是模型。
- 模型必须适用于当前 GPU；4070 的测试使用用户提供的 Ada 兼容修改版 310.8.0。
- 检查 `[Libraries] OptiDllPath` 是否指向实际伴随库目录，而不是游戏根目录或另一个 MO2 实例。
- `[Upscalers] Dx11Upscaler=dlss_12` 是本次 NR/DLSS 桥接路径。
- 有 LoadLibrary 成功记录不等于模型执行。需要本轮 `DlssNr_Dx12::Dispatch`。
- 模型来源不明、哈希不符或安全软件拦截时，停止核实，不关安全软件强行执行。

## `DLSS 310.5.2`，是不是没有 DLSS 5？

这是三个独立文件：

| 文件 | 作用 | 本配方版本 |
| --- | --- | --- |
| `nvngx_dlss.dll` | 超分辨率 SR | 310.5.2 |
| `nvngx_dlssnr.dll` | Neural Rendering 模型 | 310.8.0 |
| `nvngx_dlssg.dll` | NVIDIA 帧生成 | 310.7.0 |

应分别验证，不能通过更换 SR DLL 代替 NR 集成。

## `Current DLSSG state: OFF` 是红色

分两种情况：

1. 新鲜的底层诊断也未生成：当作未启用排错。
2. 本轮已接受 3X、NVIDIA 提供者正确、Ada 修正就绪、状态正常、时间请求增长：可能是显示/检测不一致；继续检查实际运动输出。

v0.2.0 的 [menu_common.cpp](https://github.com/Dagherbou/OptiScaler_DLSSNR/blob/v0.2.0-dlssnr/OptiScaler/menu/menu_common.cpp) 用 `State::dlssgDetectedInterpolationCount` 决定显示 ON 或 OFF。它不是本教程解锁器状态文件的直接显示。本机记录过红字与底层 3X 不一致。

没有完整定位该计数未更新的原因，**不将其归因于某个确定的单一 bug，也不把它当作普遍可忽略的提示**。不要仅为了文字变绿启用 FSR 替代、全局 GPU 欺骗或叠加加载器。

## Active 已勾选，但实际只有 1 帧

按顺序检查：

1. `FGInput=upscaler`、`FGOutput=dlssg`、`FGNvngxReplacement=None`。
2. 使用的是 `DLSS w/Dx12`，而不是另一个无桥接 backend。
3. FG 的 Streamline 在 `OptiScaler\streamline`，是 SDK 2.12.0 发布目录文件，没有覆盖 CS 原版。
4. 只有一个 `RTX40MFGCore.asi`，且当前 `[Plugins] LoadAsiPlugins=true`、路径正确。
5. Core 的 `%TEMP%\MfgUnlock-<PID>.log` 存在且 PID 是本轮游戏。
6. `midpointReadyAtFirstCreate`、`backportReadyAtCreate` 是否为 true；是否提示重启或创建过早。
7. 回到可移动的实际场景，非暂停、加载、切屏状态，重新观察。

解锁器不为游戏提供 FG 输入，本配方的输入由 OptiScaler 桥接提供。不要只安装 Core 就期待 Skyrim 自动具备 MFG。

## JSON 里的 `multiplier=2`，不是设置 3X 吗？

Follow game 模式下，未使用的强制倍率字段可能保留默认 2。关注：

```text
followGame=true
appliedMultiplier=3
gameFrameGenerationOn=true
actualFramesPresented=3
```

不要只因为看到一个默认值就修改解锁器 JSON。检查游戏根目录是否有来自旧安装的强制模式配置；有则先备份和审查。

## 初始化报 Reflex，或切菜单后 FG 暂停

本次日志在初始化和重建阶段出现过 `eDLSSGStatusFailReflexNotDetectedAtRuntime`，之后同一进程采样达到 `dlssgStatus=0`、3 帧呈现。因此：

- 不把一次初始化报错当作后续运行必然失败。
- 也不能忽略持续出现的 Reflex 错误；若状态一直异常，不能宣布成功。
- 模板 `UseGamesReflexMarkers=false` 是测试基线，CS 中未启用额外 Reflex 帧率限制。
- 若正在加载、菜单切换或 Alt-Tab，回实际场景后再看新的状态，必要时按 NR-only 回退。
- 不在两个 Streamline 目录之间来回覆盖 DLL，也不擅自修改驱动全局设置排错。

## 帧率提高，但有拖影、UI 闪烁或手感变差

- 3X 提高输出帧数量，不会让基础 38 FPS 的输入响应变成原生 114 FPS。
- 日志未证明完整 HUD recomposition 输入就绪，字幕、准星和透明 UI 需要实测。
- 独立检查 NR 对人物、光照、细节的改变，再检查 FG 的运动伪影，避免混淆。
- 测试前保留 3X 基线与日志。可以单独做 NR 开/关或 2X 对比，但要标注为新实验，不替换原始复现记录。
- 不把 SDK 报告支持最多 5 张生成帧当作 6X 一定适合 4070 的依据。

## 黑屏、冻结、闪退

先确认是初始化等待，还是持续无响应。不要对用户正在游玩的会话直接强制结束。

可以正常退出时先退出，保留本轮日志和崩溃记录，再恢复经过验证的 NR-only INI。如果 NR-only 也失败，再回退到安装前。不要继续叠加另一套 DLSS Enabler、ASI loader 或 FG 插件。

本次没有完成长时间稳定性验证。双 Streamline 实例、桥接和修改模型都增加兼容性风险；一次短会话成功不等于任意整合包都稳定。

## CSV/FPS 是否能证明每张生成图都不同？

不能。

`MfgUnlock-intervals-<PID>.csv` 记录的是 NGX 时间请求和 CPU 提交间隔。`count=2`、1/3 和 2/3 表明发出了两个不同时间位置的请求，但不独立证明最终显示图像没有重复。

解锁器源码中的 FPS 统计在没有输出呈现回调时可以使用基础帧采样乘以呈现倍率估算。最终帧间隔、独立性和延迟需要另行采集与对比；不能把约 113.4 FPS 写成经过独立工具认证的结果。

## 提交问题前的脱敏清单

- 描述 GPU、驱动、运行时、SKSE、CS/Upscaling 和固定组件版本。
- 摘录必要的配置字段和诊断状态，而非完整原始日志。
- 去掉用户目录、机器名、存档名、账号、令牌、Cookie 和截图中的私人信息。
- 不上传 NVIDIA 模型、第三方 DLL、游戏/存档文件。
- 明确日志是本轮正在运行、已经退出的历史记录，还是人工测试样例。
