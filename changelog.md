## v3.0.9 (2026-12-30) · `vc=319` / `AioFix v4.31 vc=72`

- **根治插电息屏偶发自动重启（`reboot,vold-failed`）**：
  - **根因**：i管家（`com.iqoo.secure`）在凌晨 `00:00~06:00` 息屏后台空间扫描窗口内反射调用 `StorageManager.getDuInfo` → `IVold.getDuInfo`；`vold` `GetDuInfo`（`0x074900`）以 `ec=nullptr` 访问 `/data/vivo-common/du_check/stopdu`，因联想原厂 `vendor_sepolicy` 缺失 `vold → vivo_data_file` 权限返回 `EACCES (13)`，触发 `libc++` 抛 `filesystem_error` + `vold` `-fno-exceptions` `SIGABRT` 重启（原厂 GKI 与自编 GKI 内核均受影响）。
  - **Layer 1（`sepolicy.rule`）**：补齐 `vold → vivo_data_file` 的 `dir` / `file` / `lnk_file` 权限，并按 `ksud sepolicy` 解析上限拆分为每行 `≤ 10` 权限（共 5 行），构建门禁同步新增 `≤ 128B` / `≤ 10` 权限检查。
  - **Layer 2（A 层常驻护盾 `VoldStabilityFixHook` v4.31）**：不依赖 KSU 模块激活状态（卸载模块后仍独立防重启），安全拦截 `StorageManagerService.getDuInfo`（严格保留 `enforceIsecure()` 与 `WRITE_SECURE_SETTINGS` 校验并透传 `SecurityException`，空结果安全回调 `returnDuData(new String[0])`）与 `stopDuInfo()`，并对 `VivoStorageMgrServiceImpl.BinderService_fixupDir` 增加 O(1) 可读性与路径段防穿越预检（正常路径原样放行给原方法做签名校验）。
- **真机 `HA2E4G21` 验收与红队复审**：`ksud sepolicy check rc=0`，内核 `/sys/fs/selinux/access` 实时生效（`dir` 16/16、`file` 14/14、`lnk_file` 10/10）；`[TB710-VoldFix] Hooked StorageManagerService getDuInfo=1 stopDuInfo=1` 与 `BinderService_fixupDir=1`；i管家前台空间清理、投递原生 `auto_scan` Intent 与多用户（`User 0` / `User 666`）回归均通过，`vold` 全程零重启零 AVC；独立红队复审给出 `GO`（0 P0 / 0 P1）。
- `DolbyAtmos` 保持 `v1.6 (vc=16)`。

## v3.0.8 (2026-12-29) · `vc=318` / `AioFix v4.30 vc=71`

- **禁用包/组件改为全用户生效 + 修复原子隐私空间（`user 666`）异常**：
  - **动态全用户幂等禁用（`service.sh` / `customize.sh`）**：修复此前硬编码 `--user 0` 以及 `VivoAlgoServiceContentProvider` 漏写 `--user` 导致 `user 666`（原子隐私空间 XSpace）等非主用户未禁用的问题；现动态枚举全部用户（主用户 `0` / 隐私空间 `666` / 应用分身 `999` / 访客等），精确整行匹配幂等禁用 `VivoAlgoServiceContentProvider`（保留 `Vivo3rdAlgoService` 其余合法 JNI 库）与 9 个无用/崩溃硬件包，零脏记录，热刷即时生效。
  - **新建隐私空间/多用户免重启自动同步（`BypassAndPerfHook` v4.30）**：在 `system_server` 新增零轮询事件驱动监听 `USER_ADDED` / `PROFILE_ADDED` / `USER_STARTED`，通过 `IPackageManager` 自动同步新用户禁用状态。
  - **全用户自愈与对称卸载恢复**：`com.vivo.remotecontrol`（远控 PC）、`com.vivo.card`、`com.vivo.cardstore` 自愈保护与 `uninstall.sh` 恢复逻辑同步覆盖全用户。
- **真机 `HA2E4G21` 验收**：热刷与冷启动双验收通过，`User 0` / `User 666` 均持久化禁用 `VivoAlgoServiceContentProvider` 与 `com.android.camera`，零脏记录、核心回归零异常。
- `DolbyAtmos` 保持 `v1.6 (vc=16)`。

## v3.0.7 (2026-12-28) · `vc=317` / `AioFix v4.29 vc=70`

- **全链路后台内存留存与抗杀优化（100% 适配原厂 GKI 内核）**：
  - **LMKD / VM 分档调优**：精细化 8GB 与 12GB/16GB 双档 LMKD 阈值（`psi_partial_stall_ms`、`swap_util_max=85`、`kill_heaviest_task`、`kill_timeout_ms`）；开机与 `post_boot` 后双重断言运存自适应 VM（8GB `swappiness=100` / `watermark_scale_factor=50`，12GB+ `80` / `45`）；8GB 延迟 AOT `speed` 编译门槛抬升至 `MemAvailable > 1.6GB`。
  - **NRMS 后台留存与误杀边界修复**：修复 `RamRetentionHook` 失效路径与规则冲突，按 ZRAM 总量比例自适应（兼容 `0/2/4/6/8/12/16GB`），NRMS 最低保护水位由 `minAdj=501` 调优至 `550`；`CommShareStabilityHook` 将静态 `oom_score_adj=-500` 收敛至核心 4 进程（`vdfs`/`linkservice`/`connbase`/`vmdri`）并移除 AMS 锁内网络枚举；`ConfigStoreStub`/`StubMain` 改用 `pgrep -f` + `/proc/*/cmdline` 精准匹配写入 `-900`；`RecentsRamOverlayHook` 修复最近任务可用内存胶囊偶发漏刷，WebUI 同步更新说明。
- **「远控 PC」（`com.vivo.remotecontrol`）验证型一次性自愈升级**：标记升级为 `/data/adb/.tb710_remotecontrol_healed_v2`（同时清理旧 `v1`），仅在 `pm enable --user 0 com.vivo.remotecontrol` 成功且确认不再处于 disabled 状态后才落盘标记，彻底兜底曾升过 `v3.0.6` 却未自动恢复的设备。
- **真机 `HA2E4G21` A/B 实测**：12 款重型应用轮开后存活 `6/12 → 10/12`，叠加《王者荣耀》重压后存活 `2/12 → 6/12`（桌面零被杀、`oom_kill = 0`），`lmk_kills` 下降 `87.5% ~ 90.7%`，`pgsteal_direct` / `allocstall_movable` / `PSI some & full` 均下降约 `48% ~ 56%`。注：末尾 `v2` 远控自愈标记与 `pgrep -f` 两处小 shell 补修已过全部静态门禁与 `bash -n`。
- `DolbyAtmos` 保持 `v1.6 (vc=16)`。

## v3.0.6 (2026-12-26) · `vc=316` / `AioFix v4.28 vc=69`

- **修复「远控 PC」每次开机被自动禁用的问题**：此前 `service.sh` 的 `_dead_pkg` 列表误将 vivo「远控 PC」（`com.vivo.remotecontrol`）当作手机红外遥控器禁用。现已将其移出（改为禁用真正无硬件的红外遥控 `com.vivo.smartremote`），并在 `customize.sh` 与 `service.sh` 新增一次性自动恢复逻辑（带标记文件 `/data/adb/.tb710_remotecontrol_healed_v1`，刷完/首次开机自动 `pm enable`，后续不再干预用户手动选择）；`uninstall.sh` 同步补充卸载清理与恢复。
- `TB710FU_OOS7_AllInOne` 保持 `v4.28 (vc=69)`、`DolbyAtmos` 保持 `v1.6 (vc=16)`，其余功能与 `v3.0.5` 完全一致。
- 注：本版本为离线构建，已通过全部静态门禁、`bash -n`、纯 LF、ZIP CRC 与 `v3.0.5 → v3.0.6` 逐行 diff 校验（待连机实测）。

## v3.0.5 (2026-12-23) · `vc=315` / `AioFix v4.28 vc=69`

- **应用单独投屏解除白名单限制**（新增 `CastUnlockHook`）：仅作用于 `com.vivo.upnpserver`，精准放行 3 个 `SystemConfigAppWhiteManage` 副本的 `isOpenBackgroundScreenApp` / `getSupportAppScreen` / `isExitBackgroundScreenApp` / `isMultipleWindowApp` / `isBackgroundScreenRelyApp`（严格校验非空包名；未误改 `isMusicApp`，避免普通视频/浏览器走错音乐息屏投屏分支）。
- **强制横屏支持「竖握时随设备方向旋转」**（`ForceLandAndRotationHook` + WebUI 开关）：WebUI「应用适配 → 强制横屏」新增实时开关 `竖握时允许随设备方向旋转`（默认关闭，保持原有锁定横屏体验）。开启后切换为 `SCREEN_ORIENTATION_FULL_USER` + `ORIENTATION_UNDEFINED`，横拿全屏横屏、竖拿自动切换全屏竖屏，遵循系统自动旋转开关且仍破除平行视界窄栏与黑边；竖屏握持态自动跳过横屏相机旋转补偿，防止扫一扫反歪 90°。

## v3.0.4 (2026-12-22) · `vc=314` / `AioFix v4.27 vc=68`

- **息屏空载 5GHz Wi-Fi P2P 守卫 Deep Doze 加固**（`CommShareStabilityHook`）：改走两段式 `AlarmManager`（`tb710_p2p_standby` + `tb710_p2p_standby_confirm`）配合短时非引用计数 `PARTIAL_WAKE_LOCK`（`TB710:P2pStandbyGuard`），彻底消除深度休眠下 `Handler.postDelayed` 走 `uptimeMillis()` 停表挂起风险，保留通信共享正常连接与亮屏即恢复。
- **暗光人脸补光窗口竞态卡白屏修复**（新增 `FaceFillLightFixHook`）：接管 `FaceHalBridge` 的 `showFillLightOverlay(int)` / `hideFillLightOverlay()` 与 `stopAuthentication(boolean, boolean)`，消除快速取消解锁时的竞态短路，增加单调代际号 `sFillGen` 与 6 秒硬上限自动隐藏兜底。
- **桌面与设置横屏流畅度优化**（`sm8650q_sched.sh` / `tb710_perf_apply.sh`）：将 GPU `default_pwrlevel` 由 `11`（231 MHz）调至 `8`（422 MHz，省电档为 `10` / 310 MHz），`min_pwrlevel=11`、`ifpc=1`、`idle_timer=64` 不变以维持完整 IFPC 断电休眠；Gold-A `input_boost_freq` 温和抬升为 `1459200 1497600 0 0 0 0`（`150ms`，Prime 核为 `0`）。
- **低电量 30 秒倒计时复检兜底**（`LowBatteryShutdownHook`）：`handleScheduledRecheck()` 在 sysfs 不可读时自动回退读取 `BatteryService.mHealthInfo`。

> **【纯公益免费】**本移植包与模块永久免费，并非付费包，原包自带教程与一键刷入脚本。如果你是花钱获取的说明已被骗；如觉得好用想支持，欢迎向作者本人自愿赞赏，感谢支持！

## v3.0.3（内置 LSPosed v4.26 + 原生杜比 v1.6）

### 1. 修复 `v3.0.2` 息屏空载 P2P 守卫 `baseRx=-1` 无法拆组问题
- **根因定位**：`com.vivo.connbase` 运行于 `u:r:platform_app_36:s0:c512,c768` 沙箱域，直接读取 `/sys/class/net/p2p0/statistics/{rx_bytes,tx_bytes}`（`u:object_r:sysfs_net:s0`）被 SELinux 拒绝，导致 `baseRx=-1, baseTx=-1` 触发保守 `stat_unavailable_defer`，整晚每 10 分钟重复顺延却未能拆除空载 `p2p0`（WCN7850 仍被 `sap_prevent_runtime_pm_lock` 锁死）。
- **彻底修复（`CommShareStabilityHook` v4.26）**：
  - 将 `p2p0` 流量统计改为三级通道：优先调用 Android 官方 Binder API **`TrafficStats.getRxBytes("p2p0")` / `TrafficStats.getTxBytes("p2p0")`**（`connbase` 原生持有 `READ_NETWORK_USAGE_HISTORY`，零 SELinux 阻碍），次选 `/proc/net/dev`，最后 `sysfs` 兜底；
  - 彻底根除 `stat_unavailable_defer` 无限 10 分钟唤醒循环：统计通道全部不可用时最多重试 1 次，之后回退检查 `TransferUseCase.isSocketBusy()`，空闲即在 15 秒二次确认后优雅拆组；
  - 严守通信共享零影响红线：亮屏、`vcmsnet00/10` 活跃或 `p2p0` 流量 `> 64 KB / 10 min` 一律不拆。
- **真机实测通过**：`HA2E4G21`（`p2p0 UP` 带 `192.168.49.1/24`）实测息屏立即记录真实计数 `Armed 10m standby P2P check (ACTION_SCREEN_OFF, baseRx=1838420352, baseTx=30655631)`，亮屏立刻 `Cancelled standby P2P check (screen on / destroy)`，`alarm` 精确取消、零报错。

### 保留项
- 完整保留 `v3.0.2` 及以前全部核心修复（低电量原厂 30 秒倒计时关机修复、默认标准模式色彩防发灰、4 档圆角滑块修复、全应用长按角标开关、停用 `cnss_diag`/`roundphone`、分屏顶部弹窗防泄露、Vector 3080 `system_file` 标签修复、零属性区空洞、智能刷新率 144Hz、USB MTP 根治、原生 NTFS OTG、主屏杜比视界与直驱供电自定义阈值等）。

---
## v3.0.2（内置 LSPosed v4.25 + 原生杜比 v1.6）

### 1. 恢复低电量原厂 30 秒倒计时关机弹窗
- **根因定位**：OriginOS 7 原厂 30 秒「电量已耗尽」倒计时弹窗唯一触发入口是 `BatteryService.update(HealthInfo)` 读取 `maxChargingCurrentMicroamps` 的 bit 9 写入 `mLowBat`；联想标准 Health HAL 放电态恒为 `0`（不实现 vivo 私有位域），叠加旧防快充清零 Hook，导致 `mLowBat` 永远为 `0`，掉到 `0%` 直接 0 秒关机或压降触及驱动兜底 `3.1V` 硬件秒黑。
- **彻底修复（`LowBatteryShutdownHook`）**：以最低优先级 `-10000` 排在旧清零 Hook 之后执行（绝不读取原始 HAL 电流，零复发快充误关机）；插电/充电/直驱外接电源态绝对豁免并立即取消倒计时；放电态满足 `level <= 0`、`level <= 2 && vbat <= 3450 mV`（持续 5s，含后台主动复读 sysfs）或 `level <= 3 && vbat <= 3380 mV`（持续 2s）时置 `mLowBat` bit 9（`0x200`）唤起原厂 30 秒倒计时弹窗；`shouldShutdownLocked()` 在 `vbat > 3250 mV` 且 `< 35s` 宽限期内暂缓 0 秒抢跑，低于 `3250 mV` 硬底线立即放行有序关机。
- **真机实测通过**：插电高电量 `low bat status: 0`；模拟拔电 `level=0` 真实弹出原厂「电量已耗尽」倒计时弹窗并暂缓 0 秒关机，恢复供电后秒取消恢复。

