# Changelog — AERA Recovery Device Tree (`google/cheetah`)

All notable changes to the hardware-verified **AERA Recovery (`aera-16.0`)** device tree for **Google Pixel 7 Pro (`cheetah` / Tensor G2 `gs201`)**.

---

## 2026-12-07 — Release `v1.1`: RAM-Staged Vendor Runtime, First-Boot `AeraGpu` Fix & OnePlus 15 Parity (`90ad004`, `3d42ffa`)
- **Fixed ZIP Flashing `EBUSY` on `/tmp/vend` (`recovery/root/system/bin/aera_vendor_hal_init.sh`):**
  - Replaced permanent read-only block mounts of `vendor_a` (`/tmp/vend`) and `vendor_dlkm_a` (`/tmp/vdlkm`) with a clean **tmpfs RAM-staging flow** matching the official stable OnePlus 15 (`infiniti`) AERA architecture.
  - Temporarily mounts `vendor` and `vendor_dlkm` under `/tmp/vend_src` and `/tmp/vdlkm_src`, copies Mali GPU firmware (`mali_csffw*.bin`), the 7 GPU/FBE HAL binaries, and required `lib64/*.so`, `egl/*.so`, and `hw/*mapper*`/`*gralloc*`/`*allocator*` shared libraries (including `android.hardware.graphics.allocator-aidl-impl.so`) into tmpfs RAM (`/tmp/vend`), loads `mali_pixel.ko` / `mali_kbase.ko`, applies `resetprop` OS/security-patch sync, copies `/mnt/vendor/persist/ss` to `/tmp/ss/persist`, and **immediately unmounts all temporary block-device mounts** before starting any HAL service or `/system/bin/recovery`.
  - Leaves **0 dynamic-partition-backed (`super`) mounts open** after boot, resolving `E:Unable to unmount /tmp/vend: Device or resource busy` (`Return code: -1`) during ZIP installations and `Super` unmap.
- **Eliminated First-Boot `AeraGpu` `/vendor` Over-Mount Race (`recovery/aera_compat/aera_a17_compat.c`):**
  - Added a `dlopen()` redirect for `/vendor/lib64/egl/*` and `/vendor/lib64/hw/*` to `/tmp/vend/lib64/...` whenever staged in tmpfs RAM, ensuring `AeraGpu` (`EGL 1.5, ARM, Mali-G710, 1440x3120 double scanout`) initializes reliably on first boot even while `PartitionManager` momentarily mounts `/vendor`, without ever pinning `dm-0`.
- **Official OnePlus 15 (`infiniti`) AERA Parity (`BoardConfig.mk`, `aera_cheetah.mk`):**
  - Added `AERA_EXCLUDE_APEX := true` (eliminates `com.android.apex.cts.shim.apex` loop-mount errors during boot).
  - Added `AERA_COPY_RUNTIME_TO_RAM := 1`, `AERA_USE_SERIALNO_PROPERTY_FOR_DEVICE_ID := true`, `AERA_USE_TOOLBOX := true`, `AERA_INPUT_BLACKLIST := "hbtp_vm"`, `RECOVERY_SDCARD_ON_DATA := true`, `AERA_ENABLE_FS_COMPRESSION := true`, and `AERA_NO_RELOAD_AFTER_DECRYPTION := 1`.
  - Aligned anti-rollback version props (`PLATFORM_VERSION := 99.87.36`, `PLATFORM_VERSION_LAST_STABLE`, `PLATFORM_SECURITY_PATCH := 2099-12-31`, `VENDOR_SECURITY_PATCH`, `BOOT_SECURITY_PATCH`) and stamped `AERA_DEVICE_VERSION := Pixel_7_Pro`.

---

## 2026-12-03 — Wi-Fi BusyBox & ICMP Connectivity Fix (`bbe074c`)
- **Wi-Fi Utility & Network Stack (`aera_cheetah.mk`, `vendorsetup.sh`, `recovery/root/init.recovery.wifi.rc`):**
  - Enabled AERA prebuilt BusyBox (`AERA_USE_BUSYBOX_BINARY := 1`) for reliable Wi-Fi connection test `ping` and HTTPS `wget` (Plugin Store, Updater, and Fonts).
  - Configured `/proc/sys/net/ipv4/ping_group_range` (`0 2147483647`) when `wifi.driver.ready=true` so unprivileged/recovery ICMP pings succeed cleanly.

---

## 2026-12-03 — Initial Verified AERA Recovery Bringup (`fd25d2c`)
- **Initial Hardware-Verified `aera-16.0` Device Tree for `google/cheetah` (`Pixel 7 Pro` / `gs201`):**
  - Split `vendor_boot` v4 (`64 MB` LZ4 ramdisk) + `vendor_kernel_boot` configuration preserving stock Android 17 platform ramdisk (`frag 0`) and `bootconfig` for intact normal OS boot.
  - Native `1440×3120` QHD+ UI with **Mali-G710** zero-copy direct scanout (`RGBX_8888`, `AeraGpu`, `120 Hz` LTPO OLED unclamping) and `libaera_a17_compat.so` (`recovery/aera_compat/`) for accurate AMOLED black / `exynos-drm` `RA24` color output and Android 17 HAL compatibility.
  - Bundled 32 topologically ordered GKI vendor kernel modules (`syna_touch.ko`, `focal_touch.ko`, `gs-panel.ko`, `bcmdhd4389.ko`, `cfg80211.ko`, `rfkill.ko`, `cs40l26-*.ko`, `max77779*.ko`, `slg51000/2-regulator.ko`) plus Wi-Fi (`fw_bcmdhd.bin`, `bcmdhd.cal`, `bcmdhd_clm.blob`) and haptics (`cs40l26*`) firmware.
  - Full Android 17 (`CP3A`) FBE Metadata + DE + CE `/data` & `/sdcard` decryption via Trusty KeyMint/Gatekeeper + Titan M2 Citadel (`citadeld`, `weaver-service.citadel`, `keymint-service.citadel`, `authsecret-service.citadel`) + `storageproxyd_recovery` + `keystore2` with full VINTF manifest fragments.
  - Permanent ConfigFS USB-ADB (`11210000.dwc3`, `init.recovery.usb.rc`) with race-safe `aera-usb-ensure` fallback and `VERIFICATION.md` hardware test record.
