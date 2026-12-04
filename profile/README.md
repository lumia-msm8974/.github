# lumia-msm8974

Android (LineageOS) for the Nokia Lumia phones built on the Qualcomm MSM8974 (Snapdragon 800).
These phones have no Android bootloader: Android starts from the Windows Phone boot manager
through BootShim and lk1st.

## Devices

| Phone | Codename | Status |
|---|---|---|
| Nokia Lumia 1520 | `bandit` | LineageOS 18.1 (Android 11), tested on an RM-937. Latest build 2026-12-04. Calls, SMS, LTE data and GPS with a satellite fix work; in calls the other side hears the voice a little low. Not working yet: deep sleep |
| Nokia Lumia 930 | `martini` | LineageOS 18.1 (Android 11), tested on an RM-1045. Latest build 2026-12-04. Calls with earpiece and microphone, SMS, LTE data and GPS with a satellite fix work. Not working yet: VoLTE, deep sleep |

Status, install guide and known issues of each phone: [Lumia 1520](https://giannoccarol.github.io/roms/lumia-1520/), [Lumia 930](https://giannoccarol.github.io/roms/lumia-930/).

## Downloads

- Lumia 1520: [ROM and TWRP releases](https://github.com/lumia-msm8974/android_device_nokia_bandit/releases)
- Lumia 930: [ROM and TWRP releases](https://github.com/lumia-msm8974/android_device_nokia_martini/releases)
- [Installer](https://github.com/lumia-msm8974/bandit-installer/releases/latest) for Windows and Linux (unlock the phone with WPinternals first)
- Updates without a PC: *Settings > System > Updater*, from build 2026-11-25 on the 1520 and 2026-11-26 on the 930. Older builds update with TWRP sideload, no wipe.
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
| [bandit-manifests](https://github.com/lumia-msm8974/bandit-manifests) | Local manifests to build Android for the Lumia 1520, with the framework, Wi-Fi, Updater and Camera2 patches |
| [martini-manifests](https://github.com/lumia-msm8974/martini-manifests) | Local manifests to build Android for the Lumia 930, with the same patches |
| [bandit-installer](https://github.com/lumia-msm8974/bandit-installer) | Installer for Windows and Linux, Lumia 1520 and 930: backup, boot chain, partitions, ROM |

## Credits

This work stands on other people's work; each repository lists what it uses in detail.

- [LineageOS](https://github.com/LineageOS) and [TheMuppets](https://github.com/TheMuppets): the msm8974 kernel, the OnePlus One (bacon) and msm8974-common trees and blobs this port starts from, and the legacy NXP NFC stack.
- KorelisLabs, [lumia-1520-mainline](https://github.com/KorelisLabs/lumia-1520-mainline): boot chain, hardware map and TrustZone findings for the 1520.
- Markynose (Mark Buchok), [lumia930-linux](https://github.com/Markynose/lumia930-linux): SMP through the stock UEFI parking mailboxes on the MSM8974 Lumias, which the power collapse also uses to resume, and the Lumia 930 hardware map and BootShim → lk1st chain.
- zh / hao (2314372037), [android_device_nokia_martini](https://github.com/2314372037/android_device_nokia_martini) and [android_kernel_nokia_martini](https://github.com/2314372037/android_kernel_nokia_martini): the first Android (LineageOS 17.1) booting on the Lumia 930; panel, speaker and vibrator wiring.
- Mainline4Lumia (Dominduchami), [lk2nd `martini-support`](https://github.com/Mainline4Lumia/lk2nd/tree/martini-support), and Android4Lumia (J0SH1X, sonic011gamer), [android_kernel_nokia_martini](https://github.com/Android4Lumia/android_kernel_nokia_martini): Lumia 930 lk and kernel work.
- sonic011gamer, Lumia-Drivers: the Windows driver packages the 930 firmware and Sensor Core settings come from.
- imbushuo (Bingxing Wang), [boot-shim](https://github.com/imbushuo/boot-shim) and the 930 lk; rickliu2000: Lumia930Pkg.
- msm8916-mainline, [lk2nd](https://github.com/msm8916-mainline/lk2nd).
- msm8974-mainline and postmarketOS.
- René Lergner (HeathCliff), [WPinternals](https://github.com/ReneLergner/WPinternals); AkariRiku and joaozittoo: the RM-1085 donor files; WOA-Project and the Legacy Portable Computing Wiki: unlock guides.
- Pierre-Hugues Husson (phhusson) and krazey: the open-source IMS stack, with parts by amikhasenko, ewan-xu (AEC3), Langsdorff and TrebleDroid.
- libqmi (freedesktop.org): the QMI definitions used to check the radio requests.
- NXP (Sylvain Fonteneau): the Android PN544 kernel driver. The mainline Linux authors of the tsl2772, ak8974 and TAS2552 drivers, used as references; STMicroelectronics: the lis3dh_acc driver used as a model.
- TeamWin, [TWRP](https://twrp.me).
- [Android4Lumia950](https://github.com/Android4Lumia950) (djokcho, EpicLPer, j0sh1x, sonic011gamer and the community): the Lumia 950/950 XL Android port and installer this project follows, and the 950 XL work reused here (modem bring-up, UIM bootstrap).