### 2. 新增息屏空载 5GHz Wi-Fi P2P GO 优雅拆除守卫（零影响通信共享）
- **根因定位**：`com.vivo.connbase` 息屏后若残留空载 5GHz Wi-Fi P2P Group Owner（`p2p0`），高通驱动 `sap_prevent_runtime_pm_lock` 会连续锁死外置 PCIe Wi-Fi 芯片 WCN7850 的 Runtime PM 并持续广播 5GHz Beacon，造成不计入 AP uptime 的持续待机硬漏电（实测 8h 掉电 10% / 886 mAh）。
- **精准修复（`CommShareStabilityHook`）**：仅在**息屏且 `p2p0` 处于 UP 并携带 IPv4** 时注册单次 10 分钟 `PendingIntent` 检查闹钟（无 `p2p0` 息屏时 0 额外唤醒）；亮屏、`vcmsnet00/10` 通信共享活跃或 `p2p0` 流量 `> 64 KB / 10 min` 一律不动；连续 10 分钟空载再经 15 秒二次确认（`≤ 4 KB`）后，于后台线程调用原厂 `x1`/`B0`/`f1` 优雅拆组，亮屏或按需使用互联/通信共享时自动重建。
- **真机实测通过**：`com.vivo.connbase` 加载零异常（`adj=-800`），息屏无 `p2p0` 时闹钟数为 `0`。

### 保留项
- 完整保留 `v3.0.1` 及以前全部核心修复与优化（默认标准模式色彩防发灰、精美/简约/质感 4 格图标圆角滑块修复、全应用桌面长按角标开关、停用 `cnss_diag`/`roundphone`、分屏顶部弹窗防泄露、Vector 3080 `system_file` 标签修复、零属性区空洞、相册编辑 HDR 防发黄、智能刷新率无 GameSDK 游戏 144Hz 放行、USB MTP 根治、原生 NTFS OTG、主屏杜比视界与直驱供电自定义阈值等）。

---
## v3.0.1（最终收官封箱版 · 内置 LSPosed v4.24 + 原生杜比 v1.6）

> 本版本已完成四维源码与真机端到端全量审计回归，作为 `tb710_oos7_hwfix` 主线工程**最终收官版**正式封箱归档，不再继续迭代。

### 1. 根治下拉状态栏变淡与切换动态锁屏/壁纸后桌面永久灰蒙蒙
- **根因定位**：反汇编联想硬件 `libstcMotoColor.so`、QDCM 校准文件与 `SystemUI`/`BBKTheme` 实锤，默认「标准 (`mode=0`)」模式通过 `V0_SRGB` 透传全色域面板 + SixZone 呈现鲜艳观感；`v2.9.9` 为 `SystemUI` / `BBKTheme` 放行壁纸 Display P3 后，下拉 `NotificationShade` 或切换动态锁屏/壁纸触发 `ImageWallpaper` 提交 `DISPLAY_P3` 图层，迫使 SurfaceFlinger 切至 `DISPLAY_P3 (9)` 并由 HWC 对所有 sRGB 桌面图标做 `3×3` 色域压缩瞬间发灰，且 AOSP `Surface.lockHardwareCanvas()` 存在单向粘滞导致改回原图仍永久变灰。
- **彻底修复与自动恢复**：精准回滚 `v2.9.9` 壁纸 P3 放行（完整保留硬件 QDCM 三档色彩模式与全部 HDR / 杜比视界能力）；已变淡设备升级重启一次后，原厂 `ImageWallpaper` 与 `NotificationShade` 自动重压回纯 `V0_SRGB`，**无需重设壁纸即可 100% 恢复鲜艳观感**。

### 2. 修复「精美 / 简约 / 质感」4 格图标圆角最左「矩形」与第 3 格一致
- **根因定位**：原厂 `style/1/2/7` 4 档圆角蒙版完好，但主线此前仅在 `v9.h.Y1` 放行 `j5.b.c()`，漏放行核心圆角适配器 `o3.b0` (`IconCornerAdapter`)，导致最左「矩形」格被错写成脏值 `0`（应为 `4`）并塌缩至旧 2 档 `0.40f` 裁切比（小组件圆角同时锁死 `72px` 与第 3 格一致）。
- **彻底修复与脏值自愈**：在 `LauncherAndThemeHook` 中通过引用计数精准放行 `o3.b0` 构造与 7 处渲染调用方（严避 `SystemStyleSettingsPreference` 与设置搜索索引），并内置 `v9.h.z()` / `LauncherEnvironmentManagerMain.Va()` 历史脏值 `0 -> 4` 自动自愈；真机实测 4 格滑块精确写入 **`4 (小组件 30px) / 1 (54px) / 2 (72px) / 3 (72px)`**，最左真矩形与第 3 格大圆角泾渭分明。

### 3. 解锁全部应用桌面长按支持「关闭 / 开启角标」（彻底干掉抖音等小红点）
- **根因定位**：受双重门禁限制——`system_server` `VivoPreferencesHelperImpl.supportBadge(pkg)` 仅放行 66 包硬编码白名单与声明 `BADGE_ICON` 权限的应用，同时 `BBKLauncher2` `CustomDeepShortcutView.B` 尾部被 `CustomDeepShortcutViewMain.f = 3` 硬裁切，导致抖音等带「原子组件」的应用把第 4 项「关闭角标」直接砍掉。
- **彻底修复**：在 `system_server` 放行 `supportBadge(pkg) -> true`（国行默认 `DEFAULT_SHOW_BADGE=false`，未开角标的第三方应用绝不会凭空冒红点），并在 `CustomDeepShortcutView.B` 作用域内放宽上限 `3 -> 8`；真机实测抖音与任意非白名单第三方应用长按均完整显示「关闭/开启角标」，不挤掉任何已有快捷项且与系统通知设置双向同步。

### 4. 待机耗电底层深度治理与卸载洁净补全
- **根治底层偷电服务**：开机（`service.sh` 早/晚双阶段）与刷入期（`customize.sh`）立即停用 24 小时狂写 392 MB Wi-Fi 固件诊断日志的联想底层服务 `vendor.cnss_diag` 与每秒死循环撞 SELinux AVC 刷屏的移植残留 `roundphone`，并清理 `/data/vendor/wifi/wlan_logs/*.txt`。
- **补齐息屏后台回收**：修复 `BypassAndPerfHook` `RMAms.killProcess` 漏判 `!isScreenOffSustained()` 的疏漏（息屏满 3 分钟后把第三方滞留后台的回收权还给系统 RMS，亮屏多任务保活零损失），并移除冗余的 `com.tb710.aiofix` Doze 白名单；`uninstall.sh` 顺手补齐清理 `tb710_display_color_mode` / `tb710_lid_mode` / `tb710_force_landscape_pkgs`。

### 保留项
- 完整保留 `v3.0.0` 及以前全部核心修复与优化（正式版 Vector 3080 `manager.apk` 原生 `system_file` 标签修复、分屏顶部弹窗 `SplitListPopMenu` 孤儿悬浮窗根治、`/dev/__properties__/` 零属性区空洞、相册编辑 HDR 防发黄、桌面抽屉标题防重合、智能刷新率无 GameSDK 游戏 144Hz 放行、USB MTP 根治、原生 NTFS U 盘 OTG、主屏原生杜比视界与原厂机型伪装、休眠自动关蓝牙、大文件夹拖动缩放、原子工作台质感模糊、6 核 WALT 调度、原生杜比/省电 Offload 双引擎、双击亮屏与翻盖人脸解锁、直驱供电自定义阈值等）。

---
## v3.0.0（内置 LSPosed v4.23 + 原生杜比 v1.6）

### 1. 修复新刷入用户更新模块后 Vector 正式版（3080）打不开、弹「错误报告」窗口
- **根因定位**：`v2.9.9` 及之前版本 `post-fs-data.sh` 对 `/data/adb/modules/zygisk_vector/manager.apk` 强设自定义标签 `u:object_r:xposed_file:s0`。若设备内核/Root 管理器未加载 `xposed_file` 类型，内核会将其识别为 `unlabeled`，导致寄生宿主 `com.android.shell` 通过 Binder 读取被 SELinux 拒绝并退回显示系统「错误报告」弹窗。
- **彻底修复（无需升级 Canary，兼容正式版 Vector 3080 与新老用户）**：
  - 将 `post-fs-data.sh` 与 `customize.sh` 中对 `zygisk_vector/manager.apk` 的 SELinux 标签统一改为 Android 平台原生内置类型 `u:object_r:system_file:s0`（对齐 Vector 上游 PR `#949` 设计，所有内核 100% 识别且同时兼容 `shell` 寄生与独立管理器自更新）；
  - 刷入时 `customize.sh` 立即同步修复 `/data/adb/modules/zygisk_vector` 与 `/data/adb/modules_update/zygisk_vector` 下的 `manager.apk` 与 `framework/`，老用户覆盖升级零影响、新刷入用户开箱即用。

### 2. 根治 OriginOS 7 分屏顶部菜单（`[分屏 | 小窗 | 工作台]`）孤儿悬浮窗卡死左上角
- **根因定位**：反汇编 `/system/framework/com.android.wm.shell.jar` 实锤，系统原生 `SplitListPopMenuManager.isPopMenuVisible()` 依赖异步的 `mListPopMenu.isAttachedToWindow()`；在 `WindowManager.addView()` 至首次 `performTraversals()` 异步窗口期内若发生主线程卡顿或快速连点，`hideListPopMenuWithAnim()` 与 `initListPopMenuView()` 均误判未显示并重新 `inflate` 覆盖 `mListPopMenu` 单例引用，导致旧 `Split ListPopMenu (type=2106)` 永久丢失引用成为孤儿悬浮窗钉死左上角且抢占输入法焦点，只能靠重启恢复。
- **精准根治（`SplitPopMenuFixHook`）**：
  - 补齐 `addView` 至首次 `performTraversals` 异步空窗期内的 `isPopMenuVisible()` 判定；
  - 在 `initListPopMenuView()` 覆写引用及 `realShowPop` / `updateListPopMenu` / `updatePopMenuForFullScreen` 添加窗口前强制清理已挂载旧实例，并在关闭与 `onViewDetachedFromWindow` 时同步摘除追踪、兜底 `IllegalArgumentException` 防 `SystemUI` 崩溃。
- **真机实测通过**：正式版 Vector 3080（`manager.apk` 为 `system_file`）正常打开零 AVC 拒绝；分屏顶部菜单单击正常开关、并发 5/6 连击压测 0 孤儿、0 叠加、0 崩溃。

### 保留项
- 完整保留 `v2.9.9` 及以前全部功能与修复（`/dev/__properties__/` 零属性区空洞 `Property Modified` 清零、端到端壁纸 Display P3 广色域、相册编辑页 `FilterShowActivity` 误触发 HDR 发黄根治、桌面抽屉标题栏零重合、智能刷新率 `mode=1` 无 GameSDK 游戏 `144Hz` 放行、USB MTP 空文件夹根治、原生 NTFS U 盘 OTG、主屏原生杜比视界与优酷 4K 原厂机型伪装、长时间休眠自动关蓝牙、大文件夹拖动缩放、原子工作台质感模糊、6 核 WALT SBT 调度、原生杜比/省电 Offload 双音频引擎、双击亮屏与翻盖人脸解锁、直驱供电自定义阈值等）。

---
## v2.9.9（内置 LSPosed v4.22 + 原生杜比 v1.6）

### 1. 彻底消除 `/dev/__properties__/` 运行期属性空洞（`Property Modified` 清零）
- **根因定位**：全量解析真机 526 个属性区内存 trie 树实锤，春秋检测器报出的 `Property Modified(17)` 全部源自本模块运行期脚本中的 `resetprop --delete`——包括 `post-fs-data.sh` 删除 `ro.surface_flinger.game_default_frame_rate_override` 留下的 `surfaceflinger_prop` 死区空洞（1 处），以及 `post-fs-data.sh` / `service.sh` 对未使用的 `ro.tb710.spoof.1..15` 槽位“先写空串新建节点再 `--delete`”留下的 `default_prop` 死区空洞（15 + 1 = 16 处）。
- **零空洞根治**：
  - 将 `post-fs-data.sh` 中的 `ro.surface_flinger.game_default_frame_rate_override` 清理改为原地 `resetprop -n ... ""`（反汇编 `SurfaceFlingerProperties.tryParseInteger("")` 与 `GameManagerService.onBootCompleted()` 实锤与 `--delete` 行为 100% 等价）；
  - 将 `post-fs-data.sh`、`service.sh` 与 WebUI 中的 `ro.tb710.spoof.0..15` 清槽逻辑全部移除 `--delete`，未用槽位不再创建、仅当已有非空值时原地覆写 `""`。
- **真机实测通过**：重启后全量扫描 `/dev/__properties__/` 528 个文件、2,833 条属性，**非标准空洞 = 0、孤儿节点 = 0、`ro.*` 异常 `serial` = 0**，春秋 Native check-Eros `Property Modified(17)` 实测彻底消失清零。

