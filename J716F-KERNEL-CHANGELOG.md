# J716F（Lenovo TB-J716F）4.19.325 内核源码修改日志

- 仓库：`Breast-dressing/sm8250`
- 生产分支：`4.19.325-5.15bpf`
- 内核版本：Linux **4.19.325**，`LOCALVERSION=-perf`，`kernelrelease=4.19.325-perf+`
- 清理后源码提交：`1f28a3d6c1c5584fc1d8fdecf1231d4b2995c896`（本日志文件作为后续文档提交加入仓库）
- 构建工具链：Linaro GCC 7.5（GitHub Actions）
- 设备：SM8250 / Lenovo TB-J716F (J716F)
- 设备结果：用户已确认刷入最终 4.19.325 + EROFS LZ4 修复内核后正常进入系统。

---

## 1. 亮度、触摸、USB、I2C 修复

### 1.1 亮度

最终保留在源码里的修复（中间用于排查的追踪代码已在第 5 节移除）：

- **UI 亮度映射与下限**：`sde_backlight_device_update_status()` 将用户空间 0..`brightness_max_level` 映射到面板 `bl_max_level`，使用 `mult_frac()` 四舍五入，避免滑块低端出现亮度跳变/断档；非零请求最低钳到 1。
  - 相关提交：`6f2f701bd3`（亮度服务范围映射到面板范围）、`17e38ecc46`（保留 255 缩放并给最暗档设下限）。
- **面板驱动内部缩放**：`dsi_display_bl_write()` 继续应用设备树的两个缩放系数 `bl_scale`（`MAX_BL_SCALE_LEVEL`）和 `bl_scale_sv`（`MAX_SV_BL_SCALE_LEVEL`），再调用 `dsi_panel_set_backlight()`。
- **DBV 写入格式**：DCS backlight（0x51）路径先处理 `bl_inverted_dbv` 的字节交换，再以**高字节在前**写入两个 DBV 字节；0xC2 子类型按对应通道格式组装。演化提交：`ac7c9f207f`（回退额外改写 0x53，0x51 按面板速率发送）；`33ec238d55`（后续改为 DBV 高字节先发并去掉 40ms 节流）。
- **不读回、行内写**：去掉 DCS 读回探测和独立的背光写回路径，最终 0x51/0xC2 在提交路径内直接写。相关提交：`7efd1ef383`、`1120e11ef9`、`b204f2f15d`。
- **0x53 保持 on 序列值**：最终代码不额外改写 0x53；注释明确该面板上 0x53 的 bit3 同时影响 DBV 映射，不能当作普通“平滑调光开关”反复写；保留 on 序列设置的 `0x28`。
- **点亮瞬间亮度**：`sde_backlight_device_update_status()` 保存 `bl_target_level`；`dsi_panel_override_on_brightness()` 在面板 on 命令序列中把 0x51 的 DBV 替换为目标亮度，避免 on 序列先发最大亮度、再被 bridge enable 覆盖的闪亮问题。相关提交：`b98debf71f`（display: apply target brightness before display）。

### 1.2 触摸（Goodix Phoenix）

