# Device tree for Samsung Galaxy J7 2015 T-Mobile / MetroPCS (j7eltemtr)

The Samsung Galaxy J7 2015 for T-Mobile (SM-J700T) and MetroPCS (SM-J700T1) is a mid-range
smartphone from Samsung released in 2015.

<img width="720" height="720" alt="image" src="https://github.com/user-attachments/assets/d587c933-0616-452f-a004-f61ab4cb8b8b" />


## Device specifications

| Feature                 | Specification                                                      |
| :---------------------- | :----------------------------------------------------------------- |
| Chipset                 | Samsung Exynos 7580 (28 nm)                                        |
| CPU                     | Octa-core 1.5 GHz Cortex-A53                                       |
| GPU                     | Mali-T720MP2                                                       |
| Memory                  | 1.5 GB                                                             |
| Shipped Android version | 5.1.1, last official 7.1.1                                         |
| Storage                 | 16 GB eMMC, microSD                                                |
| Battery                 | Li-Ion 3000 mAh, removable                                         |
| Display                 | 5.5", 720 x 1280, Super AMOLED                                     |
| Rear camera             | 13 MP, f/1.9, autofocus, LED flash                                 |
| Front camera            | 5 MP, f/2.2, LED flash                                             |
| Connectivity            | Wi-Fi 802.11 b/g/n, Bluetooth 4.1, NFC, GPS                        |
| Sensors                 | Accelerometer, proximity, grip                                     |
| Kernel                  | Linux 3.10                                                         |

## Build

Based on LineageOS-Revived 20.0. The device tree is derived from `android_device_samsung_j7elte`; the
common tree, kernel and `hardware/samsung_slsi/exynos7580` come from html6405's LineageOS 20.0 branches
for the Exynos 7580, with the j7eltemtr changes on top. Branches: `lineage-18.1` (Android 11),
`lineage-20.0` (Android 13).

`.repo/local_manifests/j7eltemtr.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <project path="device/samsung/j7eltemtr" name="JuanLiz/android_device_samsung_j7eltemtr" remote="github" revision="lineage-20.0" />
  <project path="device/samsung/universal7580-common" name="JuanLiz/android_device_samsung_universal7580-common" remote="github" revision="lineage-20.0" />
  <project path="kernel/samsung/universal7580" name="JuanLiz/android_kernel_samsung_universal7580" remote="github" revision="lineage-20.0" />
  <project path="hardware/samsung" name="LineageOS/android_hardware_samsung" remote="github" revision="lineage-20" />
  <project path="hardware/samsung_slsi/exynos" name="html6405/android_hardware_samsung_slsi_exynos" remote="github" revision="lineage-19.0" />
  <project path="hardware/samsung_slsi/exynos5" name="LineageOS/android_hardware_samsung_slsi_exynos5" remote="github" revision="lineage-18.1" />
  <project path="hardware/samsung_slsi/exynos7580" name="html6405/android_hardware_samsung_slsi_exynos7580" remote="github" revision="lineage-20.0" />
  <project path="hardware/samsung_slsi/openmax" name="LineageOS/android_hardware_samsung_slsi_openmax" remote="github" revision="lineage-18.1" />
</manifest>
```