### 2. 端到端解锁壁纸 Display P3 广色域预览、保存与桌面渲染（解决「标准 / 专业」模式壁纸偏灰）
- **根因定位**：移植底包 `vivo_features.txt` 缺少 `vivo.hardware.color.management:version=2.0`，导致 `VivoColorManagerService.isWideColorGamutSupport()`、`WallpaperManager.mWcgEnabled`、`Bitmap.setWideColorGamut()` 与 `ViewRootImpl.mWideColorGamutSupport` 全链路返回 `false`；在「标准 / 专业」色彩管理模式下，`BBKTheme` 强制将 P3 广色域壁纸压成 sRGB 存盘，且桌面 `ImageWallpaper` 跳过 `lockHardwareWideColorGamutCanvas()`。
- **外科手术级精准修复（不开启全局特性、零干扰硬件 DPU 色彩桥接）**：
  - 在 `DisplayColorFixHook` 中按调用方 `appId` 严格收敛 `VivoColorManagerService.isWideColorGamutSupport()`，**仅对 `com.bbk.theme` 与 `com.android.systemui`/`com.vivo.systemuiplugin` 同 UID 返回 `true`**，彻底阻断对 `Settings (uid=1000)` 与 `BBKLauncher2` 图标重绘（`IconRedrawManger`）的外溢色偏；
  - 在 `com.bbk.theme` 与 `com.android.systemui` 进程内同步放行 `FtFeature` 与 `QoSFeature` 的 `vivo.hardware.color.management:version=2.0` 以及 `WallpaperManager.shouldEnableWideColorGamut()`（校验当前屏幕支持宽色域）。
- **真机实测通过**：默认「标准模式（SixZone `257,1`）」下，`ThemeEditerActivity` 与锁屏预览实测 `colorMode=COLOR_MODE_WIDE_COLOR_GAMUT`，SurfaceFlinger 自动切入 `ColorMode::DISPLAY_P3 (9) + renderIntent=257` 输出真 `DISPLAY_P3` 图层，退回桌面平滑回落；普通 sRGB 壁纸仍保持 sRGB 零过饱和（旧壁纸若已压成 sRGB，用 P3 原图重设一次即可生效）。

### 保留项
- 完整保留 `v2.9.8` 及以前全部功能与修复（相册编辑页 `FilterShowActivity` 误触发 HDR 发黄与背光飙升根治、桌面抽屉标题栏零重合、智能刷新率 `mode=1` 无 GameSDK 游戏 `144Hz` 放行、历史游戏 `120Hz` 隐藏锁自动升级、USB MTP 空文件夹根治、原生 NTFS U 盘 OTG、主屏原生杜比视界与优酷 4K 原厂机型伪装、长时间休眠自动关蓝牙、大文件夹拖动缩放、原子工作台质感模糊、6 核 WALT SBT 调度、原生杜比/省电 Offload 双音频引擎、双击亮屏与翻盖人脸解锁、直驱供电自定义阈值等）。

---
## v2.9.8（内置 LSPosed v4.21 + 原生杜比 v1.6）

### 1. 根治相册编辑页（`FilterShowActivity`）整屏发黄与背光飙升至 4095
- **根因定位**：`VivoGallery` 相册编辑页（`com.vivo.photoeditormodule.FilterShowActivity`）在 `onCreate()` 尚未判断图片是否为 HDR 时即无条件调用 `BitmapColorHelper.setHDRMode(this)` → `window.setColorMode(COLOR_MODE_HDR)`，导致即使编辑普通 SDR 截图也会产生全屏扩展 HDR 图层（`numHdrLayers=1, desiredRatio=1.00`）；命中原 `HdrBrightnessFixHook` v4.8 UltraHDR `5.0x` 兜底后引发背光 1 秒内狂飙至 `4095`、SDR 画布被强压 `0.2x` 发灰，且在艳丽模式下触发 `DisplayColorFixHook` 将 `ColorMode::NATIVE` 强切至暖白 `ColorMode::SRGB (0,1)` 造成整屏发黄。
- **双层闭环根治**：
  - **Layer A（`com.vivo.gallery` 进程源头拦截）**：在 `HdrBrightnessFixHook` 中精准拦截 `BitmapColorHelper.setHDRMode(Activity)` 与 `photoeditormodule.util.y.a(Activity, boolean)` 面向 `com.vivo.photoeditormodule.*` 编辑页的无条件 `COLOR_MODE_HDR` 设置，**100% 放行正常看图页 `com.android.gallery3d.app.Gallery`**，彻底消除假 HDR 图层（`mHdrLayerSize = -1.0`），同时根治修图时弹微信/QQ 小窗回复失焦爆亮发黄与退回原图延迟边界；
  - **Layer B（`system_server` 零锁第二防线）**：通过 `DisplayContent.setFocusedApp` 零锁同步主屏焦点组件，即便用户取消勾选 `com.vivo.gallery` 作用域仍可精准豁免编辑页 `5.0x` 盲提亮兜底，并带退场宽限到期补偿自愈与息屏清零。
- **全场景真机实测通过**：艳丽 / 标准 / 专业三色彩模式进出 `FilterShowActivity` 背光 0 波动（`dmesg` 0 次调节）、色温 0 跳变、HWC 保持开启；正常 Android 原生 5.0x UltraHDR Gainmap 照片与 10-bit HEVC BT.2020 PQ HDR10 视频实测满血提亮与 SDR 白点锚定零回归。

### 保留项
- 完整保留 `v2.9.7` 及以前全部功能与修复（桌面抽屉标题栏零重合、智能刷新率 `mode=1` 无 GameSDK 游戏 `144Hz` 放行、历史游戏 `120Hz` 隐藏锁自动升级、USB MTP 空文件夹根治与系统默认 USB 配置交还、原生 NTFS OTG、内置主屏原生杜比视界与 `dvs-aidl-service` 零崩溃补丁、WebUI 自选原厂机型伪装 `Lenovo TB710FU`、长时间休眠自动关蓝牙 & 唤醒秒开、`1×2`/`2×1` 大文件夹拖动缩放、原子工作台全场景质感模糊、息屏静音音轨看门狗、6 核 WALT SBT 避让 `cpu3`、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值等）。

---
## v2.9.7（内置 LSPosed v4.20 + 原生杜比 v1.6）

### 1. 桌面抽屉顶部标题与搜索栏重合修复
- **根因定位**：TB710FU 屏幕为 `2000×3200 @ 400dpi`（`smallestScreenWidthDp = 800dp`），比原厂 13 寸供体 `sw826dp` 少 `26dp`，导致 `BBKLauncher2` 抽屉布局中 `tab_title` 的 `@dimen/drawer_tab_layout_height` 误命中折叠屏档位（`sw640dp-400dpi = 28dp / 70px`），远小于内部 `drawer_toolbar` 自身 `64dp (160px)` 高度，使「应用 | 原子组件」标题与下方「搜索应用」框重叠。
- **零全局开销修复**：在 `LauncherAndThemeHook` 中新增 `hookDrawerLayoutOverlapFix`（受 `KsuEnv.isModuleActive()` 守卫），于 `DrawerContainerViewMain` / `DrawerContainerView` 生命周期节点精准将塌陷的 `tab_title` 高度恢复为原厂标准 `80dp (200px @ 400dpi)`；横屏（`3200×2000`）与竖屏（`2000×3200`）实测标题栏与搜索框完全分离、零重叠。

### 2. 智能刷新率（`mode=1`）下无 GameSDK 游戏（如《王者荣耀》）高刷修复
- **根因定位**：`GameWatch` 的 `e0.p.g0(p$b)` 在智能刷新率（`mode=1`）下查询 GameSDK 上报（`e0.b.Q(pid)`）失败且未命中特定机型 VGE 规则时，硬编码回落为 `60Hz` 并通过 `AppRequest (priority=80001, reason=setting:<pkg>)` 压制窗口高刷请求，导致《王者荣耀》等游戏在智能档卡死 `60Hz`。
- **零副作用精准修复**：不触碰含 301 条强温控降帧规则的 `DPD2605` 配置表，在 `RefreshRateFixHook` 中 Hook `e0.p.g0(p$b)` 仅对智能档（`userMode == 1`）无 GameSDK 上报（`info.h == 1`）的回落 `60Hz` 场景放行物理 `144Hz`；完整保留 GameSDK 实时帧率上报（如《和平精英》）、游戏魔盒与系统固定档位（`60/90/120/144Hz`）、原厂黑名单（`e0.b.P == -1`）及用户自定义上限。实测《王者荣耀》智能档稳定运行在 `ActiveConfig fps=144`（`flags=0x602`），固定 `60Hz`/`144Hz` 档位严格服从设定。

### 3. 自动升级历史遗留的游戏 120Hz 隐藏锁至 144Hz
- **根因定位**：旧版本在 `/data/user_de/0/com.vivo.gamewatch/shared_prefs/user_manual_fps_set_prefs.xml` 中将游戏记录在 `key_prefs_set_pkg_state_high (120Hz)`，而系统「自定义应用刷新率」设置页刻意隐藏游戏列表，导致用户在开启全局 `144Hz` 时游戏仍被历史残留锁在 `120Hz` 且无法手动修改。
- **无感自动迁移**：在 `RefreshRateFixHook` 中 Hook `e0.c0.d0()`，启动载入配置后自动识别隐藏游戏包（`k.d.y().L(pkg) == true`）中滞留 `120Hz` 的条目，将其升级至 `144Hz (ultra)` 并调用 `e0.c0.O0()` 落盘持久化，免去手动点「恢复默认」；实测仅迁移隐藏游戏（如 `com.tencent.tmgp.sgame`），普通可见应用（如 Chrome）的手选刷新率档位 100% 保留不动。

### 保留项
- 完整保留 `v2.9.6` 及以前全部功能与修复（USB MTP 空文件夹根治与系统默认 USB 配置交还、原生 NTFS OTG、内置主屏原生杜比视界与 `dvs-aidl-service` 零崩溃补丁、WebUI 自选原厂机型伪装 `Lenovo TB710FU`、长时间休眠自动关蓝牙 & 唤醒秒开、`1×2`/`2×1` 大文件夹拖动缩放、原子工作台全场景质感模糊、息屏静音音轨看门狗、6 核 WALT SBT 避让 `cpu3`、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值等）。

---
## v2.9.6（内置 LSPosed v4.19 + 原生杜比 v1.6）

### 1. USB MTP 连接电脑空文件夹 / 模式切换卡死根治
- **根因定位（双层机制叠加）**：
  1. OriginOS 7 `VivoUsbUtils.shouldStartMtpServer()` 在 `charging` / `charging,adb` 态硬编码返回 `true`，导致仅充电时 `USB_STATE` 携带 `is_connected_whitelist_device=true` 提前拉起 0 存储僵尸 `MtpServer` 占死静态单例 `sServerHolder`，切换至文件传输（MTP）时又因抢跑广播污染 `disable_storage=true` 且撞上 `Cannot launch second MTP server.`，引发电脑端空白文件夹；
  2. `/dev/usb-ffs/mtp` 与 `/dev/usb-ffs/ptp` 均以 `no_disconnect=1` 挂载且 `MtpService.onDestroy()` 不释放 `sServerHolder`，在 `PTP ↔ MTP` 直接/快切或车机互联切回时旧线程死卡原端点导致新模式失灵。
- **双层闭环修复（新增 `UsbMtpFixHook`，自动同步 `com.android.mtp` 作用域）**：
  - `system_server` 侧（Layer 1）：在 `VivoUsbHandlerImpl.updateUsbStateBroadcastParameter` 清除非车机互联场景下的 `is_connected_whitelist_device` 与连带 `should_start_special_mode`，杜绝充电/锁屏态预启僵尸；在 `UsbHandlerLegacy.trySetEnabledFunctions` / `UsbHandlerHal.setEnabledFunctions` 拦截 `PTP ↔ MTP` 直接/快切与车机互联切回，先解绑 `mMtpServiceConnection` 并 `stopServiceAsUser` 清空 `deliveredStarts` 再释放旧进程，彻底规避 `START_REDELIVER_INTENT` 崩溃重启循环；常规「仅充电 ↔ MTP」切换不触碰 `android.process.media`。
  - `com.android.mtp` 侧（Layer 2）：`startServer` 仅在同用户、同模式下无损热恢复 `MtpDatabase.mServer` 并热补挂缺失存储卷；`onDestroy` 后 1500ms 若遇 `no_disconnect=1` 残留占用，先异步核查 `DownloadProvider`（`status=192`）无活跃下载后再清理，保护后台下载任务。
  - 真机 + Windows 端实测通过：冷重启零僵尸、仅充电 ↔ MTP 连续切换、`MTP → PTP → 直切 MTP`、`PTP → 仅充电 → MTP` 以及 Windows 端真实写入/读回/删除全通，崩溃重启 `0` 次。

### 2. 完全交还系统「开发者选项 → 默认 USB 配置」并进一步降低待机耗电
- 彻底移除旧版强切与每 2s/30s 轮询的 `boot/mtp-guard.sh` 与 `boot/usb-mtp-adb.sh`（升级时自动清理旧进程与残留日志），完全遵循系统原生 `UsbDeviceManagerPrefs.xml` 默认 USB 偏好设置。
- 实测 MTP 与仅充电静置态均 0 新增 WakeLock、0 周期 Alarm，且消除了充电态偷启 `MtpService` 与旧轮询守护，净减少后台耗电。

### 保留项
- 完整保留 `v2.9.5` 及以前全部功能与修复（原生 NTFS U 盘即插即用、内置主屏原生杜比视界与 `dvs-aidl-service` 零崩溃补丁、WebUI 自选原厂机型伪装 `Lenovo TB710FU`、长时间休眠自动关蓝牙 & 唤醒秒开、`1×2`/`2×1` 大文件夹拖动缩放、原子工作台全场景高级质感模糊、息屏静音音轨看门狗、6 核 WALT SBT 避让 `cpu3`、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值等）。

---## v2.9.5（内置 LSPosed v4.18 + 原生杜比 v1.6）

### 1. 原生 NTFS U 盘即插即用全链路修复（零系统文件改动）
- **根因定位（SELinux 双层阻断）**：
  1. OriginOS 7 `system_ext` 将 `/system/bin/mount.ntfs`（`ntfs-3g 2022.5.17`）标记为 vivo 专有类型 `vivo_fsck_exec`，而联想 ZUXOS `vendor` 策略缺失对应规则，导致 `vold` 在 `Ntfs::IsSupported()` 中 `access(..., X_OK)` 直接被拒，报 `unsupported filesystem ntfs`（弹窗提示 U 盘不受支持/需格式化）；
  2. 放行执行后，`libfuse-lite.so` 的 `fusermount()` 挂载 `fuseblk` 后调用 `setgroups(0, NULL)` 清理 `vold` 的附加组 `reserved_disk`，又被 SELinux 拒绝 `vold -> vold capability { setgid }`，导致 `mount.ntfs` 返回退出码 `21`（`Mount failed (code 21)`）。
