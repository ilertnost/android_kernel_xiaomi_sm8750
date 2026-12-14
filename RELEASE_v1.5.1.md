# APEX-Foundry v1.5.1

- Kernel: **6.6.163** — same AOSP `android15-6.6-lts` merge as v1.5
  (6.6.144 -> 6.6.163), taken from
  `ampereforest/android_kernel_qcom_sm8750` commit `63e4023`
  (thanks to **@tarosaiya**).
- Device: Xiaomi 15 (`dada`, SM8750).
- Firmware line: **6.6.118 only**. The 6.6.77 line and unknown boot images are
  refused by the installer.
- Root: KernelSU **v3.3.2** (`fdd2012b`, `KSU_VERSION=32767`), SUSFS
  **`d04eb3a`** (2026-12-08, version string `v2.4.0`). NoMount is in-tree but
  disabled.
- Manager: KernelSU **3.3.2** (`32767`) or newer. The v1.5 nightly `32741`
  predates this kernel and can show a version mismatch.
- Scheduler: **EEVDF by default**, BORE off. BORE stays in the tree and is
  shipped separately as `APEX-Foundry_v1.5.1-bore.zip` with
  `CONFIG_SCHED_BORE=y`.
- WALT: **vendor module, not a kernel build option.** Stock `vendor_boot`
  ships and loads `sched-walt.ko`; `CONFIG_SCHED_WALT` is off in both builds.
- Tuning: **Franco Kernel Manager**. The APEX-Tuner module and its
  `/sys/kernel/apex` hooks are not part of this release.
- Toolchain: clang r614150 (23.0.1), ThinLTO, plain `gki_defconfig`,
  `make Image` (no modules built).
- Build date: 2026-12-14.

## What changed from v1.5

This is a KernelSU/SUSFS refresh, not a kernel-base change.

- **KernelSU v3.3.2 (`32767`).** The vendored driver moves from upstream
  `main` `cfc60f8d` (32736) to `tiann/KernelSU` v3.3.2 (`fdd2012b`, 2767
  commits). It adds the preinit runner that executes module actions before the
  SELinux policy loads, the LSM/syscall hook manager, `execveat` handling for
  Android 17 QPR3, the SELinux hide parsing fixes and the file reference
  balancing for wrapped files.
- **SUSFS `d04eb3a`.** The `gki-android15-6.6` patch set now also covers
  `block/ioprio.c`, `scripts/kallsyms.c` and the SELinux status interface. The
  duplicated SELinux internals stay in `security/selinux/ss/services.c`, and
  the SUSFS type hash now compares the stored `type_value`. The version string
  remains `v2.4.0`; the revision is what changed.
- **Both flavours.** The same refresh is applied to the EEVDF and BORE trees.
  Scheduler defaults, WALT handling, the 6.6.118 installer gate and the rest
  of the v1.5 patchset are unchanged.

## Artifacts

| File | Size | SHA-256 |
|---|---|---|
| `APEX-Foundry_v1.5.1.zip` (EEVDF) | 19 071 286 B | `2f2d46054d45680b4d5104f4f1a39d39e228c251e6439f30c9a4b4f2226840ff` |
| `APEX-Foundry_v1.5.1-bore.zip` (BORE) | 19 076 848 B | `49c8c76de1cdefc950de4dda38584b27ab7c9b8f2bb2d87eb11f4cecfc093cb6` |
| `Image` (EEVDF) | 38 390 272 B | `02f53291ae2b2a8fd9c79ede9057c7d0be2675250738faecabd0c2bdbda92d0a` |
| `Image` (BORE) | 38 455 808 B | `7eb94b5d0069340e0c321f609463f666eef0190b3006b294dc88f98264a7c63d` |

The v1.5 release and the `v1.5` / `v1.5-bore` tags are left untouched.

## Install

1. Boot TWRP and flash `APEX-Foundry_v1.5.1.zip` (or `-bore` if you
   specifically want BORE).
2. The installer reads the kernel currently in the boot image:
   - stock `6.6.118`, `-v1.x-newbase`, `-v1.5` or `-v1.5.1` -> flash;
   - `6.6.77` / `oldbase` -> abort;
   - anything else (including the 6.6.144 OSS-module ROM) -> abort.
3. No modules are flashed; the stock vendor modules are kept.
4. Boot once, install KernelSU manager **3.3.2** (`32767`) or newer, then use
   Franco Kernel Manager for CPU/GPU frequency limits, governors, I/O
   scheduler, VM, TCP congestion control and ZRAM.

## Test checklist

1. `uname -r` -> `6.6.163-4k-APEX-Foundry-v1.5.1+` for EEVDF, or
   `6.6.163-4k-APEX-Foundry-v1.5.1-bore+` for BORE. The trailing `+` is the
   untagged-tree marker and is cosmetic.
2. KernelSU manager reports kernel `32767`; the manager itself is `32767` or
   newer.
3. SUSFS: the manager reports v2.4.0 and the SUSFS logs appear.
4. ADIOS: `cat /sys/block/*/queue/scheduler` shows `[adios]`.
5. `ls /sys/kernel/apex` -> `No such file or directory`; the custom APEX
   interface is gone.
6. Hardware: display/touch, audio (speaker/mic), Wi-Fi, Bluetooth, cellular
   data/calls, camera, wired/wireless charging, USB/MTP, fingerprint.
7. Reboot twice (cold boot) to catch early crashes.

## Known caveats

- The BORE build booted on device (user-confirmed). The EEVDF build passes the
  same static checks and shares the KernelSU/SUSFS code, but was not separately
  device-tested for this release.
- The version string may carry a trailing `+` when the tree is not at an
  annotated tag. Cosmetic.
- The v1.5 CRC parity work and the `17fa762` fix are inherited unchanged;
  the refresh does not change the kernel config or the vendor-module loading
  path.
- Only the 6.6.118 firmware line. The installer refuses 6.6.77 and unknown
  boot images on purpose.
- On SM8750 the CPU/GPU rails are managed by CPR/RPMh and are not exposed as
  writable sysfs nodes. Frequency and power-level limits are the supported
  controls.

## Rollback

Reflash the v1.5 zip or the stock boot image. No modules need to be removed;
the KernelSU manager can be downgraded separately if required.

## Sources

| Build | Tag | Branch |
|---|---|---|
| EEVDF (default) | `v1.5.1` | `lineage-24.0` |
| BORE (opt-in) | `v1.5.1-bore` | `lineage-24.0-bore` |
