> [English](README.md) | **한국어**

# Galaxy S9 (`starlte`) AOSP / GSI UASP + BOT 초고속 USB 커널 & ISOdroid (Beta)

> [!WARNING]
> **베타(Beta) 버전 안내**: 본 커널과 앱은 현재 **베타(Beta)** 단계로, 사용 환경(롬·PC·USB 컨트롤러 등)에 따라 아직 자잘한 버그나 예기치 않은 동작이 발생할 수 있습니다. 플래싱 및 디스크 포맷 전 반드시 기존 `boot.img`와 중요 데이터를 백업한 뒤 본인 책임하에 사용해 주세요.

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

| 모드 | SEQ1M 읽기 | SEQ1M 쓰기 | RND4K Q1T1 읽기 / 쓰기 | 비고 |
| :--- | :---: | :---: | :---: | :--- |
| **BOT (`f_mass_storage`, 기본값)** | **408 ~ 416 MB/s** | **219 ~ 225 MB/s** | **26.91 / 25.44 MB/s** | USB 5Gbps & UFS 2.1 풀스피드, BIOS/UEFI ISO 부팅 호환 |
| **UASP (`f_tcm`, 패치 `#43~#45`)** | **340+ MB/s** | **226+ MB/s** | 14+ / 11+ MB/s | QD=16 파이프라이닝, 8워커, 빅코어 고정, Windows 포맷 정상 |

---

## 호환성 및 주의사항

- **지원 기기**: Samsung Galaxy S9 (`starlte`, Exynos 9810) **AOSP / LineageOS / GSI** 롬 전용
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
