# lumia-msm8974

Android (LineageOS) for the Nokia Lumia phones built on the Qualcomm MSM8974 (Snapdragon 800).
These phones have no Android bootloader: Android starts from the Windows Phone boot manager
through BootShim and lk1st.

## Devices

| Phone | Codename | Status |
|---|---|---|
| Nokia Lumia 1520 | `bandit` | LineageOS 18.1 (Android 11), experimental releases, tested on an RM-937. Not working yet: microphone during calls, GPS |
| Nokia Lumia 930 | `martini` | LineageOS 18.1 (Android 11), first test build, tested on an RM-1045. Calls not tested yet; no GPS fix yet |

## Downloads

- Lumia 1520: [ROM and TWRP releases](https://github.com/lumia-msm8974/android_device_nokia_bandit/releases)
- Lumia 930: [ROM and TWRP releases](https://github.com/lumia-msm8974/android_device_nokia_martini/releases)
- [Installer](https://github.com/lumia-msm8974/bandit-installer/releases/latest) for Windows and Linux (unlock the phone with WPinternals first)
- Telegram channel: [Android Port Nokia 1520/930](https://t.me/Android_Port_Nokia_1520_930)

## Repositories

| Repository | What it is |
|---|---|
| [android_device_nokia_bandit](https://github.com/lumia-msm8974/android_device_nokia_bandit) | Lumia 1520 device tree, LineageOS 18.1; ROM and TWRP releases |
| [android_vendor_nokia_bandit](https://github.com/lumia-msm8974/android_vendor_nokia_bandit) | Lumia 1520 vendor files |
| [android_device_nokia_martini](https://github.com/lumia-msm8974/android_device_nokia_martini) | Lumia 930 device tree, LineageOS 18.1; ROM and TWRP releases |
| [android_vendor_nokia_martini](https://github.com/lumia-msm8974/android_vendor_nokia_martini) | Lumia 930 vendor files |
| [android_device_oppo_msm8974-common](https://github.com/lumia-msm8974/android_device_oppo_msm8974-common) | MSM8974 common tree shared by both phones (branch `lineage-18.1-lumia`) |
| [android_kernel_nokia_msm8974](https://github.com/lumia-msm8974/android_kernel_nokia_msm8974) | Kernel 3.4 for the MSM8974 Lumias, based on LineageOS `android_kernel_oppo_msm8974` (branches `lineage-18.1-bandit`, `lineage-18.1-martini`) |
| [android_packages_apps_LumiaParts](https://github.com/lumia-msm8974/android_packages_apps_LumiaParts) | Device settings: performance profiles, double tap to wake, capacitive keys |
| [lk2nd](https://github.com/lumia-msm8974/lk2nd) | lk2nd with lk1st support for the Lumias (branches `bandit` and `martini`) |
| [bandit-manifests](https://github.com/lumia-msm8974/bandit-manifests) | Local manifests to build Android for the Lumia 1520 |
| [martini-manifests](https://github.com/lumia-msm8974/martini-manifests) | Local manifests to build Android for the Lumia 930 |
| [bandit-installer](https://github.com/lumia-msm8974/bandit-installer) | Installer for Windows and Linux, Lumia 1520 and 930: backup, boot chain, partitions, ROM |

## Credits

This work stands on other people's work; each repository lists what it uses in detail.

- [LineageOS](https://github.com/LineageOS): the OnePlus One / Oppo MSM8974 device trees and kernel this port starts from.
- KorelisLabs, [lumia-1520-mainline](https://github.com/KorelisLabs/lumia-1520-mainline): boot chain, hardware map and TrustZone findings for the 1520.
- Markynose (Mark Buchok), [lumia930-linux](https://github.com/Markynose/lumia930-linux): SMP through the stock UEFI parking mailboxes on the MSM8974 Lumias, and the Lumia 930 hardware map and BootShim → lk1st chain.
- zh / hao (2314372037), [android_device_nokia_martini](https://github.com/2314372037/android_device_nokia_martini) and [android_kernel_nokia_martini](https://github.com/2314372037/android_kernel_nokia_martini): the first Android (LineageOS 17.1) booting on the Lumia 930; panel, speaker and vibrator wiring.
- Mainline4Lumia (Dominduchami), [lk2nd `martini-support`](https://github.com/Mainline4Lumia/lk2nd/tree/martini-support), and Android4Lumia (J0SH1X, sonic011gamer), [android_kernel_nokia_martini](https://github.com/Android4Lumia/android_kernel_nokia_martini): Lumia 930 lk and kernel work.
- imbushuo (Bingxing Wang), [boot-shim](https://github.com/imbushuo/boot-shim).
- msm8916-mainline, [lk2nd](https://github.com/msm8916-mainline/lk2nd).
- René Lergner (HeathCliff), [WPinternals](https://github.com/ReneLergner/WPinternals).
- TeamWin, [TWRP](https://twrp.me).
- [Android4Lumia950](https://github.com/Android4Lumia950) (djokcho, EpicLPer, j0sh1x, sonic011gamer and the community): the Lumia 950/950 XL Android port and installer this project follows.