- **Phoenix 识别与恢复**：`gt738x` compatible 重新按 Phoenix 识别（`e72dbc70f5`）；使用驱动自带出厂配置启动，不再强制下载配置（`1c1e1acb51`）；支持 Phoenix 的 event/command 协议（`82a42968c2`）、配置组映射和版本块单次读取（`dadf141e2e`）。
- **I2C 传输基础**：Phoenix 寄存器地址使用 **16 位**（`60c010d9fd`）；`goodix_brl_i2c.c`/`goodix_brl_spi.c` 两条总线都可用（见 1.4）。
- **供电**：vdd/vddio 上电时序；`goodix,avdd-en-gpio` 改为可选，`set_voltage()` 失败不再当成致命错误（`2594b02a91`、`a94ba21796`）。
- **Phoenix 事件处理**：每次中断后对 Phoenix event block 应答（`85127980fa`）；控制器请求时重新读取配置（`7d42546b07`）；slot id 取高 nibble（`2f99ebcf8b`）。
- **触点 ID 到输入 slot 的转换**：Phoenix 的 raw contact id 会持续递增（不是 slot 下标）；维护 raw id → slot 映射，按最低空闲 slot 分配，抬起或控制器不再上报时释放，避免第 11 次触点后整个触摸面板被判无效而“变聋”（`7856494036`）。
- **双面板/旋转**：第三方 ROM 下强制双面板触摸轴映射（`84b0e370d8`）；防止系统旋转 IDC 二次旋转的 `8a50f335f6` 已由 `cb79bc04f0` 回退，最终保留 `84b0e370d8`。
- **移除排查用遥测**：Phoenix 统计计数、5 秒 heartbeat、逐帧 dump 已删除（`183a726389`）；保留配置请求和 read/checksum 失败的 debug 级输出。

### 1.3 USB

- `777041a502`（USB pogo / boost / P11 Pro 键盘）：
  - `qpnp-smb5` 解析 `qcom,boost_en`、`qcom,typec_det`、`qcom,pogo_det`，导出 `boost_en`，申请 pogo/typec GPIO 中断并真正控制 OTG boost GPIO；
  - `smb5-lib` 增加 Lenovo pogo 检测、pogo IRQ 处理，修复 `usb_plugin_work` 的 `container_of` 错误；
  - `i2c-hid` 支持 Lenovo P11 Pro 键盘（17EF:610B），保留 P12 fallback；选择 MCU pinctrl，并在 MCU 报告连接前断开 HID input，避免 pogo I2C 总线上误报键盘。
- `e74d5e064d`（USB host 数据通路 / DRP 角色）：
  - `policy_engine`: 去掉 `start_usb_host()` 对 Lenovo `otg_state` 的门控，确保 OTG 外设能真正走 DWC3 host；否则 VBUS 能供电但数据通路不启动。
  - `dwc3-msm`: VBUS notifier 不再强行把 `id_state` 设为 `FLOAT`，避免热插拔后破坏 host/device 角色（沿用 J716F stock 的 USB_HOST notifier 管理）。

### 1.4 I2C

- **Goodix 总线注册**：`dadf141e2e` 改为注册所有已编译进内核的总线驱动；I2C 与 SPI 不再互斥，修复 Phoenix 通过 I2C probe 不上的问题。涉及 `goodix_ts_core.c`、`goodix_brl_i2c.c`、`goodix_brl_spi.c`。
- **Phoenix I2C 协议**：16 位寄存器地址（`60c010d9fd`）、I2C 读写和 event/cmd 协议（`82a42968c2`）、配置组映射（`dadf141e2e`）；错误唤醒和 probe 失败的根因修复（`e72dbc70f5`）。
- **I2C HID**：P11 Pro 键盘的 pogo I2C 键盘支持与 MCU pinctrl/连接状态处理在 `i2c-hid` 中实现（`777041a502`）。
- 说明：本次没有改动通用 I2C 控制器总线驱动（`drivers/i2c`）；I2C 相关修复集中在 Goodix I2C 传输和 `i2c-hid`。

---

## 2. 合并 4.19.325 内核源码

### 2.1 合并到哪个版本、来自哪里

- 目标版本：**Linux 4.19.325**，`Makefile` 的 `VERSION=4`、`PATCHLEVEL=19`、`SUBLEVEL=325`。
- Google 基线：Android 通用内核分支 **`deprecated/android-4.19-stable`**，纯 Google 4.19.325 提交 **`a8bf86a0e0fa`**（`Makefile` 4.19.325）。
- 起点：导入的 J716F 联想/QCOM 厂商树为 **4.19.170**（GCC 4.9 控制构建 `68a564b894`），随后按 Google Android common kernel 的 stable 版本逐级合并到 4.19.325。
- 最终 4.19.325 合并提交：`f3998f705fb8a09b131f786efd9621089997d830`（Stage 8，2026-12-17）；父提交 `144af695a89618a846b25f979171213a94dff9fd`。
- 目的：保留 J716F/QCOM 厂商驱动（techpack、display、audio、DSP、KGSL、goodix 等），同时获得 4.19.325 的稳定修复；没有把厂商树替换成纯 Google 内核。