- **最小权限修复**：在 `sepolicy.rule` 新增 5 条最小权限规则（`vold -> vivo_fsck_exec` 只读与原域执行、`vold -> vold capability { setgid setuid }`、`vold / fsck_untrusted -> vold_device` 块设备 `BLKROGET (0x125e)` / `BLKBSZSET (0x1271)` ioctl、`dontaudit fsck_untrusted fuse_device chr_file getattr`），不放宽无关系统权限；实测严格 SELinux `Enforcing` 下冷启后 `fsck.ntfs -b -d` → `mount.ntfs (fuseblk)` → `FuseDaemon (fuse-bpf + passthrough)` 挂载 `/storage/<UUID>`、中文文件名及大文件读写校验、非 root 读写与卸载清理全部通过。

### 保留项
- 完整保留 `v2.9.4` 及以前全部功能与修复（内置主屏原生杜比视界与 `dvs-aidl-service` 零崩溃补丁、WebUI 自选原厂机型伪装 `Lenovo TB710FU`、长时间休眠自动关蓝牙 & 唤醒秒开、`1×2`/`2×1` 大文件夹拖动缩放、原子工作台全场景高级质感模糊、息屏静音音轨看门狗、6 核 WALT SBT 避让 `cpu3`、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值等）。

---
## v2.9.4 最终封版（内置 LSPosed v4.18 + 原生杜比 v1.6）

### 1. 内置主屏原生杜比视界（Dolby Vision）全通路修复
- **补全主屏 `HDR_TYPE_DOLBY_VISION (1)` 能力声明**：仅对内置主屏（`isFirstDisplay == true` 且存在 `/vendor/etc/dolby_vision.cfg`）向 `DynamicDisplayInfo.hdrCapabilities` 与全部 5 档刷新率模式（`30/60/90/120/144Hz`）去重注入 `1 (HDR_TYPE_DOLBY_VISION)`，完整激活联想原厂 Dolby Vision SW IDK 4.5.2 硬解管线（`c2.dolby.decoder.hevc`），外接屏零污染。
- **根治 `dvs-aidl-service` 跨版本光感 `SIGABRT` 崩溃**：查明 Android 14 vendor `libsensorndkbridge.so` 接收 OriginOS 7（Android 17）多通道光感事件触发 `EventPayload::Tag::scalar` 断言崩溃，新增 4 字节原厂优雅降级补丁（`tmpfs` 挂载、零 `/data` 占用），实测杜比视界解码器启停全程 0 崩溃、0 新 tombstone。

### 2. WebUI 自选「原厂机型伪装（Lenovo TB710FU）」管理器
- **进程内定向伪装（零全局污染）**：WebUI「应用适配」新增「原厂机型伪装」面板，提供常用影音快捷标签、已装第三方应用勾选与手动包名添加，仅在所选应用进程内将 `Build.*` 与 `SystemProperties` 还原为原厂联想 `Lenovo / LENOVO / TB710FU`（默认预选优酷 `com.youku.phone` 解锁 4K；不改动全局 `ro.product.model` 与通信共享基线）。
- **分片内存传递 + 作用域同步 + 三层防呆**：采用 `ro.tb710.spoof.0..15` 纯内存分片属性无 92B 截断传递，并单事务自动增删 LSPosed 非核心作用域；全链路强制保护系统核心包、微信（保留独立 `PA2473` 平板双登）、联想相机及全部游戏包；卸载无损清理。

### 3. 长时间休眠自动关闭蓝牙 & 唤醒自动恢复（零轮询省电）
- WebUI「性能与硬件」新增 5 档切换（`关闭` 默认 / `15 分钟` / `30 分钟` / `1 小时` / `2 小时`，即时生效）。
- 纯事件驱动 `AlarmManager.setAndAllowWhileIdle` 单次闹钟穿透 Doze 休眠按时关闭蓝牙（短时息屏或手动关蓝牙时 0 唤醒）；到点自动检查音频播放与通话状态，息屏听歌/通话期间绝不误关；亮屏唤醒瞬间仅自动恢复本功能关闭的蓝牙（不打扰手动关蓝牙状态），并带意外重启自愈与卸载恢复。

### 4. 最终版公益声明与温和防篡改自检
- 更新最终封版公益免费声明，内置温和完整性核验（已签名 APK `assets/notice.bin` 锚点 + WebUI 编码声明 + `service.sh` 零写盘开机核验），仅在检测到恶意二次打包篡改时标红提示并还原官方声明，绝不影响任何正常功能。

### 保留项
- 完整保留 `v2.9.3` 及以前全部功能与修复（`1×2`/`2×1` 大文件夹拖动与实时动态缩放预览、原子工作台全场景高级质感模糊、息屏静音音轨 `AudioMix` 看门狗、息屏待机防杀精准分治、6 核 WALT SBT 避让 `cpu3` 硬中断、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值 `20%~80%`、游戏魔盒空壳精简与外服游戏自动调度、手机版 QQ 音乐与原子随身听三连治、原生智能亮屏熄屏联动、满血智能切换刷新率、0.82s 关机动画与零 `/data` 占用等）。

---
## v2.9.3（内置 LSPosed v4.17 + 原生杜比 v1.6）

### 桌面大文件夹交互深度修复
- **修复 `1×2` / `2×1` 异形大文件夹无法拖动换位与拥挤区回退越界**：
  - 根因定位：原厂平板桌面在 `wc.r.a6` 中对非 `1×1`（`!OriginFolderIcon.m5()`）大文件夹仅放行面积为 `1` 或 `4` 的落点解，导致面积为 `2` 的 `1×2` / `2×1` 文件夹被统一判空无法拖动换位；同时 `wc.r.e1` 在拥挤区降级递归时对大文件夹同时执行 `spanX - 1` 与 `spanY - 1`，会将异形文件夹减出 `1×0` / `0×1` 非法尺寸；
  - 精准修复：引入可重入线程深度栈，仅在 `wc.r.a6` 命中面积为 `2` 的 `OriginFolderIcon` 时放行落点解算（完整保留平板其余布局与 `2×2` 保护），并在 `wc.r.e1` 针对 `spanX != spanY` 的异形大文件夹切换单边递减；真机实测 `1×2` / `2×1` 自由拖动换位与拥挤区图标推挤均稳定落库。
- **恢复大文件夹调整大小时的实时动态预览与跟手变形**：
  - 根因定位：原厂在平板模式下于 `ExploreCellLayout.onTouchEvent`、`ExploreCellLayout.dispatchTouchEvent`、`MorphResizeView.j`、`z2.a.b` 与 `c4.p.U5` 五处节点主动屏蔽了手机端现成的动态变形与实时推挤逻辑，导致拉伸过程无跟手预览、松手后才直接跳变；
  - 精准修复：在 `ExploreCellLayout.onTouchEvent` 拖动变形期间放开手机端实时预览通路，恢复跟手半透明预览框、拉伸柄、文件夹实时变形动画与周围图标实时避让；将预览态矩形匹配 `z2.a.b(Rect)` 替换为带 `0.08` 滞回的 IoU 匹配（阈值 `>= 0.45`）防抖，并补齐起手 `touchSlop` 死区拉回撤销与 `ACTION_UP` 防重复结算（保留极速甩手兜底）。

### 保留项
- 完整保留 `v2.9.2` 及以前全部功能与修复（原子工作台控制中心 / 通知栏全场景高级质感模糊、息屏静音音轨 `AudioMix` 看门狗、息屏待机防杀精准分治、6 核 WALT SBT 避让 `cpu3` 硬中断、关闭杜比防重复拉活、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值 `20%~80%`、游戏魔盒空壳精简与外服游戏自动调度、手机版 QQ 音乐与原子随身听三连治、原生智能亮屏熄屏联动、满血智能切换刷新率、0.82s 关机动画与零 `/data` 占用等）。

---
## v2.9.2（内置 LSPosed v4.16 + 原生杜比 v1.6）

### 原子工作台高级质感模糊全场景补齐
- **修复控制中心 2x2 原子随身听无模糊**：
  - 根因定位：`VivoMusicMixCard.apk`（`j2.B.b`）未走 `SystemUIPlugin`，而是独立读取 `vivo_multi_task_mode` 在原子工作台下主动清除玻璃材质；同时 `v2.9.1` 插件 `ClassLoader` 捕获器在挂载 `SystemUIPlugin` 后提前短路，导致后续动态加载的 `VivoMusicMixCard` 与 `ConnectCenterPlugin` 漏挂；
  - 精准修复：升级为「`PluginInstance.sClassLoaders` 存量回扫 + `PluginFactory.createClassLoader` + `BaseDexClassLoader`」三通道独立标志位挂载（零新增 `xposed_scope`），补齐 2x2 原子随身听模糊与热刷新。
- **同步补齐 3 处控制中心 / 通知栏同源工作台模糊死角**：
  - 控制中心顶部「设置 / 编辑」圆形按钮与编辑页顶部按钮（`VivoSuperQSHeader.updateIconBg$1`、`VivoSuperQSEditHeader.updateIconBg`）；
  - 控制中心「连接中心 / 互联设备」胶囊卡片（`ConnectCenterPlugin.apk :: c1.n0.r`）；
  - 悬浮横幅与展开态通知背景（`NotificationBackgroundView.isVisibleType`）；
  - 采用零装箱 `ThreadLocal<int[]>` 嵌套计数与 `isAttachedToWindow()` 热刷新守卫，关闭开关 100% 保持原厂纯色省电策略。

### 息屏静音音轨 `AudioMix` 看门狗（精准防 B 站等客户端静音白音频待机亏电）
- **静音音轨源头过滤**：`BypassAndPerfHook` 的 `sActiveMediaUids` 叠加 `AudioPlaybackConfiguration.isMuted()` 校验，任何静音态音轨（含系统整体静音）均无法骗取活跃播歌免杀或自启放行。
- **事件驱动零轮询精准兜底**：仅在真实息屏（`PowerManager.isInteractive() == false`）持续 `>= 5 分钟` 后，若二次实时快照复核确认某三方 App 连续 `>= 90 秒` 保持 `PLAYER_STATE_STARTED` 且被客户端静音（`MUTED_BY_CLIENT_VOLUME` / `VOLUME_SHAPER`）同时无任何有声音轨，精准执行 `forceStopPackageAsUser` 释放 `AudioMix` 唤醒锁；亮屏立即取消全部挂起任务、零额外唤醒耗电，完全不影响息屏听歌 / 有声播客、通话 / 闹钟与微信 / QQ 消息。

### 保留项
- 完整保留 `v2.9.1` 及以前全部功能与修复（息屏待机防杀精准分治、6 核 WALT SBT 避让 `cpu3` 硬中断、关闭杜比防重复拉活、可选原生省电 Offload 音频引擎、双击亮屏与磁吸皮套翻盖原生人脸解锁、直驱供电自定义电量阈值 `20%~80%`、游戏魔盒空壳精简与外服游戏自动调度、手机版 QQ 音乐与原子随身听三连治、原生智能亮屏熄屏联动、满血智能切换刷新率、0.82s 关机动画与零 `/data` 占用等）。

---
## v2.9.1（内置 LSPosed v4.15 + 原生杜比 v1.6）

### 彻底修复息屏待机亏电、后台放歌发热/卡顿与关闭杜比后反复拉活
- **息屏待机防杀精准分治（根治半天待机亏电 & 国产 App 静音白音频自活）**：
  - `BypassAndPerfHook v4.15` 对 `SPSGuard`（`forceStopPackageWithoutCancelNotification`）、`VivoAmsImpl.forceStopPackageByRms` 与 `VivoBringupController` 按亮屏与息屏持续时长（基于计入 Deep Sleep 的 `SystemClock.elapsedRealtime()`）精准分治；
  - 息屏持续 `>= 3 分钟` 后放行 PEM 后台高耗电与静音白音频查杀，不再替 QQ / 微信 / 电商 / 资讯等 App 吞掉强杀；同时仅对真正在活跃播歌的主流音乐 / 播客 / 听书 App（暂停即退出保护集）继续保留免杀护盾，兼顾整夜冰凉待机与息屏听歌不断连。
- **6 核 SM8650Q 后台放歌发热 / 卡顿根治（WALT SBT 彻底避让 `cpu3` 硬中断）**：
  - 实机定位高通 `ipcc_0`（ADSP / 蓝牙通信）、`ufshcd`、`dwc3` 等核心硬件 IRQ 均落在 `cpu3`，原厂 `sched_sbt_pause_cpus=24 (cpu3-4)` 会导致后台播放期间频繁触发 `halt_cpus` 抖动并推高三集群频点；
  - 在 `post-fs-data.sh` 提前于高通 `kernel-post-boot` 抢锁 `write-once` 节点 `sched_sbt_pause_cpus=0x10 (16，仅 cpu4)` 永久保护 `cpu3`；日常 Mode 0 停用 SBT（`sched_sbt_enable=0`），省电 Mode 4 启用 SBT 也仅暂停无硬中断的 `cpu4`；同时上调后台 `background/system-background` `uclamp.max` `45 -> 60`、`l-background` `35 -> 45`，真机实测连续蓝牙播放 `0` 次 `underrun`、显著降温省电。
- **修复关闭杜比后每 20 秒重复冷启 Bug**：
  - `DolbyService v1.6` 在切换开关时携带 API 34+ `BroadcastOptions.setShareIdentityEnabled(true)` 向 `system_server` 发送 `STATE_SYNC` 广播同步用户真实意图，仅在用户开启杜比、处于杜比管线且存在活跃媒体流时才按需保活；手动关闭杜比后彻底静默零诈尸，并补齐 Direct Boot 未解锁前门禁与 `startForegroundServiceAsUser(User 0)` 消除开机警告。

### 新增可选开关（WebUI 自由按需配置，默认保持原稳态）
- **可选：原生省电 Offload 音频引擎模式（重启生效，默认：杜比全景声）**：
  - 切至「原生省电 Offload」重启后不挂载软件 `libswdap.so` 与 `audio_effects_dap.xml`，恢复外放与有线耳机高通 ADSP 压缩硬件卸载并零软件杜比 CPU 占用；
  - 全模式永久保持 `persist.bluetooth.a2dp_offload.disabled=true` 确保蓝牙 LHDC V5 / AAC / BT SCO 通话 100% 有声；通过开机纯内存只读属性 `ro.tb710.audio_engine` 统一驱动杜比 App、快捷磁贴、WebUI 与 `service.sh`，消除未重启前状态分裂。
