> [English](README.md) | **한국어**

# Galaxy S9 (`starlte`) AOSP / GSI UASP + BOT 초고속 USB 커널 & ISOdroid (Stable)

> [!NOTE]
> **안정 버전 (`v1.1.0` Stable)**: Galaxy S9 (`starlte`, Android 17 / API 37) 실기기에서 **6종 포맷 전수 테스트**, **BOT/UASP 양쪽 최대 16 LUN 동시 마운트**, Windows 빠른 포맷, 가젯 OFF 시 ADB 자동 복구까지 Windows 이벤트 로그 경고 0건·BSOD 0건으로 검증 완료되었습니다. 모든 커스텀 커널과 마찬가지로 플래싱 전 기존 `boot.img` 백업을 권장합니다.

Samsung Galaxy S9 (`starlte`, Exynos 9810, Linux `4.9.337-ies`)용 **AOSP / LineageOS / GSI** 커널 및 **ISOdroid (BOT + UASP 듀얼 모드)** 패키지입니다.

Windows에서 **삼성 USB 드라이버(`ssudbus2.sys`)를 삭제하지 않고도 BSOD 없이** UASP(`UASPStor.sys`) 및 초고속 BOT(`USBSTOR.sys`) 마운트·포맷·읽기/쓰기가 정상 동작하도록 DWC3 Bulk Stream 및 `f_tcm` 버그를 전면 패치했습니다.

---

## 포함 파일

| 파일 | 설명 |
| :--- | :--- |
| `S9_LOS24_KSU-Next-3.4.2_ISOdroid_OC_starlte_UASfix.zip` | **Galaxy S9 (`starlte`) AOSP/GSI 전용 AnyKernel3 커널 ZIP (`#45`)** |
| `ISOdroid_UASP.apk` | **ISOdroid (BOT 기본 + UASP 선택 가능)** Android 앱 |
| `S9_Exynos9810_UASP_fix_45.patch` | Linux 4.9 Exynos 9810 커널용 UASP / DWC3 / TCM / `f_fs` 패치 파일 |

---

## 실측 성능 (Galaxy S9 `starlte`, UFS 2.1, USB 3.1 Gen1 5Gbps, Windows)

| 모드 | SEQ1M Q8T1 (읽기 / 쓰기) | SEQ1M Q1T1 (읽기 / 쓰기) | **RND4K Q32T1 (읽기 / 쓰기)** | RND4K Q1T1 (읽기 / 쓰기) | 추천 용도 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **BOT (`f_mass_storage`, 기본값)** | **415.03 / 225.97 MB/s** | **384.07 / 233.13 MB/s** | 27.32 / 27.34 MB/s | **27.18 / 27.19 MB/s** | 최고 순차 읽기(USB 5Gbps 한계) · BIOS/UEFI ISO 부팅 |
| **UASP (`f_tcm`, 커널 `#45`)** | 236.24 / **230.00 MB/s** | 154.59 / 222.48 MB/s | **84.89 / 74.96 MB/s (BOT 대비 3.1배!)** | 24.31 / 26.38 MB/s | 다중 큐 4K 랜덤 I/O(가상머신·OS·앱 실행) · 230 MB/s 쓰기 |

| BOT (`f_mass_storage`) | UASP (`f_tcm`, 커널 `#45`) |
| :---: | :---: |
| ![BOT CrystalDiskMark](images/bench_bot.png) | ![UASP CrystalDiskMark](images/bench_uasp.png) |

---

## 지원 디스크 이미지 포맷 (S9 실기기 6종 전수 검증 완료)

`ISOdroid`의 6가지 포맷 모두 갤럭시 S9에서 실제 생성 및 `blkid` 파일시스템 헤더 검증을 통과했습니다.

