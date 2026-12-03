# Hardware Verification Record — Google Pixel 7 Pro (`google/cheetah`)

- **Verified By:** Miustone
- **Date (UTC):** 2026-12-03
- **Recovery Project:** AERA Recovery Project (`aera-16.0` / `R1.0`)
- **Device / SoC:** Google Pixel 7 Pro (`cheetah` / Tensor G2 `gs201`)
- **Host Firmware / Kernel:** Android 17 `CP3A.261005.002.A1` · Kernel `6.1.162-android14-11-g9dd05ae3a1de-ab16261587`
- **Source Build Run:** https://github.com/Miustone/ANI-DeviceTree-Forge/actions/runs/47101531618
- **Publish Workflow Run:** https://github.com/Miustone/ANI-DeviceTree-Forge/actions/runs/47120923211

## Tested Matrix
- [x] Cold-boots cleanly into AERA Recovery on real hardware (`vendor_boot_a`, 64 MB `VNDRBOOT` v4)
- [x] Stock Android 17 platform ramdisk (`frag 0`) & bootconfig untouched — normal boot into Android 17 preserved
- [x] Native `1440×3120` QHD+ UI with **Mali-G710** zero-copy double scanout (`EGL 1.5`, 60 FPS)
- [x] True AMOLED black & accurate color output (`exynos-drm` `RA24` via `libaera_a17_compat.so`)
- [x] Touchscreen (`syna_touch`) responsive across entire screen
- [x] Permanent USB-ADB shell & sideload functional from cold boot
- [x] Wi-Fi (`bcmdhd4389` + `rfkill.ko` + `wpa_supplicant`) connects & acquires DHCP IP
- [x] Full Android 17 `CP3A` FBE Metadata + DE + CE `/data` & `/sdcard` decryption (1-tap PIN unlock via Titan M2 Weaver + StrongBox + Trusty KeyMint + `storageproxyd_recovery` + `keystore2`)
- [x] Flashing functional
