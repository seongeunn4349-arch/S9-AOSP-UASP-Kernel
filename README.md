> **English** | [한국어](README.ko.md)

# Galaxy S9 (`starlte`) AOSP / GSI UASP + BOT High-Speed USB Kernel & ISOdroid (Stable)

> [!NOTE]
> **Stable Release (`v1.1.0`)**: Verified on Galaxy S9 (`starlte`, Android 17 / API 37) across **all 6 disk formats**, **up to 16 simultaneous LUNs** in both BOT and UASP modes, Windows quick format, and automatic ADB recovery with zero Windows storage warnings or BSOD. As with any custom kernel, please back up your existing `boot.img` before flashing.

AOSP / LineageOS / GSI kernel and **ISOdroid (BOT + UASP Dual-Mode)** package for **Samsung Galaxy S9 (`starlte`, Exynos 9810, Linux `4.9.337-ies`)**.

Includes full DWC3 Bulk Stream, `f_tcm`, `f_fs`, and `target_core` fixes so both **UASP (`UASPStor.sys`)** and high-speed **BOT (`USBSTOR.sys`)** mount, read, write, and format cleanly on Windows **without removing Samsung USB drivers (`ssudbus2.sys`)** and **without BSOD**.

---

## Included Files

| File | Description |
| :--- | :--- |
| `S9_LOS24_KSU-Next-3.4.2_ISOdroid_OC_starlte_UASfix.zip` | **AnyKernel3 Kernel ZIP (`#45`)** for Galaxy S9 (`starlte`) AOSP / GSI |
| `ISOdroid_UASP.apk` | **ISOdroid (BOT default + UASP selectable)** Android app |
| `S9_Exynos9810_UASP_fix_45.patch` | Standalone Linux 4.9 Exynos 9810 UASP / DWC3 / TCM / `f_fs` kernel patch |

---

## Benchmarks (Galaxy S9 `starlte`, UFS 2.1, USB 3.1 Gen1 5Gbps, Windows)

| Mode | SEQ1M Q8T1 (R / W) | SEQ1M Q1T1 (R / W) | **RND4K Q32T1 (R / W)** | RND4K Q1T1 (R / W) | Best For |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **BOT (`f_mass_storage`, Default)** | **415.03 / 225.97 MB/s** | **384.07 / 233.13 MB/s** | 27.32 / 27.34 MB/s | **27.18 / 27.19 MB/s** | Peak sequential read & BIOS/UEFI ISO boot |
| **UASP (`f_tcm`, Kernel `#45`)** | 236.24 / **230.00 MB/s** | 154.59 / 222.48 MB/s | **84.89 / 74.96 MB/s (3.1× BOT!)** | 24.31 / 26.38 MB/s | High-QD random 4K I/O (OS/VM/apps) & 230 MB/s write |

| BOT (`f_mass_storage`) | UASP (`f_tcm`, Kernel `#45`) |
| :---: | :---: |
| ![BOT CrystalDiskMark](images/bench_bot.png) | ![UASP CrystalDiskMark](images/bench_uasp.png) |

---

## Supported Disk Image Formats (Verified 6/6 on S9)

All 6 formats in `ISOdroid` are verified on Galaxy S9 (`blkid` filesystem header check passed):

| Format | Tool Used on Device | Windows Explorer | Linux / macOS | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **exFAT** (`exfat`) | `mkfs.exfat` | Direct mount | Direct mount | Best for >4GB files & cross-platform |
| **FAT32** (`vfat32`) | `newfs_msdos` / `mkfs.vfat` | Direct mount | Direct mount | Best for UEFI / BIOS boot & max compatibility |
| **NTFS** (`ntfs`) | `mkfs.ntfs` (`-F -f`) | Direct mount | Read/Write | Native Windows filesystem |
| **ext4** (`ext4`) | `mkfs.ext4` / `mke2fs` | Disk Mgmt / WSL | Direct mount | Native Linux filesystem |
| **F2FS** (`f2fs`) | `make_f2fs` / `mkfs.f2fs` | Disk Mgmt / WSL | Direct mount | Flash-friendly Linux / Android filesystem |
| **RAW** (`none`) | `truncate` | Prompt to format | Partition manually | Unformatted blank disk image |

---

## Changelog & Bug Fixes

### `v1.1-beta`
- **Fixed F2FS tool detection (`probe_fs_tools.sh`)**: Added `make_f2fs` detection (LineageOS/AOSP binary name on S9) — previously showed `F2FS` as unsupported (`no-tool`) in Settings even though `make_f2fs` worked.
- **Fixed ADB auto-recovery on gadget OFF (`turn_off_gadget.sh`)**: Removed `svc usb setFunctions mtp` that was overwriting `adb` and forcing a cable replug; now restores `ffs.adb` and reconnects ADB automatically after turning off both BOT and UASP.
- **Fixed BOT composite link conflict (`turn_on_gadget.sh`)**: Cleared stale Samsung composite links (`mtp.0`, `acm.0`, etc.) in BOT mode as well as UASP mode for a clean USB 3.1 SuperSpeed (`0x1d6b:0x0104`, `bcdUSB=0x0310`) connection.
- **Fixed UASP force-eject (`force_eject_item.sh`)**: Aligned with `eject_item.sh` to cleanly disable `tpgt_1` + wait 1s before LUN cleanup.
- **Fixed transport mode mismatch (`SettingsScreen.kt`, `mount_item.sh`)**: Locked the `USB transport` picker while the USB gadget is active, and added live BOT/UASP auto-detection in `mount_item.sh`.
- **Fixed Android 17+ FUSE path validation (`validate_path.sh`)**: Translated `/sdcard/*` and `/storage/emulated/0/*` to `/data/media/0/*`.
- **Verified**: Passed full automated E2E test (`BOT ON → Mount → Eject → OFF → ADB auto-recovery → UASP ON → Mount → Eject → OFF → ADB auto-recovery`) with **zero** Windows storage warnings (Event 129/153/51).