### 2.2 分级合并记录

| 阶段 | 目标版本 | 提交 | 说明 |
|---|---|---|---|
| 控制构建 | 4.19.170 | `68a564b894` | 以 GCC 4.9 确认 4.19.170 基线可编译 |
| Stage 1 | 4.19.180 | `018677b36c` | Google 4.19.180，GCC 4.9 |
| Stage 2 | 4.19.200 | `25793e4d11` | Google 4.19.200，GCC 4.9 |
| Stage 3 | 4.19.220 | `ee5984fa3b` | 含合并冲突修正，切换 GCC 7.5 |
| Stage 4 | 4.19.240 | `db1c00d830` | Google 4.19.240 |
| Stage 5 | 4.19.260 | `26574984ef` | Google 4.19.260 |
| Stage 6 | 4.19.280 | `5c21835dd2` | Google 4.19.280 |
| Stage 7 | 4.19.300 | `4a1ff8c9d7` | Google 4.19.300 |
| Stage 8 | 4.19.325 | `f3998f705f` | Google 4.19.325，最终目标 |

### 2.3 合并后的编译/版本修正

- `27f67318ed`、`38666c651a`、`67ed1536e5`：4.19.325 在 GCC 7.5 下的编译和模块构建修正。
- `dadf141e2e` 恢复 `LOCALVERSION=-perf`：此前丢失后内核报告 `4.19.157+`，与厂商 `/vendor/lib/modules`（`4.19.157-perf+`）vermagic 不一致，`check_modinfo()` 拒绝全部 vendor 模块。最终 `kernelrelease=4.19.325-perf+`。
- clean LZ4-fix 内核（CI run 53107696025，用户已刷入的版本）与旧 erofs66 基线对比：`Module.symvers` 12,674 个导出符号，**0 个新增/删除/CRC 变化**；`module_layout` 相同，保持 vendor 模块 ABI。
- 清理提交会删除本次调试专用的导出符号（如 `dsi_bl_log`），因此清理后 `Module.symvers` 会少这些调试符号；其他正式导出符号的源码未改动。

---

## 3. 回移 5.15 BPF

### 3.1 来源与批次

来源不是直接搬 Linux 5.15，而是 **Mi8937/msm-4.19 的 `5.15-bpf` 回移系列**，按批次合入 J716F 4.19.325：

- 主批次：`7236e11e..9320713f`，**1428 个提交**（之前已合入）。
- 中间/前置批次：`9320713f..81b6351d`，**825 个回移/前置提交、2012 个关联文件**。
- 最终 May 批次：`81b6351d..175d5237`，**46 个文件**重新叠加。
- 对应 2025-09、2025-10、2025-12、2026-02、2026-05 的 BPF 批次均已覆盖。
- J716F 侧关键提交：`cf71fea85`（初始 BPF 移植）、`37bf31d9e`、`2d09f9bfc`、`01eb8198b`、`6a8800b24`、`230507e4e`、`baf015774`、`5daf88d1b`、`a7feeb4dc`、`2b45fab1d`、`c6512b896`、`334b3439a`、`f5a2616c0`。

### 3.2 覆盖的子系统