- **可选：原子工作台强制开启质感模糊（实验 · 即时热生效，默认：关闭）**：
  - 新增 `WorkbenchBlurHook`（`ThreadLocal` 精准作用域隔离），按需热解锁 OriginOS 7 平板进入原子工作台时系统硬编码关闭的 6 处实时模糊（通知栏、下拉面板、控制中心、原子岛、音量条与智能侧边栏），支持拨动开关即时热刷通知栏、控制中心（`EffectSystemStateManager`）与侧边栏，关闭即恢复原厂多窗省电策略。

### 保留项
- 完整保留 `v2.9` 及以前全部功能与修复（双击亮屏与磁吸皮套翻盖原生人脸解锁、WebUI 直驱供电自定义电量阈值 `20%~80%`、游戏魔盒空壳精简、PUBGM 国际服等全外服游戏自动调度、手机版 QQ 音乐后台切歌与原子随身听三连治、原生「智能亮屏熄屏」方案 A 联动、满血智能切换刷新率、电池/控制中心/魔盒全 6 档调度联动、联咏 NT36532 硬件游戏触控、0.82s 关机动画与零 `/data` 卸载占用、B 站平行视界高刷、杜比蓝牙/外放热切换、15~150 级音量自由定制、ZRAM 零 `swapoff` 与全量核心包防偷更护盾）。

---
## v2.9（内置 LSPosed v4.14 + 原生杜比 v1.5）

### 彻底修复双击亮屏与磁吸皮套翻盖无法自动触发人脸识别
- **双击亮屏自动触发人脸识别修复**：
  - 根因定位：联想联咏触控驱动 `nt36532_ts.ko` 双击上报 `EV_KEY 143`（设备名 `NVTCapacitiveTouchScreen`），而 OriginOS `VivoSmartwakeKeyHandler` 硬编码只认 `vivo_ts` 导致放行落回 AOSP `android.policy:KEY`，经 `VivoNotifierImpl` 折叠为默认唤醒码 `10 (OTHER)`，惨遭 `SystemUI` 硬编码 12 项亮屏人脸白名单拦截（因此此前仅按电源键或上滑密码页可扫人脸）；
  - 精准修复：在 `system_server` `PhoneWindowManager.wakeUpFromWakeKey(KeyEvent)` 增设内置触控屏四重门禁（`KEYCODE_WAKEUP` + `scanCode=143` + 内置 `NVTCapacitiveTouchScreen` + `isKeyEventForCurrentUser`），直接发送与原厂同源的 `double-tap` 唤醒标识（贯通 `51 -> 11 VIVO_DOUBLE_CLICK`），双击亮屏 **10ms 内秒拉人脸解锁**；
  - 安全与零副作用：刻意不伪装 `vivo_ts`（彻底规避手机专属 200ms 阻塞等待、横屏倒置误吞唤醒与缺失听筒距离传感器误判），反射异常自动回退原 AOSP 亮屏绝不黑屏，外接键盘 Wake 键与通知亮屏零误触，休眠零额外耗电。
- **磁吸皮套翻盖亮屏自动触发人脸识别修复**：
  - 将 `HallSmartCoverHook` 开盖唤醒标识升级为 vivo 原生 `android.server.power:onHallSensorOpen`（贯通 `64 -> 24 VIVO_HOLSTER`），在「合盖+开盖」模式下翻盖亮屏即刻自动拉起人脸解锁（完整保留「仅合盖息屏 / 关闭」防磁吸支架误触模式）。

### 保留项
- 完整保留 `v2.8.13` 及以前全部功能与修复（WebUI 直驱供电自定义起始电量阈值 `20%~80%` 即时热切与防抖补电、后台活跃播歌免 PEM/RMS 静默强杀、游戏魔盒空壳精简、PUBGM 国际服等全外服游戏满血自动调度、手机版 QQ 音乐后台切歌与原子随身听流畅度三连治、原生「智能亮屏熄屏」方案 A 联动、满血智能切换刷新率、电池/控制中心/魔盒全 6 档调度联动、联咏 NT36532 硬件游戏触控、0.82s 关机动画与零 `/data` 卸载占用、B 站平行视界高刷、杜比热切旁路与蓝牙原厂调音、8GB 零 `swapoff` ZRAM、卸载零软重启、酷安/相册 UltraHDR 零爆闪、横屏零爆音、vivo 互传 160MHz 同频 SCC、14 路蓝牙无损音量曲线与通信共享加固等）。

---
## v2.8.13（内置 LSPosed v4.13 + 原生杜比 v1.5）

### 直驱供电自定义起始电量阈值与后台活跃播歌防静默强杀加固
- **直驱供电自定义起始电量阈值（WebUI 即时热切换）**：
  - 在 KSU WebUI「性能与硬件 → 充电直驱、音频、皮套与桌面交互」新增 **直驱供电生效电量阈值**分段选择（`20% 原厂默认 / 40% / 50% / 60% / 70% / 80%`），免重启即刻生效，跨重启自动持久化（老用户覆盖升级无缝保持原厂 `20%` 默认行为）；
  - 未达设定电量前正常快充，达到阈值精准切入旁路直驱供电（电芯 0 电流），回落 2% 自动恢复补电防抖；内置 `sBatteryKnown` 首帧真电量守卫与离线/拔线/息屏严格状态重置（杜绝 1% 迟滞盲区滞留），息屏状态下始终照常充满 100%，底层硬性钳位 `[20%, 90%]` 杜绝低电过放；
  - WebUI 仪表盘同步细分展示「旁路供电生效中 / 补电至阈值中 / 已启直驱待插电 / 常规充电待命」，并新增请求代际号（`dashReqSeq`）与串行写队列（`bypassWriteChain`）彻底消除慢查询竞态闪回；`uninstall.sh` 卸载同步清理 `tb710_bypass_min_level`。
- **后台活跃播歌免 PEM/RMS 静默强杀加固**：
  - 将无锁 O(1) 活跃媒体播音白名单（`sActiveMediaUids`，强判 `USAGE_MEDIA` 且 `isActive()==true`）同步接入 `SPSGuard`（`AMS.forceStopPackageWithoutCancelNotification`）与 `VivoAmsImpl.forceStopPackageByRms`，避免 Apple Music、QQ 音乐、网易云音乐等在后台播歌时被 PEM/RMS 定时静默点杀；
  - 100% 保留用户手动划卡清理（`single-cleaner` / `cleaner`）立即生效，且不干预底层 `lmkd` / `RMAms.killProcess`，零 8GB OOM 杀前台风险。

### 保留项
- 完整保留 `v2.8.12` 及以前全部功能与修复（游戏魔盒空壳精简、PUBGM 国际服等全外服游戏满血自动调度、手机版 QQ 音乐后台切歌与原子随身听流畅度三连治、原生「智能亮屏熄屏」方案 A 联动、满血智能切换刷新率、电池/控制中心/魔盒全 6 档调度联动、联咏 NT36532 硬件游戏触控、0.82s 关机动画与零 `/data` 卸载占用、B 站平行视界高刷、杜比热切旁路与蓝牙原厂调音、8GB 零 `swapoff` ZRAM、卸载零软重启、酷安/相册 UltraHDR 零爆闪、横屏零爆音、vivo 互传 160MHz 同频 SCC、14 路蓝牙无损音量曲线与通信共享加固等）。

---
## v2.8.12（内置 LSPosed v4.12 + 原生杜比 v1.5）

### 游戏魔盒空壳彻底精简、PUBGM/全外服满血适配、QQ 音乐后台切歌修复与原子随身听流畅度优化
- **游戏魔盒无底层空壳彻底精简**：基于真机 APK 字节码与底层 HAL 实查，隐藏无硬件/无底层后端的「语音变声（变声器）」「人声增强 / 语音高光（声音泡泡）」「外设光效」（同步覆盖侧边栏、游戏工具、设置页及系统设置搜索索引，外设光效隐藏后侧边栏直接呈现「屏幕光效」），并补齐 `common.a.t1` 纵深防御；完整保留「屏幕光效」「游戏伴侣」「游戏相机」「对局复盘」「直驱供电」「防误触」等全部实机可用项。
- **PUBGM 国际服与全外服游戏满血适配**：
  - 引入零锁纯内存 `CATEGORY_GAME | FLAG_IS_GAME` 缓存并补全 PUBGM 全服（`com.tencent.ig` / 韩/印/越/台/NewState）、米哈游国际服（`com.HoYoverse.*`）、Level Infinite、Garena、CODM 等外服纯游戏识别（严格放行森空岛 / 库街区 / 米游社 / 网易云 / QQ / 微信等非游戏 App）；
  - 新增事件驱动、零 IPC 的前台全屏游戏自动兜底调度（`DisplayContent.setFocusedApp` 直接读取现成 `ActivityRecord.info.applicationInfo`，天然支持多用户分身）：即便未手动把外服加入国行游戏魔盒，进游戏也自动解除日常 Mode 0 的 40℃ 温控墙与双大核暂停，切换满血游戏调度与联咏 `/proc/game_mode=1` 游戏触控；
  - 实时监听 `perf_game_list` 变更（无需重启生效）、修复 WebUI 手选固定档位跳过活跃游戏追踪的漏洞，全链路统一强横屏 `357141415` 防误伤、PEM 后台防杀豁免与 WebUI 闪退诊断。
- **手机版 QQ 音乐后台切歌失灵根治（`MusicWidgetFixHook`）**：
  - 修复 OriginOS `QQMusicController` 切歌绕过 `MediaController` 硬走同步 AIDL 死等主进程 15 秒超时并返回 `code=9` 被静默吞错的缺陷：控制中心与桌面原子组件点下一首/上一首优先直走活跃 `MediaController`（直达 `:QQPlayerService`，零卡死且不唤醒 200MB 主进程），异常码自动降级兜底；
  - `system_server` 复用独立后台线程维护无锁纯内存 `sActiveMediaUids`（强判 `USAGE_MEDIA` 且 `isActive()==true`），在 `VivoBringupController` 中精准放行控制中心/原子随身听及活跃播歌期同 UID 互拉，零跨服务锁序风险、零额外功耗。
- **原子随身听控制页掉帧三连优化（`MusicCard` 掉帧率 `40.18%` → `6.98%`）**：
  - `service.sh` 后台延迟 AOT `speed` 编译补全 `com.vivo.musicmixcard`（消除 `[status=verify]` 纯解释执行拖慢控制中心）、`com.vivo.musicwidgetmix` 与 `com.vivo.systemuiplugin`（仍严格遵循 `+80s` 与 `MemAvailable > 1200MB` 保护）；
  - `RefreshRateFixHook` 在智能切换（`mode=1`）下为短时悬浮的 `com.vivo.musicwidgetmix/MusicCard` 精确锁定 144Hz（关闭即释放回落 60Hz，零待机耗电）；
  - `MusicWidgetFixHook` 解锁大卡片背景律动光效 `30 FPS` 硬锁至 `60 FPS`。
- **作用域更新**：新增 `com.vivo.musicwidgetmix`（共 36 个系统/组件作用域，保持零游戏包红线）。

### 保留项
- 完整保留 `v2.8.11` 及以前全部功能与修复（原生「智能亮屏熄屏」方案 A 联动与隐藏无服务注视亮屏、满血智能切换刷新率、电池/控制中心/魔盒全 6 档调度联动、联咏 NT36532 硬件游戏触控与亮屏 `+500ms` 补刷、0.82s 关机动画与零 `/data` 卸载占用、B 站平行视界高刷、杜比热切旁路与蓝牙原厂调音、8GB 零 `swapoff` ZRAM、卸载零软重启、酷安/相册 UltraHDR 零爆闪、横屏零爆音、vivo 互传 160MHz 同频 SCC、14 路蓝牙无损音量曲线与通信共享加固等）。

---
## v2.8.11（内置 LSPosed v4.11 + 原生杜比 v1.5）

### 原生系统联动升级、游戏魔盒精修与联想硬件游戏触控接入
- **系统原生「智能亮屏熄屏」联动（方案 A）与隐藏无效注视亮屏**：将双击亮屏（`bbk_smart_wakeup` -> `/proc/gesture_control`）与抬起亮屏（`bbk_raiseup_wake_enable_setting` -> `wake_gesture_enabled`）完整接入系统原生设置开关，老版本双击亮屏设置通过一次性迁移标记平滑接管且绝不覆写用户关闭意图；在 `com.vivo.motionrecognition` 中隐藏缺少 vivo 私有注视服务的「智能保持亮屏」开关与设置搜索索引；磁吸皮套开关保持在 WebUI 独立管理。
- **满血 OriginOS「智能切换」刷新率（`mode=1`）**：解除 `SmartRefresh` 对第三方应用与系统的 `60Hz` 白名单锁，日常应用全面实现触摸跟手 `144Hz` + 静置回落 `60Hz` 省电；同时自动识别活跃/已知游戏包（含 `perf_game_list`）在智能切换档下锁定全程稳帧，彻底杜绝游戏中 3 秒无触摸掉回 `60Hz`；完整尊重用户手选的 `60/90/120Hz` 与相机/扫码/通话黑名单，并补齐方案 A `mode="*"` 通配与主屏过滤。
- **打通系统电池 / 控制中心 Monster / 游戏魔盒全 6 档调度（零 WebUI 冲突）**：补齐 `vivo.software.monstermode$vivo-support` 特性（`uninstall.sh` 卸载同步剥离），在 `tb710_perf_apply.sh` 新增日常省电（Mode 4）与日常性能（Mode 5）两档并精确对齐 SM8650Q OPP 频点（日常 3 档全部 `THERM_CASE=0` 零待机发热），游戏 3 档对接省电/均衡/Monster（`THERM_CASE=300`）；WebUI 手动档位与外接 Scene（Mode 9）保持最高优先级且采用单写防并发协议，与系统设置零冲突。
- **游戏魔盒 UI/GPU 精修与空壳清理**：放行 `system_app` 最小只读 `vendor_sysfs_kgsl*` SELinux 规则恢复侧边栏真实 `GPU xxx MHz` 读数；修复 400dpi 平板下 `GPU` 折行成 `GP / U` 及 5 档刷新率刻度（`智能/60Hz/90Hz/120Hz/144Hz`）在 `FrameSelectView` 中竖向折行；彻底隐藏无硬件后端的空壳「超感触控」与「游戏音效 / 超感音域」。
- **接入联想原厂联咏 NT36532 真硬件游戏触控**：进游戏亮屏自动开启 `/proc/game_mode=1`（固件 `0x79 0x02` 高响应游戏触控），并联动游戏魔盒防误触开关到 `/proc/game_edge`（固件 `0x7F 0x02`）；支持游戏中途息屏再亮屏 `+500ms` 自动补刷（规避唤醒 ~220ms 固件重载复位），退游戏或息屏立即双归 `0`。
- **底层健壮性打磨**：`service.sh` 启动切根目录 `cd /` 消除后台守护目录占用；`customize.sh` 调整杜比脏库一次性清理时机先于 `DolbyService` 启动；全模块 35 个系统作用域（零游戏包）。

