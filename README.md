# Haydn Kernel for Droidspaces (GitHub Actions Build)

Xiaomi Redmi K40 Pro (haydn, M2012K11C) 专用内核，开启 Droidspaces 所需的命名空间和文件系统支持，通过 GitHub Actions 云端编译。

## ✅ 当前状态（已验证）

编译已成功并在真机验证：

- **GitHub Actions**：Run #45 编译成功（commit `128b76f`，源码 `7ede20c8692e`，与设备 `uname -a` 一致）
- **临时启动**：`fastboot boot test-final-run45.img` 正常进入系统，无 bootloop
- **Droidspaces v7.1.0 Check Requirements**：**全部 REQUIRED 功能 [✓]**
  - Root privileges、Linux version、PID namespace、Mount namespace、UTS namespace、IPC namespace、pivot_root、/proc、/sys、Seccomp —— 全部通过
  - devtmpfs（推荐项）亦已开启

可选项（非必需）保持关闭：Macvlan、IPv6 NAT、CPU limit（CFS_BANDWIDTH）、Process limit（CGROUP_PIDS）。其中 CFS_BANDWIDTH / CGROUP_PIDS 会破坏 kABI 导致 vendor 模块拒载 → bootloop，已在配置片段中明确禁用。

### v7.6.0 跟进（本次改动）

