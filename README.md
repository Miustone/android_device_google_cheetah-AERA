# AERA Recovery Project Device Tree — Google Pixel 7 Pro (`google/cheetah`)

Hardware-verified **AERA Recovery (`aera-16.0`)** device tree for **Google Pixel 7 Pro (`cheetah` / Tensor G2 `gs201`)**, generated, refined, and validated end-to-end with **[ANI-DeviceTree-Forge](https://github.com/Miustone/ANI-DeviceTree-Forge)**.

- **Maintainer:** [Miustone](https://github.com/Miustone)
- **Target Branch:** `aera-16.0`
- **Build Target:** `vendorbootimage` (GKI `vendor_boot` v4, 64 MB partition)
- **Verified OS / Kernel:** Android 17 (`CP3A.261005.002.A1`) · Kernel `6.1.162-android14-11`

## Hardware Verification Status

| Feature | Status | Details |
| :--- | :--- | :--- |
| **Cold Boot into Recovery** | ✅ Working | Native `1440×3120` QHD+, stock Android 17 platform ramdisk (`frag 0`) & bootconfig preserved byte-identically |
| **GPU Acceleration (`AeraGpu`)** | ✅ Working | Zero-copy double scanout on **ARM Mali-G710** (`EGL 1.5`, `1440×3120 @ 60 Hz`) |
| **Display & Colors (`exynos-drm`)** | ✅ Working | True AMOLED black & accurate colors (`RA24` via `libaera_a17_compat.so`) |
| **Touchscreen Input** | ✅ Working | `syna_touch` + `goog_touch_interface` |
| **FBE `/data` & `/sdcard` Decryption** | ✅ Working | Full Android 17 `CP3A` Metadata + DE + CE 1-tap PIN unlock (`storageproxyd_recovery`, Trusty KeyMint/Gatekeeper, Titan M2 `citadeld` / `IWeaver` / StrongBox / `IAuthSecret`, `keystore2`) |
| **USB-ADB & Sideload** | ✅ Working | Permanent ConfigFS USB-ADB from cold boot |
| **Wi-Fi** | ✅ Working | `bcmdhd4389` + GKI-signed `rfkill.ko` + `wpa_supplicant` + DHCP |
| **ZIP / Image Flashing** | ✅ Working | Verified on real hardware |

## Build Instructions

```bash
git clone -b aera-16.0 https://github.com/Miustone/android_device_google_cheetah-AERA.git device/google/cheetah
source build/envsetup.sh
lunch twrp_cheetah-bp2a-eng
mka libaera_a17_compat storageproxyd_recovery adbd vendorbootimage
```

> **Tip for 1440p UI scaling:** In AERA Recovery, open **Preferences → Display → Density** (or **Theme Engine**) and switch from **Balanced** to **Comfortable** (*Larger text and targets*) for larger UI elements on the Pixel 7 Pro QHD+ screen.

## Safety & Flashing

Always keep a backup of your stock `vendor_boot` partition before flashing. See [`FORGE_REPORT.md`](FORGE_REPORT.md) and [`VERIFICATION.md`](VERIFICATION.md) for partition layout, bundled GKI kernel modules, and verification details.