### 保留项
- 完整保留 `v2.8.10` 及以前全部功能与修复（0.82s 关机动画与 `/mnt/tb710_bind` 零 `/data` bind-mount 占用、B 站平行视界方案 A 高刷、蓝牙杜比脏库修复、卸载零软重启与 `KsuEnv` 双层解耦、酷安/相册 UltraHDR 零爆闪、杜比热切旁路与低音量/MMAP 零绕过、8GB 零 `swapoff` ZRAM 与零拷贝主题挂载、横屏 QQ/音乐零爆音、vivo 互传 160MHz 室内信道同频 SCC、14 路蓝牙无损音量曲线、屏幕色彩三档 DPU 桥接、长息屏防锁 60Hz 与自定义刷新率默认 144Hz、图标风格与开放异形引擎、最近任务内存胶囊、零进程霍尔皮套桥接与通信共享加固等）。

---

## v2.8.10（内置 LSPosed v4.10 + 原生杜比 v1.5）

### 关机/重启秒响应根治、B 站平行视界高刷（方案 A）与蓝牙杜比原厂调音恢复
- **根治关机 / 重启 10 秒画面死等与 `/data` 卸载占用**：重构 `/system/media/shutanimation.zip`（严格 `ZIP_STORED`，将原厂无限循环 `p 0 0` 改为有限循环 `p 1 8`）并补齐 `system_server` 启动 `bootanim` 与 `bootanim` 写 `sys.boot.animshutdown=1` 两条最小权限 SELinux 规则；全量 28 处模块文件 bind-mount 与后台守护脚本迁入独立内存暂存区 `/mnt/tb710_bind`（`tmpfs`，实测仅占 `4.6M` RAM，彻底实现自定义 `/data (dm-51)` bind-mount 清零），调度与手写笔监听优先切换至系统原生 `/system/bin/inotifyd`；并在 `initrc/commshare.rc` 挂载 `on property:sys.shutdown.requested=*` 与 `on shutdown` 双触发清理服务 `tb710_shutdown_cleanup`（52ms 瞬清全部模块守护）。真机实测关机动画等待从 `10.8s` 直降至 **`0.82s`**，进入 `vdc volume shutdown` 仅 **`1.50s`**，整机重启断电总耗时 **`3.31s`**。
- **B 站等平行视界 / 视频详情页智能高刷（方案 A）**：`RefreshRateFixHook`（`AioFix v4.10`）将原厂 Activity 级硬锁 `60Hz` 策略智能转换为 `touchMin=60 / touchMax=用户允许最高刷新率` 交互升频模式，实现手指触摸/滑动评论区跟手 `144Hz`、静置播放视频自动回落 `60Hz` 省电；精准排除相机/扫码/截屏/VoIP 通话并完整尊重用户在「自定义应用刷新率」中手选的 `60/90/120/144Hz` 档位。
- **蓝牙杜比旧版脏库自动修复（恢复耳机原厂智能均衡）**：`customize.sh` 新增一次性安全迁移（带标志保护，若用户曾自定义杜比子参数则自动保留），覆盖升级时清理早期旧版杜比 APK 残留的 `/data/vendor/dolby/dax_sqlite3.db` 脏数据，重启后由 DMS 按联想原厂 `dax-default.xml` 重建干净库，自动恢复「动态」模式下蓝牙耳机/有线耳机的原厂智能均衡（`ieq_enable=1 / Balanced`）。

### 保留项
- 完整保留 `v2.8.9` 及以前全部功能与修复（卸载零软重启与 `KsuEnv` 双层解耦、酷安/相册 UltraHDR 零爆闪、杜比热切旁路与低音量/MMAP 零绕过、8GB 零 `swapoff` ZRAM 与零拷贝主题挂载、横屏 QQ/音乐零爆音、vivo 互传 160MHz 室内信道同频 SCC、14 路蓝牙无损音量曲线、屏幕色彩三档 DPU 桥接、长息屏防锁 60Hz 与自定义刷新率默认 144Hz、图标风格与开放异形引擎、最近任务内存胶囊、零进程霍尔皮套桥接与通信共享加固等）。

---
## v2.8.9（内置 LSPosed v4.9 + 原生杜比 v1.5）

### 卸载安全、酷安 UltraHDR 零爆闪、杜比热切旁路与 8GB 零 swapoff 稳定性全面升级
- **根治卸载模块后锁屏无限软重启**：修复 `TimeZoneApplier.applyTimeZone` 原始 `boolean` 护盾的拆箱 NPE；新增 `KsuEnv` 纯内存只读检测（`ro.tb710.hwfix.active=1`）解耦 A 层底包保命护盾（防快充 30s 关机、防 GNSS/时区软重启、防 `audioserver` 崩溃）与 B 层模块增强 Hook；新增 `uninstall.sh` 在卸载时自动清理 `CommShare` 暂存区、刷新 KSU `initrc`、清理历史落盘 `persist.*` 脏属性、剥离 `vivo_features.txt` 定位时区特性并恢复系统配置权限；`service.sh` 与 WebUI 全部收敛为 `resetprop -n` 零持久化污染。
- **根治酷安 / 相册 UltraHDR 图片 4Hz 爆闪与 10 秒后变暗失效**：`HdrBrightnessFixHook` 的 `getVivoXdrInfo` 改为按真实状态动态上报 `xdrState`（活跃 `3` / 退场 `5` / 回 SDR `0`），根除 `HdrRenderState.updateForFrame` 强砸 `1.0×` 导致的 2.5~5.4Hz 锯齿爆闪与 10 秒后锁暗；`handleHdrSdrNitsChanged` 迁入 `beforeHookedMethod` 拦截主屏毒广播；提亮/退场过渡斜率升至 `700/800`（约 400ms 入场 / 250ms 退场，告别 9.7s 龟速爬坡）并 Hook `RampAnimator.isXdrMode()=true` 防高亮度降速；`BacklightAdapter.setBacklight` 双向先后协同 `dimmingRatio` 与背光；`SF 1008` 覆盖整个 UltraHDR 会话消除 SDM 70ms 切合成跳变，并配备满亮度零残留与 `1200ms` 退场看门狗确保退出必归 `0`。
- **修复杜比全景声总开关热切失效与低音量 / MMAP 绕过**：内置带原厂体积校验（`2422344 B`）的 19 指令热旁路微补丁 `libswdap.patched.so`，在原厂 mutex 保护下实时同步 `DAPO=0 -> EffectDap::setBypass`，实现播音中关闭杜比毫秒级淡出真旁路、重开杜比毫秒级平滑淡入恢复满血 68 参数 DSP；纯内存关闭低音量自动旁路（`ro.vendor.dolby.dap_bypassed_on_tiny_volume=false`）与 AAudio MMAP 绕过（`aaudio.mmap_policy=1`）；原生杜比控制器同步升级至 `v1.5`。
- **根治 8GB 机型更新后偶发反复重启（源头零 `swapoff` ZRAM + 零拷贝主题挂载）**：`post-fs-data.sh` 预写压缩算法并单文件 bind-mount 定制 `/vendor/etc/fstab.zram_wb`，由 `init` 原生 `swapon_zram` 一步到位建成目标容量 ZRAM，实现开机 **0 次 `swapoff`**；删除 `service.sh` 二次强杀 `swapoff` 并对兜底路径增加 `128MB` 容差与内存余量门禁；后台 AOT 编译推迟至 `+80s` 且逐包检查 `MemAvailable > 1200MB`；`/system/etc/theme/style` 改为零拷贝混合挂载净省约 `244MB` 不可回收 RAM（已装质感图标扩展包时自动跳过）；`sqlite3` 作用域同步收敛为单次 `BEGIN IMMEDIATE` 事务 + 版本标记；`EasyShareP2pHook` 移除全局互斥锁改无锁单整数缓存；`initrc/commshare.rc` 补齐 `override` 消除开机重复执行报错。

### 保留项
- 完整保留 `v2.8.8` 及以前全部功能与修复（横屏 QQ / 音乐零爆音、vivo 互传 160MHz 室内信道同频 SCC、8GB NRMS/LMKD 后台留存调优、14 路蓝牙无损音量曲线、核心系统包防静默偷更护盾、屏幕色彩三档 DPU 桥接、长息屏防锁 60Hz 与自定义刷新率默认 144Hz、图标风格与开放异形引擎、最近任务内存胶囊、零进程霍尔皮套桥接、通信共享加固、HDR10/HLG 视频与蓝牙通话等）。

---
## v2.8.8（内置 LSPosed v4.8 + 原生杜比 v1.4）

### 爆音根治、vivo 互传 160MHz 冲突修复、HDR 零闪烁与 8GB 后台留存全面升级
- **根治横屏 QQ / 音乐播放爆音（0 损音质）**：在 `initrc/commshare.rc` 与 `post-fs-data.sh` 关闭 SM8650Q DPU 对 UI 图层的硬件内联旋转（`vendor.display.disable_inline_rotator_ui=1`、`enable_rotator_ui=0`），彻底消除横屏文件浏览/聊天气泡与音频输出并发引发的爆音；完整保留 YUV 视频硬件旋转加速与原厂杜比音质，原生杜比同步升级至 `v1.4` 去除冗余 `screen_rotation` 写参竞争。
- **根治 vivo 互传 5180MHz @ 160MHz 冲突与「设备忙」**：单文件挂载 `WCNSS_qcom_cfg.ini` 启用 5G 室内信道 P2P GO 与 STA+SAP/GO SCC 并发（5G 信道表扩展开放 Ch 36–64 / 5180MHz）；新增 `EasyShareP2pHook`（同时纳入 `com.vivo.easyshare` 作用域），动态放行 `config_wifiEnableStaIndoorChannelForPeerNetwork` 并为 `WifiP2pManager` 的 `removeGroup`/`createGroup` 加装异步栅栏与自动退避重试，**完全不伤通信共享（CommShare）**。
- **酷安 / 相册 UltraHDR 提亮、退场零爆闪与三档色彩联动**：`HdrBrightnessFixHook` 补齐 UltraHDR Gainmap `5.0×` 提亮兜底，并新增退出 HDR 动画期 `sdrWhitePointNits` 锚定（待背光回落至 SDR 目标 `1%` 内再解除），彻底消除退出瞬间的全屏爆闪；`DisplayColorFixHook` 修复旧版 `1023(0,0)` 引起的 144Hz `map unknown` 刷屏与画面闪烁——标准（`257,1`）与专业（`0,1`）进退 HDR 零色域切换，仅艳丽模式（`1,0+1.15f`）自动避让至 `1023(0,1)+sat=1.0` 并带 `700ms` 退出防抖（息屏立即还原）。
- **8GB 后台留存根治 & ZRAM 脚本 4 处缺陷修复**：修复 `/data/adb/tb710_prefs.conf` CRLF 污染导致的配置解析失效、`service.sh` 开机 15 秒与系统 `swapon_zram` 竞态及 `watermark_scale_factor` 被覆写问题，删除无效 `extra_free_kbytes`，开机稳定生效 `8 GiB lz4 ZRAM + wsf=25`；新增 `RamRetentionHook`（作用域 `com.vivo.sps`）温和化 NRMS 下发至 `lmkd` 的参数（`thrashing=58%`、`minAdj=700`、`psi=100/200`）并合理压低 8GB 机型 NRMS 查杀水位；移除 `SPSGuard` 15 分钟后自杀降级，保留原生 Doze 深度休眠兼顾多后台留存与待机续航。
- **蓝牙音量与基础体验完善**：对齐 14 路蓝牙音量曲线至 `0 dB` 无损上限（解决部分蓝牙/TWS 耳机最大音量偏小），完善天气定位基础服务支持。

### 保留项
- 完整保留 `v2.8.6` 及以前全部功能与修复（核心系统包防静默偷更护盾、屏幕色彩三档 DPU 桥接、长息屏防锁 60Hz 与自定义应用刷新率默认 144Hz、图标风格与开放异形引擎、最近任务可用内存胶囊、磁吸皮套零进程原生霍尔桥接、通信共享防断联与防杀加固、HDR10/HLG 视频与杜比全景声等）。

---

## v2.8.6（内置 LSPosed v4.6 + 原生杜比 v1.3）