- **BPF 核心与工具链**：eBPF verifier/JIT、BPF syscall/BPF LSM/BPF_PRELOAD/cgroup BPF/sockmap、BTF 相关依赖、`bpf_jit_alloc_exec`/`bpf_jit_free_exec`、`cant_migrate` 兼容与 arm64 BPF JIT CFI。
- **文件系统/挂载**：VFS `fs_context`/`fs_parser` 新挂载基础层、LSM/lockdown、fuse/virtiofs/fuse-bpf、sdcardfs、ext4 xattr 依赖、close_range/epoll。
- **内存/调度/同步**：mmap locking、mmu_notifier、memory/GUP/remap 相关前提、lockdep 兼容桩、OOM tracepoint、ION compat。
- **网络**：netlink、IPv6/VLAN、TCP/UDP、sockmap 及相关 BPF 网络批次；`usbnet EVENT_LINK_CARRIER_ON`、SCTP 修改。
- **架构/基础 helper**：arm64 atomics/kbuild、`read_pnet_rcu`、`hlist_nulls_replace_init_rcu`、`perf_paranoid_any`、PIDFD/BTF 依赖、VFS `file_modified`/`iocb_to_rw_flags` 等。
- **J716F 适配**：保留 SPF（Speculative Page Fault）、arm64 BPF JIT CFI、KGSL/ADSPRPC；移除不适用于 J716F 的 Mi8937 Kconfig 引用、`thaw_fingerprintd` 调用和孤立 `techpack/data` 导入。

### 3.3 关键配置

启用：
`CONFIG_BPF`、`CONFIG_BPF_SYSCALL`、`CONFIG_BPF_JIT_ALWAYS_ON`、`CONFIG_BPF_LSM`、`CONFIG_BPF_PRELOAD`、`CONFIG_CGROUP_BPF`、`CONFIG_NET_SOCK_MSG`、`CONFIG_ANDROID_VENDOR_HOOKS=y`；
`CONFIG_LSM="lockdown,yama,loadpin,safesetid,integrity,selinux,smack,tomoyo,apparmor,bpf"`；
`CONFIG_JUMP_LABEL=y`、`CONFIG_ARM64_USE_LSE_ATOMICS=y`、`CONFIG_ARM64_LSE_ATOMICS=y`、`CONFIG_USERFAULTFD=y`、`CONFIG_UNICODE=y`、`CONFIG_XDP_SOCKETS=y`、`CONFIG_SPECULATIVE_PAGE_FAULT=y`、`CONFIG_FUSE_FS=y`、`CONFIG_SDCARD_FS=y`。
`FUSE_BPF` 代码与 Kconfig 已合入，但默认配置不启用（与 `SDCARD_FS` 互斥）。

---

## 4. 添加 EROFS 支持（Linux 6.6.164 回填）

### 4.1 驱动来源与替换

- 旧实现 `drivers/staging/erofs`（旧 4.19 staging 风格）无法挂载当前 Android EROFS 镜像，已完全删除。
- 新实现来源：`giacuong2345/android_kernel_xiaomi_hyperos3`，提交 **`3e75f0281ebacd11dcd8ee029145a4b0e3e5781e`** 的 `fs/erofs`、`lib/xz`、XArray，其 EROFS 回填自 **Linux 6.6.164**。
- 在当前生产分支对应提交：`bb2cdd954ead00a8b540e62a266fc6a7a715fb42`（`fs: replace EROFS with Linux 6.6.164 backport`）。

### 4.2 具体回填内容

- `fs/erofs`：
  - chunked files、device table、压缩 `head2`、`ztailpacking`；
  - fragments/dedupe、xattr prefix/filter；
  - MicroLZMA、zlib DEFLATE 压缩；
  - per-CPU decompression workers；
  - 适配 4.19 的 page-private/scheduler helper；
  - 用 4.19 kobject `default_attrs` API 实现 EROFS sysfs，补齐 `fs_ftype_to_dtype`。
- 基础库：
  - 回填 MicroLZMA `lib/xz` 支持；
  - 回填新版 **XArray**，并给 XArray 独立 node cache，不改动 4.19 原有 radix-tree/IDR 实现；
  - 保留 4.19 现有页私有与调度辅助函数。
