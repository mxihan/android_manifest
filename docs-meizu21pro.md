# Meizu 21 Pro build manifest

This branch adds the public Meizu 21 Pro source set used by the PixelOS 17 build:

- `mxihan/android_device_meizu_meizu21Pro`
- `mxihan/android_device_meizu_meizu21Pro-meizucamera`
- `mxihan/android_hardware_dolby`
- `mxihan/android_hardware_meizu`
- `mxihan/android_kernel_meizu_sm8650`
- `mxihan/meizu21pro-droidspaces-kernel`

The DroidSpaces project is consumed as a prebuilt under `prebuilts/meizu/droidspaces`. The manifest keeps unchanged Meizu kernel module projects on `meizu-8650-kernel` and Qualcomm device-tree dependencies on LineageOS. Proprietary `vendor/meizu` files are not redistributed here; they must be supplied separately from a legally obtained matching PixelOS build source or vendor package.

Initialize with:

```bash
repo init -u https://github.com/mxihan/android_manifest.git -b meizu21pro-droidspaces --git-lfs
repo sync
```

## Validated November 13, 2026 source set

The validated release is PixelOS 17, Android SDK 37, security patch
`2026-11-01`, incremental version `1794511064`. Its full OTA SHA-256 is
`19979bf9f96c05e14e85dd03a63c43202fd6a86da0420417c70a380bd3b17276`.

The five modified source forks use branch `pixelos17-droidspaces`. This
manifest pins their commits and the curated build inputs.

| Repository | Commit | Preserved changes |
| --- | --- | --- |
| `mxihan/android_device_meizu_meizu21Pro` | `cc9123f3948cce881acbe4303dcbaa73d6d8e7a5` | DroidSpaces board configuration, built-in NR/Wi-Fi signal thresholds, two-microphone VoIP Endfire processing, IR properties and permissions |
| `mxihan/android_kernel_meizu_sm8650` | `ddd872579d674cdd74033a30d37cd8de1286f5f3` | DroidSpaces SYSVIPC KABI fields, public trust certificate, five GCC carrier rates, Meizu clock-backed IR and precise worker timing |
| `mxihan/android_build` | `a80300884c2b6e7acb4b75598a85e649dbd12e1c` | KernelSU init_boot processing before AVB and inclusion in target-files |
| `mxihan/android_build_soong` | `0344627080efe36ec95ceae17cab527839896914` | Forward explicit Go host memory and concurrency settings |
| `mxihan/android_packages_apps_CarrierConfig` | `8cf047f7153ee023b9348bae7ad1796df8289bbf` | Provider version 2 to refresh signal configuration after a retained-data upgrade |
| `mxihan/meizu21pro-droidspaces-kernel` | `d98612fa28f478084f12eb9254052e1d30be56ed` | Validated IR modules, official KernelSU LKM inputs, reproducible image preparation and LG remote configuration tool |

The camera and Meizu hardware projects are pinned to the existing forks at
`cece1c826ac918ba9691479331c9db93f05bb539` and
`d1355f82b0b209cfd2a9b24e1340b473ae38bbb6` respectively.

## November 18, 2026 touch sampling update

The full A/B OTA `PixelOS_meizu21Pro-17.0-20261118-1349-TouchRate-UI.zip` uses Android
incremental version `1795009797`. It includes the 120 Hz, 480 Hz, and
automatic game modes, with a gamepad and toast in Quick Settings and the
touch sampling row grouped with the other display controls.

The OTA SHA-256 is `cda6e79c60a6e0c2574eecf401dc27e644f559a29481e483394baeb89d99d8f0`.

