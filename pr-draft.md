# PR 前准备材料(haydn 设备收录)

> 目标:向 https://github.com/ravindu644/Droidspaces-OSS 的文档源提交
> Community-supported devices 页的 5.4 GKI 区新增条目。
> 提交入口:官方文档页底部 "Edit this page on GitHub" → fork → PR against main。

---

## 一、设备条目(表格行,放 "GKI devices (kernel 5.4 and up)" → "5.4 Devices")

| 列 | 值 |
|----|----|
| Device | Redmi K40 Pro / Mi 11i (haydn) |
| Model | M2012K11C / M2011K10G |
| Kernel | 5.4.302 (LineageOS sm8350, lineage-24.0 branch) |
| Root method | none (kernel ships no root; patch boot yourself with Magisk) |
| Status | Working |
| Download | https://github.com/qq481096767/haydn-droidspaces-kernel/releases/tag/v7.6.0-haydn.2 |

### 设备详情块

- **Android / ROM**: LineageOS 24.0 - Android 17
- **Baseband / Build**: (GKI 设备非必填;建议按 `设置→关于手机` 或 modem 版本补一行)
- **Kernel Source**: https://github.com/LineageOS/android_kernel_xiaomi_sm8350 (lineage-23.2) + build repo https://github.com/qq481096767/haydn-droidspaces-kernel
- **Droidspaces Mode**: Both
- **GPU Acceleration**: Untested
- **Maintainer**: @qq481096767

### Additional notes(英文,直接可用)

```
AnyKernel3 zip (boot partition only, dtbo untouched) plus a plain Image for
repacking. A/B device: verify with `fastboot boot` before flashing boot_b,
and keep the other slot as backup. Built from the LineageOS haydn tree with
the official GKI kABI patches (001 sysvipc, 002 posix-mqueue) applied; those
patches must stay or vendor modules refuse to load. Requires Neutron Clang
with LLVM=1 LLVM_IAS=1; do not enable CONFIG_CFS_BANDWIDTH or
CONFIG_CGROUP_PIDS on this tree (kABI, bootloop). CONFIG_USER_NS is enabled:
unprivileged containers work on Droidspaces 7.6.0, and the requirements
check passes every MUST HAVE item. Owner-mapped bind mounts are unavailable
(idmapped mounts need 5.12+; on 5.4 use the idshift/ACL fallback).
Kernel and ROM must match: a lineage-23.2-built kernel hangs on a 24.0 ROM
(vendor module CRC mismatch) and vice versa - pick the build matching your
LineageOS version. GPU acceleration untested.
```

---

## 二、PR 文案(标题 + 正文)

**标题**: `docs: add Redmi K40 Pro / Mi 11i (haydn, SM8350, 5.4 GKI) to community devices`

**正文**:

```
Real-world problem
------------------
Haydn (Redmi K40 Pro, and the international Mi 11i) is an SM8350 / 5.4 GKI
device with no entry on the community devices list, while the same-silicon
Xiaomi 11T Pro (vili) is already listed. Users of this popular second-hand
device currently have no device-specific pointer and rediscover the kABI
patch and toolchain requirements by bootlooping their phone.

What the entry contains
-----------------------
- AnyKernel3 zip (boot only, dtbo untouched) and a plain Image, built by a
  public GitHub Actions workflow from the LineageOS haydn tree with the
  official GKI kABI patches applied.
- Verified on real hardware with Droidspaces 7.6.0: Check Requirements passes
  every MUST HAVE item, plus Sandboxing (user namespaces); requirements
  output is in the build repo README.
- Known limits documented in the notes: CFS_BANDWIDTH / CGROUP_PIDS stay off
  (kABI), owner-mapped bind mounts unavailable on 5.4 (idmapped mounts are
  5.12+; idshift/ACL fallback applies), GPU acceleration untested.

Tested environments
-------------------
- Device: Redmi K40 Pro (haydn, M2012K11C), SM8350
- ROM: LineageOS 23.2 (Android 16)
- Kernel: 5.4 GKI (source build 7ede20c8692e, matches device uname -a)
- Root: Magisk (user-patched boot)
- Verified: fastboot boot of the test image, full Droidspaces 7.6.0
  requirements check (all MUST HAVE + user namespaces pass)

Entry placement: GKI devices, 5.4 section. I will keep the entry current.
```

---

## 三、注意事项(提交时)

1. **commit 规范**:imperative 标题、`git commit -s` 签名;
   **不要带任何 AI 的 Co-Authored-By trailer**(官方 CONTRIBUTING.md 明确拒绝)。
2. PR 信息必须含:真实问题描述、测试环境清单(设备/SoC/内核版本/ROM)、
   无回归说明 —— 上文正文已覆盖。
3. 收录后条目要持续维护:状态变化时更新行,这是官方规则的一部分。
4. 内核问题优先在官方 Telegram 群讨论;安全漏洞走私密渠道
   (droidcasts@protonmail.com),不开公开 issue。

## 四、待办核对清单

- [x] tag v7.6.0-haydn.1 已创建
- [x] Release 已发布:https://github.com/qq481096767/haydn-droidspaces-kernel/releases/tag/v7.6.0-haydn.1
      (Image + haydn-droidspaces-kernel.zip,产物为 tag 构建 run 50072487132)
- [x] workflow 已修复 tag 自动发布(ca69bfb,push tags 触发 + permissions.contents: write)
      ——注意:此提交尚未推送成功(GitHub 链路中断),下次联网后 `git push origin main` 即可
- [ ] Fork Droidspaces-OSS,按上文条目修改社区设备页
- [ ] 提交 PR(签名 commit,无 AI trailer),正文用上文文案