- 配置：`CONFIG_EROFS_FS`，并启用 xattrs、POSIX ACL、SELinux label、ZIP、LZMA、DEFLATE、per-CPU workers 等对应选项（`CONFIG_EROFS_FS_XATTR`、`POSIX_ACL`、`SECURITY`、`ZIP`、`ZIP_LZMA`、`ZIP_DEFLATE`、`PCPU_KTHREAD` 等）。

### 4.3 必须的 LZ4 partial-decode 修复

- 生产提交：`5255371d48ee8dec8a363a2ccc33e8120de86d8e`，父提交 `bb2cdd954`。
- 问题：EROFS 6.6 的压缩读取使用 `LZ4_decompress_safe_partial()` 的 partial-decode 语义；4.19 旧 `lib/lz4` 在压缩块 literals 超出请求输出范围时返回 `-1`，触发：
  `z_erofs_lz4_decompress_mem: failed to decompress -1`；
  导致 `system/bin/init`、`apexd`、`framework/framework.jar` 读取/哈希失败，系统无法继续启动。
- 修复：回填 Linux **6.18** 的 `lib/lz4/lz4_decompress.c`、`lib/lz4/lz4defs.h`；保留 4.19 原 `include/linux/lz4.h`、LZ4 压缩器和 HC 实现；在 `lz4defs.h` 加 `LZ4_DISTANCE_MAX 65535` 兼容定义，include 切到 `<asm/unaligned.h>`。
- 验证：
  - QEMU 旧 LZ4：`init`、`apexd`、`framework.jar` 三个文件 HASH_FAIL 并出现 decompress 错误；
  - QEMU 修复后：三个文件 HASH_OK，`DECOMPRESS_ERROR_COUNT=0`，五个补齐到原分区大小的 EROFS 镜像全部挂载且关键文件哈希正确；
  - 刷入设备后用户确认正常进入系统。
- 镜像配套（非内核源码）：五个 EROFS 镜像已用零填充到原 ext4 分区大小；vendor fstab 关闭 AVB；没有原始 AVB 私钥，不能为 EROFS 重新生成原 AVB 签名，继续用 flags=0x3 `vbmeta` + no-AVB fstab。

---

## 5. 调试内容与调试 CI/分支清理

### 5.1 已移除的调试源码

亮度排查期间添加的所有 bring-up trace 均已删除：

- `techpack/display/msm/dsi/dsi_panel.c`：
  - 删除 1024×192 的 `dsi_bl_log` 内存 ring、`/proc/bl_log`、`/proc/sys/kernel/bl_log`、`/data/local/tmp/bl.log` 文件写入和 `dsi_bl_log_init()`；
  - 删除 checksum/transfer/panel on/off/clk/backlight 等调用点；
  - 删除调试专用 include（ktime/fs/file/version/proc_fs/uaccess/sysctl）。
- `techpack/display/msm/dsi/dsi_panel.h`：删除 `dsi_bl_log*` 声明。
- `techpack/display/msm/dsi/dsi_display.c`：
  - 删除 /proc/bl_log 初始化；
  - 删除 `dsi_bl_log` 调用；
  - 删除 XFER 慢传输计时 trace（`t0`/`ktime_get`）；
  - 删除一次性 bl_scale 调试日志。
- `techpack/display/msm/dsi/dsi_clk_manager.c`：删除时钟 trace 调用。
- `techpack/display/msm/sde/sde_connector.c`：
  - 删除 `bl_log_show`、`DEVICE_ATTR_RO(bl_log)`、`device_create_file(..., &dev_attr_bl_log)` 和两处 dsi_bl_log 调用。