```
repo init -u https://github.com/LineageOS-Revived/android.git -b lineage-20.0 --git-lfs
repo sync
device/samsung/j7eltemtr/patches/apply.sh
. build/envsetup.sh
breakfast j7eltemtr
./device/samsung/j7eltemtr/extract-files.sh /path/to/stock/system
./device/samsung/universal7580-common/extract-files.sh /path/to/stock/system
# complete the vendor trees as described in "Proprietary files" before building
brunch j7eltemtr
```

 ## Proprietary files

  Both `extract-files.sh` scripts read a mounted system image of the stock firmware
  J700T1UVU3BQK3 (SM-J700T1) or J700TUVU3BQI5 (SM-J700T) and populate
  `vendor/samsung/j7eltemtr` and `vendor/samsung/universal7580-common`. A few files need
  extra handling:

  - **`vendor/bin/cbd` and `vendor/bin/sswap`** (modem boot daemon and swap helper) are not
    in the system image but in the stock boot ramdisk. Unpack `boot.img` from the same
    firmware and copy `sbin/cbd` and `sbin/sswap` into
    `vendor/samsung/j7eltemtr/proprietary/vendor/bin/`.
  - **`lib/libsec-ril.so`, `vendor/etc/plmn_delta.bin` and `vendor/etc/plmn_se13.bin`** are
    pinned to the versions in
    [TheMuppets' `j7elte` tree](https://github.com/TheMuppets/proprietary_vendor_samsung/tree/lineage-18.1/j7elte/proprietary):
    the RIL is the Galaxy A3 2016 build with the gpsd path fixed, and the PLMN database is
    newer than the one shipped with this firmware. The extractor reports them as a hash
    mismatch; replace them with the pinned copies.
  - **`lib/libaptX_encoder.so` and `lib/libprotobuf-cpp-fl26.so`** are not part of any
    J7 2015 firmware. The common tree pins them to the versions in
    [TheMuppets' `universal7580-common` tree](https://github.com/TheMuppets/proprietary_vendor_samsung/tree/lineage-18.1/universal7580-common/proprietary)
    (aptX encoder from the Pixel, and a protobuf library built for the Exynos 7580 gpsd).
    Copy them into `vendor/samsung/universal7580-common/proprietary/lib/`.

  - **`lib/libexynosdisplay.so` and `lib/hw/hwcomposer.exynos5.so`** are the HWC1 compositor that
    LineageOS 18.1 builds from source; that source does not compile against Android 13, so the
    built copies are used. Take them from `/system/lib/` and `/system/lib/hw/` of the
    [18.1 release](https://github.com/JuanLiz/android_device_samsung_j7eltemtr/releases) of this
    device and copy them into the same paths under
    `vendor/samsung/universal7580-common/proprietary/`.

  The common extractor stops with a `patchelf` error on `libexynosdisplay.so`, because that file is
  not in the stock firmware. Once the files above are in place, finish its work by hand from the top
  of the tree:

  ```
  P=$(ls prebuilts/extract-tools/linux-x86/bin/patchelf* | head -1)
  V=vendor/samsung/universal7580-common/proprietary
  $P --replace-needed libutils.so libutils-v32.so $V/lib/libexynosdisplay.so
  $P --replace-needed libutils.so libutils-v32.so $V/lib/hw/hwcomposer.exynos5.so
  sed -i "s/SSLv3_client_method/SSLv23_method\x00\x00\x00\x00\x00\x00/" $V/vendor/bin/gpsd
  ./device/samsung/universal7580-common/setup-makefiles.sh
  ```

  The vendor trees are not published; build them locally as described above.

## Platform patches

Android 13 dropped things this device still needs, so `patches/` carries the
changes to platform repositories that the manifest cannot express. Run
`patches/apply.sh` from the top of the tree after every `repo sync`; it
recreates a `j7eltemtr-patches` branch in each project from the manifest
revision and applies the patches with `git am`.

| Project | What |
| :-- | :-- |
| `art` | accept `memfd_create` on 3.10 kernels that backport it (the JIT needs it in `system_server`) |
| `frameworks/av`, `frameworks/base`, `system/core`, `vendor/lineage` | camera HAL1 support, from html6405's and LineageOS 21 trees (`libcameraservice` at its Android 12 state, legacy `camera2` path, `system/camera.h` extensions, Soong config) |
| `hardware/samsung` | `libsecril-client` as a vendor module (the audio HAL loads it from `/vendor`) |
| `hardware/lineage/interfaces` | legacy Wi-Fi HAL from LineageOS 21 built with `Android.mk`, `media_plugin_headers` for the legacy camera HAL |

## Copyright

  Copyright © 2026 JuanLiz. Based on `android_device_samsung_j7elte` by The LineageOS Project and
  on the LineageOS 20.0 work for the Exynos 7580 by [html6405](https://github.com/html6405).

  Licensed under the Apache License, Version 2.0; see [LICENSE](LICENSE).