[Droidspaces-OSS v7.6.0](https://github.com/ravindu644/Droidspaces-OSS/releases/tag/v7.6.0) 引入非特权容器（user namespace）与 owner-mapped bind mounts，本内核已在 `configs/haydn-droidspaces.fragment` 补齐依赖：

| 配置 | 作用 |
|------|------|
| `CONFIG_USER_NS=y` | 非特权容器的硬性前提（stock 为关闭，此前未补）。5.4 上不改变 `struct cred`/`nsproxy` 布局，非 kABI 破坏项 |
| `CONFIG_TMPFS_XATTR=y`、`CONFIG_TMPFS_POSIX_ACL=y` | owner-mapped bind mounts 的 ACL 路径在 tmpfs 上可用；ext4/f2fs 的 POSIX ACL stock 已开启 |

v7.6.0 其他要点：安装 rootfs 改为 jail 中解包且不执行（安全修复 GHSA-824j-738g-pfpx）；一批非特权容器加固（seccomp filter 强制、:ro bind 全树只读等）。升级 Droidspaces 后需重启一次，且 `pactl load-module` 在容器内已被禁用。

### 真机验证结果（v7.6.0，run 50059765432 内核）

Droidspaces v7.6.0 **Check Requirements 全部 MUST HAVE [✓]**，其中 **Sandboxing (user namespaces) [✓]** —— `CONFIG_USER_NS=y` 生效，非特权容器可用。

其余 [✗] 项均为预期内：

| 检查项 | 原因 | 处置 |
|--------|------|------|
| Owner-mapped bind mounts | 检查器要求内核原生 idmapped mounts（5.12+，ext4 需 `FS_ALLOW_IDMAP`），haydn 为 5.4 GKI 无此特性；backport 需动 fs 核心代码，kABI 风险过高 | 走 v7.6.0 官方 fallback：BusyBox idshift + ACL（已开 `TMPFS_XATTR`/`TMPFS_POSIX_ACL`）。bind `:owner` 在 5.4 上属内核代差限制，非配置问题 |
| Macvlan support | 可选功能未启用 | 需 `--net=macvlan` 时才用 |
| IPv6 NAT support | 可选功能未启用 | `--net=nat` 容器为 IPv4 |
| CPU limit / Process limit | `CFS_BANDWIDTH`/`CGROUP_PIDS` 破坏 kABI → bootloop，刻意关闭 | `--cpus`/`--pids-limit` 被跳过，无碍 |

### LineageOS 24.0（Android 17）支持

- workflow 已参数化（`kernel_branch` / `stock_config`），默认构建 **lineage-24.0** 分支；
- `configs/stock-24.0.config` 从 24.0 stock boot 的 IKCONFIG 提取（与 23.2 差异：clang 22 记录值 + 新增 NET_SCH_MULTIQ/TBF/NETEM、CLS_U32_MARK、NET_EMATCH_* 等）；
- 24.0 原生内核已真机验证：v7.6.0 Check Requirements 全部 MUST HAVE ✓ + Sandboxing (user namespaces) ✓，[✗] 项与 23.2 一致（见上表）。

> **⚠️ 内核与 ROM 版本必须对应**：lineage-23.2 内核刷在 24.0 ROM 上会卡死（vendor 模块 CRC 不匹配），反之亦然。刷入前确认 ROM 版本，选择对应分支的构建产物。

## 本地准备测试 boot.img

编译产物只有 `Image` 和 AnyKernel3 zip，`fastboot boot` 测试需要带 Magisk ramdisk 的完整 boot.img。本地打包流程（已在 run 50059765432 验证）：

1. **下载编译产物**（gh 已认证时）：

   ```bash
   gh run download <run_id> -R qq481096767/haydn-droidspaces-kernel
   ```

2. **准备 Magisk ramdisk 来源**：`magisk_patched-*.img`（手机上 Magisk 修补当前 boot 后拉回本地的文件，包含 root ramdisk）。

3. **重打包**：boot 是 header v3（布局为 header + kernel + ramdisk），直接用 Python 二进制替换内核并修正 `kernel_size` 字段，Magisk ramdisk 原样保留（root 不丢）。脚本见仓库内说明或按以下逻辑：解析原 boot 头部取 `kernel_size`/`ramdisk_size`（偏移 8/12，小端 uint32），ramdisk 起始 = 4096 + kernel_size 按 4096 对齐，输出 = 补丁后 header（仅改 kernel_size）+ 新 Image（按 4096 补零）+ 原样 ramdisk。

   > **坑：Magisk 的 `libmagiskboot.so` 是 bionic 二进制**，在 glibc Linux 主机上直接运行报 exit 127/信号终止，无法用 `magiskboot unpack/repack`；Debian 源的 `android-tools-mkbootimg` 也无安装候选。二进制拼接是本机已验证的替代方案。

4. **测试**：`fastboot boot test-userns-<run_id>.img` 临时启动（不写分区），确认无误后再刷 `boot_b`，A 槽保留可用镜像。

## 支持机型

本项目基于 LineageOS haydn 内核源码 (`android_kernel_xiaomi_sm8350`, `lineage-23.2`)，该源码同时服务于以下机型（共享同一内核代码库）：

| 机型 | 代号 | 型号 | 备注 |
|------|------|------|------|
| Redmi K40 Pro | haydn (variant2) | M2012K11C | 本项目主测机型 |
| Mi 11i（国际版） | haydn (variant1) | M2011K10G | 同内核源码，内核配置可通用 |

> Mi 11i 与 Redmi K40 Pro 共享 `android_kernel_xiaomi_sm8350` 内核源码，本项目编出的内核 Image 在两款机型上配置相同。但 dtbo 分区和部分分区布局可能存在差异，Mi 11i 用户刷入前请务必先用 `fastboot boot` 临时验证，确认无误后再正式刷入。

## 背景

Droidspaces 检查在 stock LineageOS 内核中缺少两项 **MUST HAVE** 功能：

- [✗] PID namespace (`CONFIG_PID_NS`)
- [✗] IPC namespace (`CONFIG_IPC_NS`)

此外还缺少推荐项 `CONFIG_DEVTMPFS`（硬件访问模式）。

本项目在 LineageOS 官方 haydn 内核 (`android_kernel_xiaomi_sm8350`, `lineage-23.2`, Linux 5.4 GKI) 基础上，开启上述选项并通过 GitHub Actions 编译产出 uncompressed `Image`（5.4 kernel 无 `Image.gz-dtb` 规则，dtbo 走分离分区）和 AnyKernel3 可刷 zip，供你本地打包 `boot.img` 刷入。

## ⚠️ 重要风险提示

1. **Redmi K40 Pro ≠ Redmi K40 Pro+**：不要使用任何号称 "Pro+" 的预编译内核或 boot.img，硬件不同（主摄、快充、部分驱动），刷入可能导致相机失效、充电异常或无法开机。
2. **GKI bootloop**：haydn 内核是 **5.4 GKI**，直接在 defconfig 开启 `CONFIG_PID_NS` / `CONFIG_IPC_NS` / `CONFIG_SYSVIPC` **会导致 vendor 模块 ABI 不匹配，引发 bootloop**。本项目已在编译前自动打 kABI 补丁，请务必保留 `patches/gki/` 中的补丁文件。
3. **Root 要求**：Droidspaces 必须有 root。刷入内核后，请确保你的系统已 root（Magisk / KernelSU / APatch / LineageOS `WITH_SU=true`），并授予 Droidspaces root 权限。
4. **A/B 分区设备**：haydn 是 A/B 分区设备，测试建议先用 `fastboot boot boot.img` 临时启动验证，确认无误后再 `fastboot flash boot` 或 `fastboot flash boot_b` 正式刷入。
5. **dtbo 保持原样**：haydn 使用 `BOARD_KERNEL_SEPARATED_DTBO=true`，dtbo 是独立分区。本项目改动仅为内核配置、不修改 DTS，stock dtbo 依然有效，**请勿重刷 dtbo**。
6. **工具链约束**：GKI 内核必须用 Android clang（LTO+CFI+SCS）编译，否则 vendor 模块（带 CFI+SCS）加载时内核崩溃 → black screen/bootloop。本项目使用 Neutron Clang 06092026（clang 24）+ `LLVM=1 LLVM_IAS=1`，与成功参考项目 quilluna 完全一致。

```
haydn-droidspaces-kernel/
├── .github/workflows/build-haydn.yml   # GitHub Actions 编译流程（手动 workflow_dispatch 触发，推送不自动编译）
├── configs/haydn-droidspaces.fragment   # Droidspaces 所需内核配置片段（MUST HAVE 覆盖项）
├── configs/haydn-stock.config           # 从 stock boot.img IKCONFIG 提取的完整基准配置（含 LTO/CFI/SCS=y 用户值）
├── configs/anykernel.haydn.sh           # AnyKernel3 脚本（AK3 模板格式，仅刷 boot，不触碰 dtbo）
├── patches/gki/                         # GKI kABI 补丁（必须，防止 bootloop）
│   ├── 001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch
│   └── 002.5.10_or_lower_use_android_abi_padding_for_posix_mqueue.patch
├── scripts/apply_gki_kabi.py            # kABI 补丁应用脚本（官方 1_2_3 槽位，haydn 已占用 6/7/8）
└── README.md
```

## 必须手动添加的文件（kABI 补丁）

已包含真实补丁，无需额外下载。`patches/gki/` 目录下的两个文件已从 Droidspaces-OSS 官方仓库下载并替换占位内容。

## 使用方法

### 1. 推送到 GitHub

在 GitHub 上创建一个新仓库（公开或私有均可），将本文件夹的全部内容推送上去：

```bash
cd /root/haydn-droidspaces-kernel
git init
git add .
git commit -m "feat: haydn droidspaces kernel build with GKI kABI patches"
git remote add origin https://github.com/<你的用户名>/haydn-droidspaces-kernel.git
git push -u origin main
```

推送后 **不会自动编译**。编译需手动在 **Actions → Build Haydn Kernel for Droidspaces → Run workflow** 触发。

### 2. 下载产物

编译完成后，进入 **Actions → 最近一次运行 → Artifacts**，下载 `haydn-kernel-droidspaces`，得到：

- `Image` — 内核镜像（未压缩 ARM64 Image，5.4 GKI 内核无 `Image.gz-dtb` 规则，dtbo 走分离分区）
- `haydn-droidspaces-kernel.zip` — AnyKernel3 可刷 zip（仅刷 boot 分区，不触碰 dtbo）

### 3. 本地打包 boot.img 并刷入

在你的 Linux 主机上，安装工具：

```bash
sudo apt-get install android-tools-fastboot android-tools-adb mkbootimg
```

备份当前 boot 分区（A/B 设备建议备份 boot_a 和 boot_b）：

```bash
# 设备进入 fastboot 模式
adb reboot bootloader

# 从设备提取当前 boot 做备份
su -c "dd if=/dev/block/by-name/boot_b of=/sdcard/boot_b-backup.img"
adb pull /sdcard/boot_b-backup.img ./boot_b-backup.img
```

打包新 boot.img（使用新 Image + 原 Magisk ramdisk，原 magiskboot 可在手机 /data/adb/magisk/ 找到）：

```bash
# 手机 root shell 里：解包当前 boot
/data/adb/magisk/magiskboot unpack /sdcard/boot_b-backup.img
# 替换 kernel（把 Image 推到手机 /sdcard/ 后）
cp /sdcard/Image kernel
# 重打包（Magisk ramdisk 原样保留，root 不丢）
/data/adb/magisk/magiskboot repack /sdcard/boot_b-backup.img
# 拉回电脑并临时启动测试
adb pull /sdcard/new-boot.img
fastboot boot new-boot.img
# 确认正常后正式刷入 B 槽（A 槽保留当前可用镜像做备份）
fastboot flash boot_b new-boot.img
```

### 4. 验证 Droidspaces

1. 在设备上安装 Droidspaces APK
2. 授予 root 权限
3. 打开 **设置 → Requirements → Check Requirements**
4. 确认以下项变为 `[✓]`：
   - PID namespace
   - IPC namespace
   - devtmpfs（推荐项）

若任一 REQUIRED 项仍为 `[✗]`，请在设备上执行 `zcat /proc/config.gz | grep PID_NS` 确认是否为 `y`（haydn 无 `/proc/config.gz` 时需从 IKCONFIG 提取）。

## 故障排查

| 现象 | 可能原因 | 解决方案 |
|------|---------|---------|
| 编译失败，找不到 defconfig | 文件名不是 `lahaina-qgki_defconfig` | 查看 Actions 日志中 `Available defconfigs` 输出 |
| 编译 OOM（内存不足） | GitHub Actions 2GB runner | 已添加 8GB swap 步骤 |
| 刷入后 bootloop | 未打 kABI 补丁或补丁不匹配 | 确认 `patches/gki/` 中两个补丁文件存在且为真实内容 |
| 刷入后黑屏/无 logo | **工具链不匹配**：Ubuntu clang 14 或 Neutron clang 带 glibc patch 会静默关闭 LTO/CFI/SCS，vendor 模块加载崩溃 | 必须用 Neutron Clang 06092026 + `LLVM=1 LLVM_IAS=1`，**不加 glibc patch**，config 阶段直接用 `haydn-stock.config` 用户值，不跑 `olddefconfig`（避免 kconfig 探测重置 LTO/CFI/SCS） |
| 刷入后相机/充电异常 | 误用了 Pro+ 的内核或 dtbo | 确认只使用本项目针对 K40 Pro (M2012K11C) 编译的产物 |
| Droidspaces 仍显示 PID_NS/IPC_NS 缺失 | 内核配置未生效 | 在设备上执行 `zcat /proc/config.gz \| grep PID_NS` 确认是否为 `y`（haydn 无 `/proc/config.gz` 时需从 IKCONFIG 提取） |
| boot.img 打包失败 | mkbootimg 版本不支持 `--header_version` | 升级 `android-tools-mkbootimg` 或使用 AOSP 的 mkbootimg |

## 与其他项目的对比改进

| 项目 | 改进点 |
|------|--------|
| `charan-gn/guacamole-droidspaces-kernel` | 使用 LineageOS 预编译 clang 工具链（非系统 GCC/Clang，避免不启动） |
| `onyx-oss/konoha-kernel-gki` | GitHub Actions 创建 8GB swap 防止 OOM |
| `daglaroglou/android_kernel_samsung_a54x` | 使用 `scripts/config` 精确修改内核配置，避免重复/冲突行 |
| 通用 GKI 项目 | 加入 `--header_version 3` 和 haydn 专用内核 cmdline |

## 许可证

内核源码遵循 GPL-2.0，本项目构建脚本和配置片段遵循同等开源精神。
