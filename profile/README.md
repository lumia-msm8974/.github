# Android for the Nokia Lumia 1520 and 930

Unofficial LineageOS 18.1 (Android 11) for the two Nokia Lumia phones built on the Qualcomm Snapdragon 800
(MSM8974). These phones have no Android bootloader: Android starts from the Windows Phone boot manager through
BootShim and lk1st, and an installer for Windows and Linux sets the whole chain up.

| | Lumia 1520 (`bandit`) | Lumia 930 (`martini`) |
|---|---|---|
| Latest build | [2026-12-28](https://github.com/lumia-msm8974/android_device_nokia_bandit/releases/latest) | [2026-12-28](https://github.com/lumia-msm8974/android_device_nokia_martini/releases/latest) |
| Status, guide and known issues | [giannoccarol.github.io/roms/lumia-1520](https://giannoccarol.github.io/roms/lumia-1520/) | [giannoccarol.github.io/roms/lumia-930](https://giannoccarol.github.io/roms/lumia-930/) |
| Tested on | RM-937 | RM-1045 |
| TWRP | [3.7.0_9-2](https://github.com/lumia-msm8974/android_device_nokia_bandit/releases/tag/twrp-bandit-20261212) | [3.7.0_9-2](https://github.com/lumia-msm8974/android_device_nokia_martini/releases/tag/twrp-martini-20261212) |
| Updates from the phone | from build 2026-11-25 | from build 2026-11-26 |

- **Installer:** [bandit-installer 0.3.5](https://github.com/lumia-msm8974/bandit-installer/releases/latest), for both
  phones, with its [guide](https://github.com/lumia-msm8974/bandit-installer/blob/main/docs/GUIDE.md)
  ([italiano](https://github.com/lumia-msm8974/bandit-installer/blob/main/docs/GUIDA.md)).
- **Telegram:** [Android Port Nokia 1520/930](https://t.me/Android_Port_Nokia_1520_930), for news, questions and
  reports.

The builds are experimental: userdebug, SELinux enforcing, apps signed with private keys, security patch of February 2024.

## What works

On both phones, with the build of 2026-12-04:

- boot through the UEFI, BootShim and lk1st, with a fastboot menu on the screen;
- display, touch and double tap to wake, all four CPU cores;
- Wi-Fi, Bluetooth, NFC;
- SIM, LTE data, SMS, calls with the earpiece and the microphone (on the 1520 the other side hears the voice a
  little low);
- rear and front cameras, photos and video, autofocus and LED flash; rear video in 4K at 30 fps and 1080p at
  60 fps;
- video playback with hardware decoding;
- GPS with a satellite fix;
- accelerometer, gyroscope, magnetometer, light and proximity sensors;
- loudspeaker, charging (also Qi wireless), ADB;
- updates from *Settings > System > Updater*, with no PC.

Also on the Lumia 1520: the capacitive keys with their backlight, the camera button, headset jack detection,
microSD (also as adoptable storage) and the performance profiles of the Lumia settings app. Also on the Lumia 930:
vibration, and the Arco camera app in the ROM.

## Not working yet

- Deep sleep, on both: the CPU powers down between wakeups, but standby still drains the battery faster than on
  Windows.
- Lumia 1520: the voice in videos is low and noisy.
- Lumia 930: VoLTE; a SIM inserted with the phone on is read only after a restart.

The page of each phone has the full list, with what still waits for reports from other phones and models.

## Install

The install **erases Windows and everything on the phone**. Going back needs a Windows FFU image.

1. Unlock the bootloader with [WPinternals](https://github.com/ReneLergner/WPinternals) (Windows only).
2. Download the [installer](https://github.com/lumia-msm8974/bandit-installer/releases/latest) and put the ROM zip
   of your phone with its `SHA256SUMS` in the `rom` folder. The installer downloads TWRP by itself and starts it
   in RAM.
3. Follow the [guide](https://github.com/lumia-msm8974/bandit-installer/blob/main/docs/GUIDE.md): backup, boot
   chain, Android partitions, ROM. On the Lumia 930 the steps are run one at a time from the advanced tools.

Later builds install from the phone with the Updater. Builds older than 2026-11-25 (1520) or 2026-11-26 (930)
update with TWRP sideload, no wipe.

**If the phone stays on the battery screen** after a restart with the cable connected: unplug the cable and press
only the power key. It happened with a nearly full battery on builds before 2026-12-04 and with TWRP images before
3.7.0_9-2; update both.

## Repositories

| Repository | What it is |
|---|---|
| [android_device_nokia_bandit](https://github.com/lumia-msm8974/android_device_nokia_bandit) | Lumia 1520 device tree (`lineage-18.1`) and TWRP tree (`twrp-9.0`); ROM and TWRP releases |
| [android_device_nokia_martini](https://github.com/lumia-msm8974/android_device_nokia_martini) | Lumia 930 device tree (`lineage-18.1`) and TWRP tree (`twrp-9.0`); ROM and TWRP releases |
| [android_vendor_nokia_bandit](https://github.com/lumia-msm8974/android_vendor_nokia_bandit) | Lumia 1520 vendor tree |
| [android_vendor_nokia_martini](https://github.com/lumia-msm8974/android_vendor_nokia_martini) | Lumia 930 vendor tree |
| [android_device_oppo_msm8974-common](https://github.com/lumia-msm8974/android_device_oppo_msm8974-common) | MSM8974 common tree shared by both phones (branch `lineage-18.1-lumia`) |
| [android_kernel_nokia_msm8974](https://github.com/lumia-msm8974/android_kernel_nokia_msm8974) | Kernel 3.4 for both phones, based on LineageOS `android_kernel_oppo_msm8974` (branches `lineage-18.1-bandit`, `lineage-18.1-martini`) |
| [android_packages_apps_LumiaParts](https://github.com/lumia-msm8974/android_packages_apps_LumiaParts) | Device settings: performance profiles, double tap to wake, capacitive keys |
| [lk2nd](https://github.com/lumia-msm8974/lk2nd) | lk2nd with lk1st for the two Lumias (branches `bandit` and `martini`) |
| [bandit-manifests](https://github.com/lumia-msm8974/bandit-manifests) | Local manifest to build Android for the Lumia 1520, with the framework, Wi-Fi, build, Updater and Camera2 patches |
| [martini-manifests](https://github.com/lumia-msm8974/martini-manifests) | Local manifest to build Android for the Lumia 930, with the same patches |
| [bandit-installer](https://github.com/lumia-msm8974/bandit-installer) | Installer for Windows and Linux, for both phones: backup, boot chain, partitions, ROM |

To build from source, start from the manifests repository of your phone: its README has the `repo` commands.

Maintained by [Lorenzo Giannoccaro](https://github.com/giannoccarol). The Lumia 950 XL port (Android 16) lives
on [its own page](https://giannoccarol.github.io/roms/lumia-950-xl/).

## Credits

This work stands on other people's work; each repository lists what it uses in detail.

- [LineageOS](https://github.com/LineageOS) and [TheMuppets](https://github.com/TheMuppets): the msm8974 kernel, the OnePlus One (bacon) and msm8974-common trees and blobs this port starts from, and the legacy NXP NFC stack.
- KorelisLabs, [lumia-1520-mainline](https://github.com/KorelisLabs/lumia-1520-mainline): boot chain, hardware map and TrustZone findings for the 1520.
- Markynose (Mark Buchok), lumia930-linux (the repository is no longer online): SMP through the stock UEFI parking mailboxes on the MSM8974 Lumias, which the power collapse also uses to resume, and the Lumia 930 hardware map and BootShim → lk1st chain.
- zh / hao (2314372037), [android_device_nokia_martini](https://github.com/2314372037/android_device_nokia_martini) and [android_kernel_nokia_martini](https://github.com/2314372037/android_kernel_nokia_martini): the first Android (LineageOS 17.1) booting on the Lumia 930; panel, speaker and vibrator wiring.
- Mainline4Lumia (Dominduchami), [lk2nd `martini-support`](https://github.com/Mainline4Lumia/lk2nd/tree/martini-support), and Android4Lumia (J0SH1X, sonic011gamer), [android_kernel_nokia_martini](https://github.com/Android4Lumia/android_kernel_nokia_martini): Lumia 930 lk and kernel work.
- sonic011gamer, Lumia-Drivers: the Windows driver packages the 930 firmware and Sensor Core settings come from.
- imbushuo (Bingxing Wang), [boot-shim](https://github.com/imbushuo/boot-shim) and the 930 lk; rickliu2000: Lumia930Pkg.
- msm8916-mainline, [lk2nd](https://github.com/msm8916-mainline/lk2nd).
- msm8974-mainline and postmarketOS.
- René Lergner (HeathCliff), [WPinternals](https://github.com/ReneLergner/WPinternals); AkariRiku and joaozittoo: the RM-1085 donor files; WOA-Project and the Legacy Portable Computing Wiki: unlock guides.
- Pierre-Hugues Husson (phhusson) and krazey: the open-source IMS stack, with parts by amikhasenko, ewan-xu (AEC3), Langsdorff and TrebleDroid.
- libqmi (freedesktop.org): the QMI definitions used to check the radio requests.
- Dávid Balatoni ([balcsida](https://github.com/balcsida)): VoLTE work on the 930, and the binder, swap and charger changes from his LineageOS 23.2 port. Tim Chen, Linux [`d23da150a37c`](https://github.com/torvalds/linux/commit/d23da150a37c): counting the reclaimable objects of the filesystems without locks.
- NXP (Sylvain Fonteneau): the Android PN544 kernel driver. The mainline Linux authors of the tsl2772, ak8974 and TAS2552 drivers, used as references; STMicroelectronics: the lis3dh_acc driver used as a model.
- TeamWin, [TWRP](https://twrp.me).
- [Android4Lumia950](https://github.com/Android4Lumia950) (djokcho, EpicLPer, j0sh1x, sonic011gamer and the community): the Lumia 950/950 XL Android port and installer this project follows, and the 950 XL work reused here (modem bring-up, UIM bootstrap).