| 포맷 | 기기 내 사용 도구 | Windows 탐색기 | Linux / macOS | 비고 |
| :--- | :--- | :---: | :---: | :--- |
| **exFAT** (`exfat`) | `mkfs.exfat` | 바로 인식 | 바로 인식 | 4GB 이상 대용량 파일 및 범용 추천 |
| **FAT32** (`vfat32`) | `newfs_msdos` / `mkfs.vfat` | 바로 인식 | 바로 인식 | UEFI / BIOS 부팅 및 최고 호환성 |
| **NTFS** (`ntfs`) | `mkfs.ntfs` (`-F -f`) | 바로 인식 | 읽기/쓰기 | Windows 기본 파일시스템 |
| **ext4** (`ext4`) | `mkfs.ext4` / `mke2fs` | 디스크 관리 / WSL | 바로 인식 | Linux 기본 파일시스템 |
| **F2FS** (`f2fs`) | `make_f2fs` / `mkfs.f2fs` | 디스크 관리 / WSL | 바로 인식 | 플래시 친화적 Linux / Android 파일시스템 |
| **RAW** (`none`) | `truncate` | 포맷 팝업 표시 | 직접 파티션 | 미포맷 빈 디스크 이미지 |

---

## 변경 이력 및 버그 수정 내역

### `v1.1-beta`
- **F2FS 도구 미감지 버그 수정 (`probe_fs_tools.sh`)**: LineageOS/AOSP 기기에서 `mkfs.f2fs` 대신 `make_f2fs`가 설치되어 있어 설정 화면에 F2FS가 미지원(`no-tool`)으로 표시되던 버그 수정 → 6종 모두 정상 지원 표시.
- **가젯 OFF 시 ADB 자동 복구 실패 수정 (`turn_off_gadget.sh`)**: 종료 시 `svc usb setFunctions mtp`가 `adb` 설정을 덮어써서 케이블을 재연결해야 했던 문제 제거 → BOT/UASP 모두 토글 OFF 즉시 케이블 재연결 없이 ADB 자동 복구.
- **BOT 모드 삼성 복합 링크 충돌 수정 (`turn_on_gadget.sh`)**: BOT 모드에서도 기존 삼성 복합 링크(`mtp.0`, `acm.0` 등)를 깔끔하게 정리해 순수 USB 3.1 SuperSpeed(`0x1d6b:0x0104`, `bcdUSB=0x0310`)로 동작하도록 수정.
- **UASP 강제 추출 정리 보강 (`force_eject_item.sh`)**: `eject_item.sh`와 동일하게 `tpgt_1` 비활성화 + 1초 대기 후 LUN 정리하도록 통일.
- **전송 모드 불일치 방지 (`SettingsScreen.kt`, `mount_item.sh`)**: USB 가젯이 켜진 상태에서는 `USB transport` 변경을 잠그고, `mount_item.sh`에서도 현재 활성화된 BOT/UASP 링크를 자동 감지하도록 보강.
- **Android 17+ FUSE 경로 검증 일관화 (`validate_path.sh`)**: `/sdcard/*`, `/storage/emulated/0/*` 경로를 `/data/media/0/*`로 변환해 검증.
- **실기기 자동화 검증 완료**: `BOT ON → 마운트 → 추출 → OFF → ADB 자동복구 → UASP ON → 마운트 → 추출 → OFF → ADB 자동복구` 전 과정 통과, Windows 이벤트 로그 경고(Event 129/153/51) **0건** 확인.

### `v1.0-beta`
- 갤럭시 S9 (`starlte`) AOSP/GSI 커널 `#45` (UASP `f_tcm` + DWC3 Bulk Stream 수정 + QD=16 파이프라이닝 + 4K 최적화) 및 `ISOdroid` BOT/UASP 듀얼 모드 앱 최초 배포.

---

## 호환성 및 주의사항

- **지원 기기**: Samsung Galaxy S9 (`starlte`, Exynos 9810) **AOSP / LineageOS / GSI** 롬 전용
  - **Android 16 (API 36) & Android 17 (API 37) 완벽 지원**: 최신 안드로이드 필수 커널 기능(`CONFIG_BPF_SYSCALL`, `CONFIG_CGROUP_BPF`, `CONFIG_BPF_LSM`, `CONFIG_ANDROID_BINDERFS`, `CONFIG_EROFS_FS`, `CONFIG_F2FS_FS`, `CONFIG_FUSE_FS`, `CONFIG_OVERLAY_FS`, `KernelSU-Next v3.4.2`, `SuSFS`)이 모두 포함되어 있으며, **실제 Android 17 (API 37, LineageOS 24 GSI)** 환경에서 BOT/UASP 단일 및 **멀티 LUN(2개 동시 마운트)**까지 검증 완료되었습니다.
  - One UI 순정/커스텀 롬이나 다른 기기에는 플래싱하지 마세요.