### `v1.0-beta`
- Initial Galaxy S9 (`starlte`) AOSP/GSI kernel `#45` with UASP (`f_tcm`), DWC3 Bulk Stream fixes, QD=16 pipelining, 4K optimizations, and `ISOdroid` dual-mode (BOT + UASP) APK.

---

## Compatibility & Warnings

- **Supported Device**: Samsung Galaxy S9 (`starlte`, Exynos 9810) running **AOSP / LineageOS / GSI** ROMs only.
  - **Android 16 (API 36) & Android 17 (API 37) Supported**: Built with full modern Android backports (`CONFIG_BPF_SYSCALL`, `CONFIG_CGROUP_BPF`, `CONFIG_BPF_LSM`, `CONFIG_ANDROID_BINDERFS`, `CONFIG_EROFS_FS`, `CONFIG_F2FS_FS`, `CONFIG_FUSE_FS`, `CONFIG_OVERLAY_FS`, `KernelSU-Next v3.4.2`, `SuSFS`). Live-verified on **Android 17 (API 37, LineageOS 24 GSI)** including **Multi-LUN** (2+ simultaneous disks) in both BOT & UASP modes.
  - Do **NOT** flash on One UI ROMs or other devices.
- **Root Required**: **Yes** (KernelSU-Next v3.4.2 built-in / Magisk supported).
- **Backup First**: Always back up your existing `boot.img` via TWRP or `dd` before flashing.

---

## Installation

1. Flash `S9_LOS24_KSU-Next-3.4.2_ISOdroid_OC_starlte_UASfix.zip` in TWRP (or any AnyKernel3-compatible recovery) and reboot.
2. Install `ISOdroid_UASP.apk` and grant root permission (KernelSU / Magisk).
3. Open `ISOdroid` → enable the USB gadget toggle → create a disk image (`exFAT` / `FAT32` / `NTFS` / `ext4` / `F2FS` / `RAW`) or pick an `.iso` / `.img` and toggle ON.
4. Switch freely between **BOT (Default)** and **UASP** under **Settings (⚙️) → USB → `USB transport`**.

---

## Summary of Kernel Patches (`#45`)

1. **`drivers/usb/gadget/function/f_fs.c`**: Fixed `ds + USB_DT_ENDPOINT_SIZE` pointer arithmetic bug so `ffs.adb` never falsely sets `stream_capable = true` (fixes ADB `offline`).
2. **`drivers/usb/dwc3/gadget.c` & `core.h`**:
   - Enabled `XFER_COMPLETE_EN` + `XFER_NOT_READY_EN` (and disabled `XFER_IN_PROGRESS_EN`) on `stream_capable` bulk endpoints.
   - Set `LST=1`, `CSP=0` on the final stream TRB and passed `stream_id` in `STARTTRANSFER`.
   - Fixed `STARTTRANSFER` U1/U2/U3 link wakeup bitmask check `(cmd & 0xf)`.
   - Added 100ms `stream_timer` and `last_resource_index` auto-recovery for `DEPEVT_TRANSFER_NO_RESOURCE (-22)`.
3. **`drivers/usb/gadget/function/f_tcm.c` & `tcm.h`**:
   - Added `tcm_get_alt()` callback and `config_ep_by_speed_and_alt(..., USB_G_ALT_INT_UAS)`.
   - Enabled `bMaxBurst = 15`, SuperSpeed UASP QD=16 command pipelining, and 8 big-core workers (`WQ_HIGHPRI | WQ_CPU_INTENSIVE`).
   - Added 1024B-aligned OUT bounce buffer for unaligned writes (512B MBR/GPT, 16,896B backup GPT) and Windows Format SCSI opcodes (`UNMAP`, `WRITE_SAME`, `WRITE_SAME_16`, `WRITE_VERIFY_16`, `SYNCHRONIZE_CACHE_16`, `VERIFY_16`, `FORMAT_UNIT`, `LOG_SENSE`).
   - Prevented unmount deadlocks and watchdog reboots (`write_err` + 10s timeout + `usb_ep_dequeue`).
4. **`drivers/target/target_core_transport.c` & `target_core_file.c`**:
   - Added `WQ_HIGHPRI` to `target_completion_wq` and stack `bio_vec[16]` in `fd_do_rw()` to eliminate per-4KB heap allocations.
5. **Windows `ssudbus2.sys` BSOD Avoidance**:
   - Uses Linux Foundation VID/PID (`0x1d6b:0x0104`, `bcdUSB=0x0310`) so Windows binds native `UASPStor.sys` / `USBSTOR.sys` without removing Samsung drivers.