### 系统功能补全、刷新率与外设稳定性综合更新
- **核心系统应用防静默偷更护盾 & WebUI 巡检还原**：新增 `SystemUpdateGuardHook`，默认拦截应用商店、后台静默安装等全源通道对 27 个内置核心系统包（含联想相机、通信共享 `connbase/vdfs`、桌面、游戏魔盒等）的外部覆盖更新，避免系统补丁与垫片失效；WebUI 提供「核心包完整性巡检」与一键卸载 `/data/app` 覆盖层恢复原厂，同时提供「临时允许系统更新」开关供手动测试。
- **屏幕色彩三档点亮与联想原厂硬件 DPU 桥接**：启用原生「设置 → 显示与亮度 → 屏幕色彩」三档模式与冷暖色温条并对接联想硬件 DPU 管线——**专业**走联想出厂 sRGB / 专业 P3 3D-LUT 精准校色（`RI=0`）、**标准**激活联想原厂 SixZone 调色与肤色保护（`RI=257`）、**艳丽**采用原生广色域直出叠加适度饱和度提振（`1.15×`），三档区分清晰且标准/专业档零矩阵不污染 HDR10/HLG 画面。
- **根治长息屏亮屏锁 60Hz & 自定义应用刷新率默认 144Hz**：新增 `RefreshRateFixHook`——在 `SettingsProvider` 精准拦截后台省电进程将刷新率偷降为 `60Hz`（100% 放行系统设置、游戏魔盒与手动切换）；同时将「自定义应用刷新率」默认档位调整为 `144Hz`（新装应用、首次初始化与点击「恢复默认」均为 `144Hz`，用户仍可自由修改任意应用为 `60/90/120/144Hz` 且精准修复此前手选 `120Hz` 被基础包强抬回 `144Hz` 的冲突）。
- **图标风格串台根治 + 官方主题图标解锁 + 开放模式真异形引擎**：修复在系统设置切换「开放 / 精致 / 简约」与主题图标风格时跨套串台、部分图标失真问题，解锁官方主题图标应用并实现开放模式原生异形渲染。
- **多任务后台可用内存胶囊**：新增 `RecentsRamOverlayHook`（零新增 LSPosed 作用域），在最近任务底部操作栏上方原生渲染毛玻璃可用内存胶囊（如「可用 3.8 GB / 8 GB」），事件驱动零轮询、零延迟同步退场，支持在 WebUI 一键开关。
- **磁吸皮套零进程原生 `hall_irq` 桥接**：退役旧版 `lid-daemon.sh` / `lid-wake.sh` 常驻脚本，通过 `hall_irq.kl` 与 `HallSmartCoverHook` 直接在 `PhoneWindowManager` 响应霍尔键值，零额外后台进程、支持 3 档开关（合盖息屏+开盖亮屏 / 仅合盖息屏 / 关闭）及 WebUI 霍尔中断自检。
- **修复 vivo / iQOO TWS 蓝牙耳机默认最大声与音量无法调节**：关闭半残 LE Audio / BAP / VCP / CSIP 协议属性组，防止双模耳机绕过 AVRCP 绝对音量控制；并在 `post-fs-data` 启动前对蓝牙持久化音量 XML 执行跨阶数等比缩放与越界自愈。
- **通信共享搜索不到设备修复 & 进程防杀加固**：从 `hosts_privacy` 移除被误拦的通信共享 / 互联相关域名并放行正常解析，扩展 7 个通信共享核心进程 `-500` 防杀与防冻结保护。
- **调度默认恢复 v2.8.5 经典版 + WebUI 按需弹性调度 & 外接调度让位**：默认保持与 `v2.8.5` 一致的经典省电均衡调度，WebUI 新增「高负载弹性游戏调度」独立开关按需开启，并支持「外接 Scene」完全让位模式（Mode 9）；同步优化四扬声器 `screen_rotation` 参数幂等去重。

### 保留项
- 完整保留 `v2.8.5` 及以前全部功能与修复（后台单卡清理与音乐关闭、FakeGPS 模拟定位防软重启、充电触控手写笔按需休眠、柔化自动亮度曲线、通用强制横屏与按需竖屏相机旋转、横屏游戏防切竖屏、锁屏去黑圆角、HDR10/XDR、自定义音量阶数、原生杜比与蓝牙通话等）。

---

## v2.8.5（内置 LSPosed v4.5 + 原生杜比 v1.3）

### 后台清理、模拟定位、充电触控与自动亮度专项修复
- **修复音乐软件后台无法关闭 & RAM 清理失效**：在 `VivoAmsImpl.forceStopPackageByRms` 放行 OriginOS 7 最近任务单卡上滑（`single-cleaner`）与一键清理（`cleaner`），彻底解决 QQ 音乐、自带音乐等音频应用划掉后后台仍在播放的问题；同时将 `com.tb710.aiofix`（人脸引擎服务）加入清理与 Freezer 豁免白名单，一键清除后杜比全景声、通信共享与人脸引擎全部原 PID 保活。
- **根治 Wi-Fi 版 FakeGPS / 模拟定位导致的 `system_server` 软重启**：双链路彻底修复——拦截 `VivoGnssLocationProviderImpl` 9 个未判空方法消除无 GNSS HAL 硬件的空指针异常，同时补齐 `system_server` 写 `radio_prop` 的 SELinux 策略并为 `TimeZoneApplier.applyTimeZone` 加装异常兜底，解决模拟坐标触发 `VivoTimeZoneCorrection` 写 `persist.radio.vivo.zone` 被拒导致的系统软重启。
- **充电触控抗干扰优化 & 四向触控方向实时同步**：无蓝牙手写笔时开机默认关闭 `/proc/support_pen=0` 降低充电共模噪声干扰，连笔自动开启 `1` + 120Hz、断笔复原 `0`，并在 WebUI「性能与硬件」页新增 `自动按需 / 常开兼容` 即时切换开关与仪表盘触控方向监测；实时监听屏幕四向旋转（`0°/90°/180°/270°`）同步写入 `/proc/panel_direction`。
- **自动亮度室内曲线柔化**：重调 `pad_lcd_v1` 与 `UserModifyCurveV3` 10 段连续曲线，压低 `5–1000 lux` 室内过亮段（贴合联想原厂 70 nit 舒适区，较旧版柔和约 30%），保留 `0 lux = 2 nit` 夜间底线与 `10000 lux = 800 nit` 户外峰值及用户拖动学习，首次升级自动清除旧版过亮缓存。

### 保留项
- 完整保留 `v2.8.4` 全部功能与修复（通信共享游戏防断联增强、自动亮度 0 lux 修复、锁屏解锁去黑圆角、通用强制横屏与按需竖屏相机旋转、横屏游戏防切竖屏、爱奇艺/B站 HDR10、时间光影、自定义音量档位、杜比与蓝牙通话等）。

---

## v2.8.4（内置 LSPosed v4.4 + 原生杜比 v1.3）

### 通信共享游戏防断联稳定性增强
- **进程与内存护盾**：新增 `ProcessList.setOomAdj` 保护并将 `com.vivo.vdfs` / `com.vivo.linkservice` 压低至 `-500`，防止 8GB 机型游戏高负载下原生 `lmkd` 误杀导致通信共享断联；同时放行 `deviceaccessory:ai` / `:kit1` 冗余缓存进程，立省约 228 MB 内存。
- **`ConnBase` 防 192 秒空闲误断**：Hook `P2pIdleTimeoutListener.onAlarm` 与 `VivoConnectService$3`，当 `vcmsnet00/10` 正在承载共享流量时仅重置闹钟、不因蓝牙瞬断误判 P2P 空闲而掐断连接。
- **内核网络缓冲与 P2P ARP 保活**：调大 `net.core.rmem_default` / `wmem_default` 至 1 MB（`netdev_max_backlog=4096`），拉长 IPv4/IPv6（含动态 `p2p0`）邻居表 `gc_stale_time=600`、`base_reachable_time_ms=60000`，避免游戏突发丢包及 `libhons_vmnet` 因 ARP 老化关闭转发通道。
- **游戏态动态 Wi-Fi 低延迟锁**：仅在「游戏前台亮屏 + 通信共享活跃」时自动申请 `WIFI_MODE_FULL_LOW_LATENCY`（`d2dSatisfiesConnection=true`），退出游戏或息屏立即释放，兼顾低延迟抗断流与日常零待机耗电。

### 保留项
- 完整保留 `v2.8.3` 全部功能与修复（自动亮度 0 lux 修复与平板 LCD 曲线、应用前台锁屏去异常圆角、通用强制横屏与按需竖屏相机旋转、横屏游戏防切竖屏、爱奇艺/B站 HDR10、时间光影、自定义音量档位、杜比与蓝牙通话等）。

---

# 更新日志（TB710FU OriginOS 7 全能修复）

## v2.8.3 (2026-11-27)
- **新增通用全屏强制横屏**：在 `system_server` 层破除夸克浏览器（`com.quark.browser`）等应用的平行视界竖栏限制，实现 `3200×2000` 全屏横屏且保留小窗比例（WebUI 实时切换，无需应用进程注入）
- **按需修复强制横屏竖屏相机 90° 顺时针旋转**：严格仅对开启强制横屏的应用恢复 `sys.multiwin_for_camera` 原生 `cameraserver` 旋转补偿，修复 QQ 强制横屏后相机画面顺时针旋转 90° 问题（未开启强制横屏零影响）
- **新增原生横屏游戏防切竖屏护栏**：保护《崩坏：星穹铁道》《原神》等横屏游戏不被 Android 17 `357141415` 误切竖屏，并自动自愈历史误开项
- **根治前台应用锁屏解锁四角 117px 黑圆角**：归零解锁动画过渡圆角与屏幕装饰圆角，消除 QQ 等应用在前台时解锁瞬间的异常黑圆角
- **根治自动亮度掉最低**：还原联想 `stk_stk6b9x` 真实光感 `lux`（修复 `BaseLightFusion` 归零），启用 `pad_lcd_v1` 曲线并挂载 `SensorFrameworkConfig.json` 关闭屏下光感截图
- **隐藏锁屏右下角空白相机图标**：自动切换为原生 `com.vivo.none`
- 内置 LSPosed 模块升级至 `v4.3` (`vc=44`)，杜比全景声保持 `v1.3` (`vc=13`)

## v2.8.1 (versionCode: 281 / AioFix v4.1 / Dolby v1.3) - 2026-11-26
- **根治游戏态「游戏魔盒重播进入动画」联动「通信共享」断连**：定位并拦截 `system_server` 内 `RMAms.killProcess` / `stopPackage` / `VivoAmsImpl.forceStopPackageByRms` 在游戏中因内存压力误杀 `com.vivo.gamecube:assistantui`（重拉起冷启动重播进游戏横幅并在 3 秒后触发清后台），并为 `com.vivo.connbase*` / `vdfs` / `handoff` / `vmdri` / `linkservice` 全链路加上防强杀与防冻结护盾，彻底解决游戏中通信共享掉线问题。
- **修复截图动画明显掉帧（144Hz 瞬时脉冲 + 原生 AOT 编译）**：针对移植包 `com.vivo.smartshot` / `upslide` / `systemui` / `card` 默认处于 `[status=verify]` 纯解释执行及日常省电档 GPU 卡在 `231MHz` 的问题，新增刷入/开机单次 `speed` 原生编译与截屏绑定瞬间 `1.8s` GPU/DDR/Gold-B 瞬时提频脉冲（不切温控档、不重启 `thermal-engine`，动画结束自动归位省电档），实测截图掉帧率压降至 `6.59%`、GPU P95 稳定 `7ms`。
- **自愈恢复「智能侧边栏」与「原子组件商店」**：移除 `v2.8` 误禁用列表中的 `com.vivo.card`（`SuperCard.apk` 智能侧边栏插件本体）与 `com.vivo.cardstore`，刷入与开机自动恢复启用并自愈因预测性返回互斥遗留的 `upslide_open_quick_app_small_window=close` 死锁状态。
- **大型游戏（如《金铲铲之战》）防闪退与 `8G/12G/16G` 全运存自适应调度**：
  - 游戏内呼出小窗/通知失焦新增 **`15 秒` 性能降级防抖**，彻底消除切小窗瞬间 `0ms` 跌落日常频点与重启 `thermal-engine` 造成的帧率塌陷；修复高温退档误清零 `cooling_device` 引发的瞬态压降；
  - 拦截 Vivo `SPS/PEM` 低内存自杀机制误杀前台/小窗及近期活跃游戏，自动剔除 `forbidBgStartAppsName.txt` 游戏黑名单；
  - 移除阻塞 `kswapd` 回收的 `lru_gen/min_ttl_ms=1000`、开机桌面期 `swapoff` 内存冲击及全局强锁游戏 `144Hz` 属性；按物理运存（`8GB` vs `12GB/16GB`）动态匹配 ZRAM、`swappiness` 与 `LMKD` 阈值。
- **根治 HDR / UltraHDR 小窗失效与 5 分钟衰减**：解除 `display_id_hdr.xml` 的 `timeMaxSecs=300`（5 分钟硬限时）与省电拦截，将触发面积阈值下调至 `0.5%` 支持自由小窗 HDR，并在 `HdrBrightnessFixHook` 实现内置主屏与虚拟屏严格隔离及小窗 XDR 免旁路。
- **恢复系统设置「时间光影」与「重绘图标」原生开关**：精准区分官方内置主题与第三方下载 `.itz` 主题包，在官方主题下完整恢复 `设置 → 桌面、锁屏与壁纸 → 图标` 中的「时间光影」与「重绘图标」原生入口，同时保持第三方 `.itz` 图标包零冲突共存。
- **SukiSU WebUI 精简与「精细 150 级 / 联想原厂 15 级」音量模式切换**：移除与系统设置重复的 4 个冗余开关；新增「精细 150 级」与「联想原厂 15 级」音量步进无损换算切换、运存规格自适应识别与近期游戏异常退出原因诊断面板。

## v2.8 (versionCode: 280 / AioFix v4.0 / Dolby v1.3) - 2026-11-26
- **根治杜比全景声后台被杀与冻结断链**：新增 `system_server` 防强杀与防冻结保护（拦截 Vivo Cleaner / RMS / `FreezerHandle`）及音频起流自愈保活，Session-0 `dap` 全局音效全天候在线；首次升级自动向控制中心追加「杜比全景声」快捷磁贴。
- **消除音乐 App 硬件直通（Offload）绕过杜比无音效**：关闭 `compressed_offload` 旁路，QQ音乐 / 酷狗 / i音乐 / 网易云等统一走 `deep_buffer` 100% 经 `libswdap.so` 杜比渲染。
- **原生杜比全景声升级至 v1.3（V2+V3 签名）**：默认完整保留联想原厂 `dax-default.xml` 针对四扬声器与耳机分别精调的 20 段频响及人声/IEQ 参数，新增「恢复原厂调音」按钮。
- **修复四扬声器倒置横屏（180° 翻转）左右声道颠倒**：打通联想 HAL 私有参数 `screen_rotation=0|180` → `pal_set_degree()` → `aw_ar_dsp_write_spin()` 实时翻转四扬声器声道矩阵。
- **基于联想原厂 40KB `sku_pineapple` 重建统一 Audio Policy**：彻底移除不存在的虚拟听筒 `Earpiece`（修复微信语音 / VoIP / 通信共享未插耳机时默认无声），恢复系统 `Spatializer` 空间音频、蓝牙 LE Audio、Type-C DP/HDMI 音频、384kHz Hi-Res `direct_pcm`、通话消回声 `Echo Reference` 与 24-bit 录音，完整保留软件 `LHDC` 与蓝牙通话 `BT SCO`。
- **6 核 SM8650Q 硬件中断与 Wi-Fi 7 RPS 精准分流**：将 144Hz 显示/触控/GPU 中断绑定 `Gold-A (cpu1-2)`，UFS/蓝牙串口/USB3/IPCC 与 `wlan0` RPS 分流至 `Gold-B (cpu3-4)`，解放单小核 `cpu0`；UFS 预读收敛至 `256KB`。
- **修复游戏退回日常模式调度残留 Bug**：`tb710_perf_apply.sh` 加入原子互斥锁与双向安全写入器，100% 对称还原 WALT 迁移阈值、`SBT`、`DDR memlat`、`L3 boost` 与 GPU `wake_timeout=60`。
- **消灭后台重启风暴与 SELinux 拒绝**：停用不支持 `soc_id=696` 的 `vendor.qlm-service`（消除 5s 重启死循环与 72.9% AVC 刷屏）、`qti-testscripts`、`console` 与 `mobile_log_d`，实现全机 `dmesg` 零 SELinux AVC 拒绝。
- **桌面「时间光影」与 `.itz` 主题完美共存 + 细节加固**：切换开放/已下载图标不再丢失时间光影开关记忆；HDR 亮度同步严格隔离内置主屏（Type-C 外接屏互不干扰，关开关秒级恢复 SDR）；直驱供电实时同步 `charging_enable` 节点；双击亮屏改为进程内直写（零 `inotifyd`）；`FaceEngineService` 增加调用方 UID 安全鉴权；禁用红外/NFC/钱包等手机幽灵包与死磁贴，多窗上限升至 6 个；升级 `v2.8` WebUI。