- `fs/proc/version.c`：恢复 4.19 原本的 `/proc/version` 实现，不再挂载 BLDBG 弱符号钩子。
- 调试用的 `/proc/dsi_bl`、`/proc/version` 追踪和 0x53/0x51 过程中的 debug-only 路径均不再保留；功能亮度修复仍保留。
- 触摸 Phoenix 排查的 telemetry/heartbeat/frame dump 已在 `183a726389` 删除。

### 5.2 调试 CI 与分支

- 删除 workflow：
  - `.github/workflows/build-7.4-rc2.yml`（7.4-rc2 主线测试内核，不属于 4.19 生产内核）；
  - `.github/workflows/j716f-4.19.325-logs.yml`（log fixes 调试构建与 release 日志）。
- 删除调试分支：
  - `debug/j716f-4.19-fbcon-console`
  - `debug/j716f-4.19-erofs-qemu`
  - `debug/j716f-4.19-erofs-lz4fix`
  - `debug/j716f-4.19-erofs-lz4fix-clean`
- 保留仍在使用的功能 CI（audio / USB keyboard / modules / 4.19 merge）；本次 bring-up 添加的追踪代码与专用调试 CI/分支已全部清除。

### 5.3 清理提交与验证

- 清理提交：`1f28a3d6c1c5584fc1d8fdecf1231d4b2995c896`（`cleanup: remove bring-up tracing and debug CI`）。
- LZ4 修复是清理提交的父提交：`5255371d48ee8dec8a363a2ccc33e8120de86d8e`。
- 清理后 GitHub Actions（run `53112305058`）：**成功**；产物为 `Image`、`kernel.config`、`System.map`、`Module.symvers`、`kernelrelease`、`revision` 等。
- 清理后源码不再包含 `dsi_bl_log`、`scale_logged`、`BLDBG` 或对应 `/proc`/sysfs 节点。

---

## 6. 验证记录

| 检查 | 结果 |
|---|---|
| Linux 版本 | 4.19.325，`kernelrelease=4.19.325-perf+` |
| GCC | Linaro GCC 7.5（GitHub Actions） |
| QEMU 旧 LZ4 | `init`/`apexd`/`framework.jar` HASH_FAIL，出现 decompress 错误 |
| QEMU LZ4 修复 | 三个关键文件 HASH_OK，`DECOMPRESS_ERROR_COUNT=0` |
| QEMU 五个 padded EROFS 镜像 | 全部挂载，关键文件哈希正确；vendor fstab `erofs_count=5`、`avb_count=0` |
| 清理前 clean 内核 Module.symvers | 12,674 个导出符号，相比旧 erofs66 基线 0 个新增/删除/CRC 变化；清理后仅移除调试专用导出符号 |
| 清理后编译 | 成功（GitHub Actions run [53112305058](https://github.com/Breast-dressing/sm8250/actions/runs/53112305058)） |
| 设备启动 | 用户刷入后确认正常进入系统 |

---

## 7. 关键提交索引

| 修改 | 提交 |
|---|---|
| EROFS 6.6.164 回填 | `bb2cdd954ead00a8b540e62a266fc6a7a715fb42` |
| EROFS LZ4 partial-decode 修复 | `5255371d48ee8dec8a363a2ccc33e8120de86d8e` |
| 调试源码/CI 清理 | `1f28a3d6c1c5584fc1d8fdecf1231d4b2995c896` |
| 4.19.325 合并 | `f3998f705fb8a09b131f786efd9621089997d830` |
| 5.15-bpf 初始移植 | `cf71fea85` |
| 亮度目标亮度/on 序列 | `b98debf71f` |
| USB pogo/键盘 | `777041a502` |
| USB host 数据通路/DRP | `e74d5e064d` |
| Goodix I2C/SPI 总线注册 | `dadf141e2e` |
| Goodix 双面板轴映射 | `84b0e370d8` |
| Goodix 遥测移除 | `183a726389` |

> 注：部分早期提交是调试/实验过程，随后被回退或被新提交覆盖；本日志按最终源码效果记录，保留真实提交号以便追溯。
