<img width="500" height="160" alt="BestGSI" src="https://github.com/user-attachments/assets/21aff85d-df2c-4b6b-a1e5-5daa595e76c8" />

![Android Version](https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android)
![Architecture](https://img.shields.io/badge/Architecture-arm64--ab-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Stable-success?style=for-the-badge)

# BestGSI

A custom Android 17 (arm64-ab) GSI built for everyday use: a redesigned one-panel Quick Settings and shade, the Launcher-BestGSI home screen, a duress wipe, a debloated app set, and fixes for common GSI boot problems.

[Screenshots](#screenshots)

## Features

### One-panel Quick Settings and shade
- **One swipe, full panel** — no two-stage QQS; the whole shade opens at once.
- **Unified tile grid** — fixed 4 columns, uniform tiles with icon, name and status, Sound tile, 12 tiles by default and a **show more / show fewer** footer; edit mode keeps your order.
- **Notifications inside the panel** — notification cards sit under the tiles, are expandable, can all be dismissed, and match the panel theme.
- **New panel look** — dark monospace theme, restyled header (time, date, battery, carrier, gear), brightness/volume slider mode switch, ringer mode button, restyled Internet and Bluetooth dialogs.
- **Preinstalled system tiles** — Screenshot and MobileData tiles are included as platform apps.
- Carrier text hides when no SIM is inserted, and waking the screen does not open the panel.

### [Launcher-BestGSI](https://github.com/amintum/Launcher-BestGSI)
- **Omarchy-style home screen** with all 23 themes and their wallpapers, plus community themes.
- **Lot of Widgets**

### Security and lock screen
- **Duress PIN / password** — set a second credential in Settings › Duress PIN; entering it at the lock screen wipes the device instead of unlocking it.
- **Screenshots in protected apps** — a switch in Display settings lets screenshots, screen recording and mirroring work in `FLAG_SECURE` apps, with matching WindowManager and SurfaceFlinger patches.

### Out of the box
- **No first-boot setup wizard** — the GSI boots into a ready system with Wi-Fi and location off, dark theme, gesture navigation and en-US defaults.
- [**Tuff Browser**](https://github.com/amintum/Tuff-Browser) preinstalled as a system app.
- **Debloated**
- BestGSI boot animation, cosmic default wallpaper, BestGSI "About device" page, hidden gesture navigation pill, no Easter egg.

### Booting and device support
- **FRP boot loop fix** — `PersistentDataBlockService` is skipped when the device advertises a FRP block that `system_server` cannot open.
- TrebleDroid compatibility patches for older vendor partitions and kernels: BPF-less kernels, VNDK 28/29, legacy audio/camera/fingerprint HALs, SELinux and policy fixes, and more.

### Tests
Tested booting on a MediaTek MT8768 (kernel 4.19) and a MediaTek MT6768 (kernel 4.14). Probably boots on other devices with newer kernels too.

## Repository layout
- `patches/` — all patches at one place: `trebledroid/`, `trebledroid-staging/` and `personal/`, applied with `patches/apply-patches.sh`. `patches/mapping.csv` lists every patch with its author, origin and status.
- `bestgsi-patches/` — BestGSI's own patches only, plus the boot animation and MTK connsys rc.

## Screenshots

| | |
|---|---|
| <img src="screenshots/launcher-home.jpg" width="300"><br>Launcher-BestGSI — Christmas theme | <img src="screenshots/launcher-widgets.png" width="300"><br>Launcher-BestGSI — widgets |
| <img src="screenshots/launcher-monochrome.png" width="300"><br>Launcher-BestGSI — monochrome widgets | <img src="screenshots/app-drawer.png" width="300"><br>App drawer |
| <img src="screenshots/quick-settings-brightness.png" width="300"><br>Quick Settings — brightness slider | <img src="screenshots/quick-settings-volume.png" width="300"><br>Quick Settings — volume slider |
| <img src="screenshots/lock-screen.png" width="300"><br>Lock screen | <img src="screenshots/about-device.png" width="300"><br>About device |

## Credits

**BestGSI is built on the work of many people. Huge thanks to all of them.**

### LineageOS
The entire [LineageOS](https://github.com/LineageOS) team and community — the base system, apps, build system and years of device and GSI work. BestGSI would not exist without it.

### Upstream projects and people
- [TrebleDroid](https://github.com/TrebleDroid) and [Pierre-Hugues Husson (phhusson)](https://github.com/phhusson) — the GSI compatibility patches this project builds on.
- [Phhusson's Treble App](https://github.com/phhusson/treble_app) and its contributors — the base for the GSI settings app.
- [OmaLauncher by Simon Schubert](https://github.com/SimonSchubert)
- [Omarchy](https://github.com/omacom/omarchy), [omarchy-widgets](https://github.com/SimonSchubert/omarchy-widgets)

### Patch authors and contributors
These developers wrote the patches used in this GSI:

- **Amintum** ([amintum](https://github.com/amintum)) — BestGSI maintainer
- [3Rr0rExE404](https://github.com/3Rr0rExE404)
- [MisterZtr](https://github.com/MisterZtr)
- [Pierre-Hugues Husson](https://github.com/phhusson)
- [Christopher A. Williamson](https://github.com/cawilliamson)
- [Andy CrossGate Yan](https://github.com/AndyCGYan)
- [Langsdorff](https://github.com/clangsdorff)
- [Peter Cai](https://github.com/PeterCxy)
- [Doze-off](https://github.com/Doze-off)
- [Alberto Ponces](https://github.com/ponces)
- [ChonDoit](https://github.com/ChonDoit)
- [mytja](https://github.com/mytja)
- [Huy Hoang](https://github.com/boydaihungst)
- [Paul Keith](https://github.com/javelinanddart)
- [Luca Stefani](https://github.com/luca020400)
- [Christian Hoffmann](https://github.com/chrmhoffmann)
- [Andreas Schneider](https://github.com/cryptomilk)
- [danielzhang130](https://github.com/danielzhang130)
- [mkadrlik](https://github.com/mkadrlik)
- [rmp22](https://github.com/rmp22)
- [ironydelerium](https://github.com/ironydelerium)
- [wbs306](https://github.com/wbs306)
- [koron393](https://github.com/koron393)
- [TogoFire](https://github.com/TogoFire)
- [Hikari-no-Tenshi](https://github.com/Hikari-no-Tenshi)
- [0xALUCARD](https://github.com/0xALUCARD)
- [TBM13](https://github.com/TBM13)
- [DerTeufel](https://github.com/DerTeufel)
- [ExactExampl](https://github.com/ExactExampl)
- [electimon](https://github.com/electimon)
- [Iceows](https://github.com/Iceows)
- [Nazim N](https://github.com/naz664)
- ahnet-69
- Artem Borisov
- Isaac Chen
- Jonathon Fitch
- Manikanta Kanamarlapudi
- Michael Bestas
- Nazar Bilinskyi
- Peng Zhu
- Raphael Mounier
- WUKAWL
- harvey186

(if your patch is included but name is not listed, submit a pull request to add it. Thank You.)