## v2.7 (AioFix v3.9) - 2026-11-26
- **修复蓝牙耳机通话（BT SCO）无声**：补全 `audio_policy_configuration_lhdc_sw.xml` 4 个 BT SCO 端口 `<profile>`，并精准 8 字节修补 `audio.primary.pineapple.so` 在 LHDC 软解模式下误拦 BT SCO 路由（`-22`）的校验，零影响 LHDC/AAC 与杜比外放。
- **完整修复桌面图标「时间光影」**：合入 `TimeShadowFixHook`（`q5.g.F()` 解锁 + `IconStyleOverlayView.s1()` 光影渲染 + `IconSettingsFragment.j() -> k()` 修复开关错读 `Settings.System` 回弹），并在「图标」设置页底部正常显示生效。

## v2.6 (versionCode: 260)
- **个性化三件套全量解锁**：新增系统风格（圆角/壁纸吸色/基础色）、时间光影、OriginOS 7 图标风格（精美/简约/原生 16 色盘/质感/已下载 + 默认/开放图标）及 `/system/etc/theme/style/{7,8}` 遮罩支持
- **桌面体验增强**：解锁桌面文件夹 `2x1`（横向）与 `1x2`（竖向）自由切换；桌面设置新增「桌面显示搜索入口」独立开关与底部搜索胶囊
- **原厂 782.4 nits 背光曲线与真 HDR10 / 相册 XDR 对齐**：重构背光坐标系映射与 SDR/HDR 双通道白点分离，支持 HDR10/HLG 视频与相册 UltraHDR/XDR 照片高光激发，同时保证 SDR 界面与文字不刺眼、开机锁屏零过曝零花屏
- **原生硬件级直驱供电（旁路充电）**：打通游戏魔盒与电池设置「直驱供电」开关联动充电 IC (`charging_enable`)，并补齐 SELinux 权限消除 AVC
- **满血游戏性能与联想动态温控联动**：新增 SukiSU WebUI 四档调度面板（智能自动 / 日常省电 / 均衡稳帧 / Monster 满血），Monster 模式自动联动 4224MHz LPDDR5X 满血带宽与联想 `case 300` 游戏温控阈值，纯事件驱动零后台轮询
- **联想原厂相机 (`com.zui.camera`) 深度修复**：修复 `2x/4x/8x` 变焦拍照 `SIGILL` 闪退、人像追踪异常及物理微距镜头 (`Device 2`) 调用
- **酷安 / B站等第三方应用防闪退与防吞草稿 (`SPSGuard`)**：修复 OriginOS 7 后台管控 (`com.vivo.pem` / `SuperProcessSystem`) 每 5 分钟误调 `forceStopPackageWithoutCancelNotification` 静默强杀前台打字应用及清空草稿的原生 Bug
- **自动同步 LSPosed/Vector 作用域**：刷入模块自动同步新增推荐作用域（`com.bbk.theme`、`com.vivo.gamecube`、`com.vivo.pem`、`com.vivo.sps` 等），内置 `TB710FU_OOS7_AllInOne_v3.8.apk` 与 `TB710FU_DolbyAtmos.apk` 自动覆盖升级（2026-11-25）

## v2.5.4 (2026-11-25)
- **修复 `service.sh` 开机时序 Bug（推荐所有用户更新）**：将原子隐私系统（`XSpace` 建 `virtual_system` + 恢复设置入口）、多应用强制横屏（`am compat`）与默认时区兜底移至 `sys.boot_completed=1` + 10s 后一次性执行，彻底解决部分升级用户开机过早调用 `pm/am/cmd` 导致原子隐私系统入口未自动恢复的问题（零常驻、零轮询、不影响 Deep Doze）
- 完整包含 `v2.5.3` 全部功能（时区列表空白修复、原子隐私系统、物理微距副摄直连、SukiSU WebUI 控制台、HDR 亮度同步、息屏防卡顿）

## v2.5.3 (2026-11-25)
- **彻底修复时区列表空白与双清默认格林尼治（GMT+0）**：在 `vivo_features.txt` 补齐 `vivo.software.timezonecorrection$vivo-support` 恢复 `tz_moniter` 系统服务与 247 城市手动时区列表；`service.sh` 新增条件兜底，仅在未设置或默认 GMT/UTC 时自动设为 `Asia/Shanghai`
- 完整包含 `v2.5.2` 全部功能（原子隐私系统零轮询修复、物理微距副摄直连、联想相机拍照修复、SukiSU WebUI 控制台、HDR 亮度同步、息屏防卡顿）

## v2.5.2 (2026-11-25)
- **彻底修复原子隐私系统（`XSpace`）**：恢复 `/data/vivo-common` 原厂 `0777` 权限 + 一次性幂等初始化 `/data/vivo-common/virtual_system`（`0770` + `vivo_data_file`）与首次设置入口恢复，**零后台轮询、不破坏 Deep Doze**；真机冷重启实测隐私空间（user 666）创建、切换与持久化全部正常
- **新增作用域醒目提醒**：在 SukiSU Nova 模块说明与刷入完成输出中提醒用户重启后到 Vector / LSPosed 重新勾选推荐作用域
- 完整包含 `v2.5.1` 全部功能（真物理微距副摄直连、联想相机拍照修复、SukiSU WebUI 控制台、HDR 亮度同步、息屏防卡顿）

## v2.5.1 (2026-11-25)
- **真正点亮后置物理微距副摄（`Device 2`）**：新增 `sepolicy.rule` 放行 `cameraserver` 读取 `camera2_extensions_prop`（解除 `expose Aux 0` 拦截），配合 LSP **v3.7.1 (38)** 将联想相机微距直连物理副摄 `Device 2`（实测 `CamX cameraId: 2` 正常取景与拍照）
- 完整包含 `v2.5` 全部功能（SukiSU WebUI 控制台、自选强制横屏、可调 ZRAM/GPU、HDR 亮度同步、息屏防卡顿）

## v2.5 (2026-11-25)
- **新增 SukiSU WebUI 控制台**：系统全项体检、自选应用强制横屏管理器（`357141415` 持久化）、ZRAM 可调（关闭/4G/6G/8G/12G 与 lz4/zstd）、Adreno 750 GPU 灵敏度即时调节、HDR/人脸补光/双击亮屏快捷开关
- **修复联想相机拍照与微距闪退**（LSP v3.7）：绕过 `libmorpho_ImageRefiner.so` 拍照 `SIGILL`，从 `CameraId` 源头与 `CameraManager` 修复微距 `-1` 越界与故障 13
- **修复 HDR / UltraHDR 亮度同步**（LSP v3.7）：同步真实背光 nit 值到 `SurfaceFlinger`，移除虚假 `vivo.hardware.display.xdr` 声明
- **息屏卡顿与细节打磨**：屏蔽 Q4 独显探测（`persist.vivo.displayic.enable=false`）、不再覆写人脸解锁补光设置、补全 `logpersistd_logging_prop` SELinux 规则、开启 MGLRU `min_ttl_ms=1000`
- 内置 LSPosed 模块升级至 **v3.7 (37)**，原生杜比全景声保持 **v1.2 (12)**

## v2.4.3 (2026-11-25)
- **录音与语音输入音量修复**：`mixer_paths_pineapple_mtp.xml` 将内置麦 `speaker-mic` 数字前级 `TX_DEC0/2 Volume` 从 `84`（0 dB）提升至 `96`（+12 dB，响度提升 4 倍），保持 `ADC1/2=12` 不变，零影响小V 硬件唤醒与通话 AEC。
- **GPU 频率锁定修复与调频优化**：`sm8650q_sched.sh` 将 `default_pwrlevel` 恢复为 `11`（231MHz，彻底解除空闲锁 366MHz），同时启用 `devfreq/mod_percent=120`（+20% 动态升频灵敏度），兼顾空闲省电、高级材质流畅与游戏 903MHz 满血释放。

## v2.4.2 (2026-11-24)
- **三指手势修复**：补齐 `vivo.software.globalgesture`，恢复三指下滑截屏、三指上滑分屏与三指区域截屏。
- **冷启动流畅度优化**：新增 6 核 `targetconfig_6core.xml` 修复高通 `perf2-hal` 拓扑；内置 LSPosed 模块升至 **v3.6**（纯 Java 拦截缺失 `IVPerf` 阻塞，无需新勾作用域）；`sm8650q_sched.sh` 优化 `input_boost_ms=120` 与 `top-app uclamp.min=15`。
- **高级材质 GPU 起步优化**：Adreno 750 起步唤醒档位 `default_pwrlevel=9`（366MHz），缓解退出控制中心实时模糊掉帧，空闲仍正常回落 231MHz。
- **原生杜比全景声 v1.2**：按场景模式独立保存并对齐原厂调音、消除播歌重连抖动、彻底隐藏左上角状态栏 `DO` 图标与常驻通知。

## v2.4.1（修复设置搜索栏悬浮键盘卡死与重影白屏，内置 LSPosed v3.5）- 2026-11-24
- **修复系统设置搜索栏在悬浮键盘 / 实体键盘下无法进入搜索态、透底重影或左栏白屏**：在 `TB710FU_OOS7_AllInOne.apk`（`v3.5`）新增 `SettingsSearchFixHook`，绕过 OriginUI `VSearchView`（`wa.z.g3()`）对底部 IME `WindowInsetsAnimation` 的死等逻辑，点击搜索框即可瞬间切入搜索态并显示「搜索建议」、右侧 `×` 取消按钮与弹起悬浮键盘，退出干净无白屏（悬浮键盘 / 常规软键盘 / 磁吸实体键盘全兼容）。

## v2.4（蓝心小V硬件唤醒 + 通信共享长稳加固 + QQ横屏修复，内置 LSPosed v3.4）- 2026-11-24
- **新增蓝心小V（“小V小V”）ADSP LPI 硬件语音唤醒**：内置 `UserDefinedMi.udm`、`udk7_opaque.bin`、修补版 `liblsmclient.so`、4 条 `ListenSoundModel` SELinux 规则及 `XiaoVUdk7Hook`（合入 `TB710FU_OOS7_AllInOne.apk` `v3.4`）。实测走高通 ADSP 硬件低功耗通道（`powerConsumptionMw: 0`，零 AP 录音、零常驻唤醒锁），不影响待机续航。
  - **老版本升级提示**：覆盖更新重启后，请在 Vector / LSPosed 管理器中为 `TB710FU_OOS7_AllInOne` 勾选新增作用域 **`语音唤醒`（`com.vivo.voicewakeup`）** 后即可立即生效。
- **通信共享 4 项长稳加固**：`persist.radio.multisim.config=dsds` 持久化防重载丢失；移除 `vendor.vivorild` 的 `oneshot` 实现崩溃自动拉起；开机双检 `vcmsnet00`/`vcmsnet10`；将 `com.vivo.connbase`、`com.vivo.connbase.connectcenter`、`com.vivo.vdfs`、`com.vivo.vmdri` 加入 `deviceidle` 白名单防后台冻结。
- **修复 QQ 群文件等子界面强制竖屏**：开机自动对 `com.tencent.mobileqq` 开启系统原生 `UNIVERSAL_RESIZABLE_BY_DEFAULT`（`357141415`），保持平板横屏全屏且不影响其他应用。
- **脚本与细节收口**：合并重复 `anti_fraud_file.xml` 配置块；修复 `usb-mtp-adb.sh` / `mtp-guard.sh` 时间戳顺序与算术笔误；`netpolicy` 补充 `com.android.notes`；自动迁移旧版 `tb710_pen.conf` 的 `PEN_WAKEUP=1 -> 0`。

## v2.3.2（修复杜比全景声真生效）- 2026-11-24
- **修复杜比全景声在音乐/视频通道未生效的问题**：在 `/vendor/etc/audio/sku_pineapple/audio_effects.xml` 的 `<stream type="music">` 后处理链加入 `<apply effect="dap"/>`，使 B 站、音乐 App 的外放（`deep_buffer`）与蓝牙耳机音频全部实时进入原生 `libswdap.so` 处理引擎，切换模式与均衡器 2ms 内实时生效。

## v2.3.1（重要热修）- 2026-11-24
- **修复在线更新后子脚本丢失可执行权限（P0）**：恢复 `sm8650q_sched.sh`、磁吸皮套守护、MTP 守护与 `patch_ld.sh` 正常执行，并在 ZIP 元数据、`customize.sh` 与调用端做三层 `0755` 加固。
- **修复重启锁屏 FBE 解锁前竞态（P0）**：将杜比全景声自启、`netpolicy` 通信共享防偷跑云同步、反诈 CE 配置与 HttpDNS 缓存清理统一改为等待用户解锁后自动触发。

## v2.3（内置 LSPosed v3.3 + 原生杜比全景声 v1.1）- 2026-11-24
- 新增原生杜比全景声控制 App（含控制中心快捷磁贴），直接驱动本机联想原装 `libswdap.so` 与 69 项四扬声器调音参数，零干扰 LHDC V5。

## v2.2（内置 LSPosed v3.3）- 2026-11-24
- 新增 SukiSU/KSU 国内直连在线更新与一体打包、修复 Deep Doze 深度打盹 = 0 待机耗电、解锁 OriginOS 7 高级材质/视觉质感、修复通信共享下后台偷跑云同步。

## v2.1（配合 LSPosed v3.2）- 2026-11-23
- 修复蓝牙 LHDC V5 掉扬声器 + AAC 静音、手写笔真 120Hz + Pro 笔 8192 级压感、亮屏 40W 快充温控、应用信息解除受限设置、开发者选项 3 处条件性闪退。