- Device tree `7d93c1688d7666896373d87c8b112412687e2a66`. [Source commit](https://github.com/mxihan/android_device_meizu_meizu21Pro/commit/7d93c1688d7666896373d87c8b112412687e2a66)
- Goodix driver `a7252cea545510034cb8f4d459ce43541f698edc`. [Source commit](https://github.com/mxihan/vendor_qcom_opensource_touch-drivers/commit/a7252cea545510034cb8f4d459ce43541f698edc)
- Image preparation `5dcbbf94f99cc392788058a0a0545ed1828f196b`. [Source commit](https://github.com/mxihan/meizu21pro-droidspaces-kernel/commit/5dcbbf94f99cc392788058a0a0545ed1828f196b)

## December 1, 2026 LTPO variable refresh rate update

Adds runtime LTPO variable refresh rate (ADFR) control across the display
driver, `hardware/meizu` (`MeizuLtpo` Settings toggle, Quick Settings tile,
and init property triggers), and device tree (Flyme 12 SurfaceFlinger refresh
rate timers and `system_ext` SEPolicy).

- Display driver `42672ed033f6d4f242025d68af8b19181dd1330d`. [Source commit](https://github.com/mxihan/vendor_qcom_opensource_display-drivers/commit/42672ed033f6d4f242025d68af8b19181dd1330d)
- Meizu hardware `94c19ece7ada2fe2bc4de06ef9848f2955b156f0`. [Source commit](https://github.com/mxihan/android_hardware_meizu/commit/94c19ece7ada2fe2bc4de06ef9848f2955b156f0)
- Device tree `ddd65186b17d2f8139cab905f43bd2c88c35d53b`. [Source commit](https://github.com/mxihan/android_device_meizu_meizu21Pro/commit/ddd65186b17d2f8139cab905f43bd2c88c35d53b)
- Image preparation `247bf53389ce508b630e46902ea91233e4528abf`. [Source commit](https://github.com/mxihan/meizu21pro-droidspaces-kernel/commit/247bf53389ce508b630e46902ea91233e4528abf)

## December 21, 2026 PixelOS 17.2 QPR2 and Dolby Atmos update

Upgrades the manifest base to PixelOS `seventeen-qpr2` (`CP4A.261205.010`,
Android SDK 37, security patch `2026-12-05`) and adds Dolby Atmos DAX 3.7 HAL
and `LunarisDolby` UI integration while retaining the GKI 6.1 DroidSpaces
kernel, KernelSU `init_boot` patching, LTPO variable refresh rate, touch
sampling, signal bar, Bluetooth audio, and IR fixes.

The full A/B OTA `PixelOS_meizu21Pro-17.2-20261220-2235-LunarisDolby.zip` uses
Android incremental version `1797806150` and SHA-256
`855bbed6cb0c632f3a22920c6ad633720903242d3e1e47169feda172aff55547`.

The follow-up OTA `PixelOS_meizu21Pro-17.2-20261220-2235-LunarisDolby-PregainFix.zip` (SHA-256 `7bc783348c1ea477e2176e616174b0a952c09a3d11db93381a7560d93f7053ad`) pins `android_hardware_dolby` at the commit below. It fixes the `Dolby Pregain H` thread busy loop caused by the prebuilt Dolby libraries resolving to the Android 17 `libstagefright_foundation.so` (incompatible `AHandler` layout) instead of the Android 13 `libstagefright_foundation-v33`.

| Repository | Branch | Commit | Updated changes |
| --- | --- | --- | --- |
| `mxihan/android_device_meizu_meizu21Pro` | `pixelos17-droidspaces` | `6d8903795ec433b7e895b59aeb79751095139c97` | QPR2 build compatibility, Dolby Atmos DAX 3.7 HAL, `LunarisDolby`, audio effects, and C2 audio codec declarations |
| `mxihan/android_hardware_dolby` | `pixelos17-droidspaces` | `43f7ba3e96bbe419a259fbc6e8de22621ba9ddcd` | DAX 3.7 HAL and `LunarisDolby` adaptation for Meizu 21 Pro PixelOS 17.2; prebuilt libs relinked against `libstagefright_foundation-v33` (fixes `Dolby Pregain H` busy loop) |
| `mxihan/android_build` | `pixelos17-qpr2-droidspaces` | `91cd57bdc976d442673ef6ad190ea0b859ddaee5` | KernelSU `init_boot` patching before AVB and retention in `target-files` on `seventeen-qpr2` |
| `mxihan/android_build_soong` | `pixelos17-qpr2-droidspaces` | `510fbb9473ea1eab27e0f0693600385abda83c2d` | Forward explicit Go host memory and concurrency settings on `seventeen-qpr2` |
| `mxihan/android_packages_apps_CarrierConfig` | `pixelos17-qpr2-droidspaces` | `fbef4f3be394de74d155e5709aa34fe977d3b578` | Provider version 2 to refresh signal thresholds after a retained-data upgrade on `26Q4-release` |

## December 25, 2026 camera video and KernelSU update

The PixelOS 17.2 QPR2 full A/B OTA
`PixelOS_meizu21Pro-17.2-20261220-2235-CameraVideoFix-KSU3.3.2.zip`
retains incremental version `1797806150` and the Dolby Pregain fix.
Its SHA-256 is `b1cfe8c0a5188b8c74577215503584ecdb6f2db73e737bdda2bb9477c9dee89f`.
The payload includes all 14 partitions, including PixelOS Recovery and
`init_boot`, and requires no source partition images.

| Repository | Branch | Commit | Changes |
| --- | --- | --- | --- |
| `mxihan/android_device_meizu_meizu21Pro-meizucamera` | `seventeen` | `f82b2f42794799af0da7e4602db4e0653d9e328f` | Use the Android framework SurfaceTexture for MeizuCamera preview callbacks when switching video modes |
| `mxihan/meizu21pro-droidspaces-kernel` | `main` | `c7104eb0eefc7bfb315da59f9a2b2451cfd5cab4` | Pin KernelSU v3.3.2 host tools, arm64 init and android14-6.1 LKM |

For an existing vendor tree, re-extract the supported MeizuCamera package
with the pinned camera project or supply a vendor tree that already includes
this fix. Build it as a privileged system app so it can load the system
offline postprocessing library. Stage fresh KernelSU inputs before building
if the local `droidspaces-prebuilt` directory still contains v3.3.1.

## Reuse the pinned source

`source-manifest.lock.xml` pins the Android sources, Goodix driver, and MSM
display driver for the touch sampling and LTPO VRR updates. Initialize a fresh
checkout with this manifest.

```bash
repo init -u https://github.com/mxihan/android_manifest.git \
  -b meizu21pro-droidspaces -m source-manifest.lock.xml --git-lfs
repo sync
```

When migrating the earlier build tree, save its
`.repo/local_manifests/meizu21pro.xml` outside `local_manifests` before using
this manifest. The projects are supplied directly by this manifest.

Supply the matching proprietary `vendor/meizu` tree and the four base images
extracted from `PixelOS_meizu21Pro-17.0-20260928-0803.zip`. The preparation
script verifies the base hashes and stages the vendor boot and module
images with the rebuilt Goodix and display drivers. The generated device
inputs are consumed from `device/meizu/meizu21Pro/droidspaces-prebuilt/`.

```bash
source build/envsetup.sh
breakfast meizu21Pro userdebug
m mkfs.erofs fsck.erofs
python3 prebuilts/meizu/droidspaces/scripts/prepare_pixelos_prebuilts.py \
  --android-root "$PWD" --base-images /path/to/base-images \
  --touch-module /path/to/goodix_ts.ko \
  --display-module /path/to/msm_drm.ko
export GOGC=20 GOMEMLIMIT=20GiB GOMAXPROCS=8
m pixelos -j12
```

The validated package uses the published DroidSpaces Image with SHA-256
`7f8d7ed65ef5a636c11b952bbcdb534d7bf84cff6ffd17504b3e9fc27fb8a6d1`
and the matching rebuilt GCC/IR modules. KernelSU Manager is installed
separately by the user. Builds produce a full manual A/B OTA.

The LG remote profile correction is supplied as a host-side tool with
reversible SQL generation. Its guide covers selecting the profile and
exporting a quiescent database. The build input guide also records module
source provenance, rebuild prerequisites, and runtime validation.
[Device input and remote configuration guide](https://github.com/mxihan/meizu21pro-droidspaces-kernel/blob/main/docs/pixelos17-build.md)