- **루팅 필요**: **필수** (KernelSU-Next v3.4.2 내장 / Magisk 지원)
- **플래싱 전 필수**: TWRP 또는 `dd`로 기존 `boot.img`를 반드시 백업한 뒤 플래싱하세요.

---

## 설치 방법

1. TWRP(또는 KernelSU/AnyKernel3 지원 리커버리)에서 `S9_LOS24_KSU-Next-3.4.2_ISOdroid_OC_starlte_UASfix.zip` 플래싱 후 재부팅
2. `ISOdroid_UASP.apk` 설치 후 루트 권한(KernelSU / Magisk) 허용
3. 앱 실행 → USB 가젯 토글 ON → 디스크 이미지 생성(exFAT / FAT32 / NTFS / ext4 / F2FS / RAW) 또는 ISO 선택 후 토글 ON
4. **설정(⚙️) → USB → `USB transport`**에서 **BOT (기본)** / **UASP** 자유롭게 전환 가능

---

## 적용된 주요 커널 패치 요약 (`#45`)

1. **`drivers/usb/gadget/function/f_fs.c`**: `ds + USB_DT_ENDPOINT_SIZE` 포인터 연산 버그 수정 → `ffs.adb`가 잘못 `stream_capable`로 인식되어 ADB `offline` 되는 문제 해결
2. **`drivers/usb/dwc3/gadget.c` & `core.h`**:
   - SuperSpeed Bulk Stream 엔드포인트에 `XFER_COMPLETE_EN` / `XFER_NOT_READY_EN` 활성화 (`XFER_IN_PROGRESS_EN` 비활성화)
   - 마지막 TRB에 `LST=1`, `CSP=0` 설정 및 `STARTTRANSFER`에 `stream_id` 파라미터 전달
   - `STARTTRANSFER` U1/U2/U3 링크 웨이크업 체크 비트 마스크 `(cmd & 0xf)` 수정
   - `stream_timer`(100ms) 및 `last_resource_index` 기반 `DEPEVT_TRANSFER_NO_RESOURCE(-22)` 자동 복구
3. **`drivers/usb/gadget/function/f_tcm.c` & `tcm.h`**:
   - `tcm_get_alt()` 콜백 구현 및 `config_ep_by_speed_and_alt(..., USB_G_ALT_INT_UAS)` 적용
   - `bMaxBurst = 15`, SuperSpeed UASP QD=16 명령 파이프라이닝, 8워커 빅코어 고정(`WQ_HIGHPRI | WQ_CPU_INTENSIVE`)
   - 512B/비정렬 OUT 쓰기용 1024B 정렬 바운스 버퍼 추가 + Windows 포맷 SCSI opcode(`UNMAP`, `WRITE_SAME`, `WRITE_SAME_16`, `WRITE_VERIFY_16`, `SYNCHRONIZE_CACHE_16`, `VERIFY_16`, `FORMAT_UNIT`, `LOG_SENSE`) 지원
   - 언마운트/오류 시 데드락 및 워치독 재부팅 방지(`write_err` + 10s 타임아웃 + `usb_ep_dequeue`)
4. **`drivers/target/target_core_transport.c` & `target_core_file.c`**:
   - `target_completion_wq`에 `WQ_HIGHPRI` 적용 및 `fd_do_rw()` 스택 `bio_vec[16]`으로 4K 힙 할당 제거
5. **Windows `ssudbus2.sys` BSOD 회피**:
   - USB VID/PID를 `0x1d6b:0x0104`, `bcdUSB=0x0310`으로 전환하여 삼성 드라이버 삭제 없이 Windows 기본 `UASPStor.sys` / `USBSTOR.sys` 바인딩
