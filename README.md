# Watch Battery

[![Release](https://img.shields.io/github/v/release/poluno4eff-sketch/WatchBattery?label=Release&color=3CE088)](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest)
[![Wear OS](https://img.shields.io/badge/Wear%20OS-3.0%2B-4285F4?logo=wearos&logoColor=white)](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest)
[![Offline](https://img.shields.io/badge/Permissions-Zero%20Internet%20%7C%20Zero%20Location%20%7C%20Zero%20Bluetooth-informational)](#privacy--permissions)
[![Support](https://img.shields.io/badge/Support-USDT%20(TRC--20)-26A17B)](#support)

**[Русская версия README →](README.ru.md)**

**Watch Battery** is a tiny (~824 KB), free, ad-free, **100% offline** Wear OS battery monitor and **1×1 home screen widget** for Android and Wear OS (Galaxy Watch, Pixel Watch, OnePlus Watch, TicWatch, etc.).

Built to solve two everyday Wear OS frustrations — **low-battery / full-charge alerts on your phone** (including Samsung **80–85% Battery Protection** pause detection) and a **clean 1×1 battery ring widget** on any Android phone, without draining your watch battery or asking for invasive permissions.

---

## Screenshots

| Watch (Wear OS) | Charged (Wear OS) | Phone Alerts & Thresholds | 1×1 Widget & Settings |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/watch-battery-en.png" width="180" alt="Wear OS battery ring" /> | <img src="screenshots/watch-charged-en.png" width="180" alt="Wear OS charged" /> | <img src="screenshots/phone-watch-en.png" width="210" alt="Phone alerts and thresholds" /> | <img src="screenshots/phone-settings-en.png" width="210" alt="1x1 widget and settings" /> |

---

## Key Features

- **1×1 circular battery ring widget:** crisp anti-aliased ring with live percentage, charging bolt / pause indicator, and 4 background styles (*Clear*, *Glass*, *Dark*, *Light*). Works on any Android phone (great for Pixel, Xiaomi, OnePlus, etc. paired with Galaxy Watch).
- **Custom low-battery thresholds:** choose any combination from 90% down to 10% (smart +5% hysteresis prevents duplicate alerts).
- **Full-charge & Samsung Battery Protection alerts:** notifies your phone when your watch hits **100%** or reaches the **80–85% Battery Protection** charging limit on Galaxy Watch.
- **Ultra-low watch battery impact:** adaptive polling (15 min by default, 5 min only right before your next threshold or at 95–99% charging), urgent delivery only on actual changes/alerts, and direct local sync over Wear OS Data Layer.
- **2-in-1 APK (~824 KB):** the Wear OS companion APK (`WatchBattery-1.0.0-watch.apk`) is bundled inside the phone app — open **Settings → Install / update on watch** to save it to Downloads and send it via *Wear Installer 2*, *WearLoad*, *Bugjaeger*, or ADB.
- **Auto-localized (English & Russian)** and **Light / Dark / AMOLED** themes.

---

## Privacy & Permissions

Watch Battery is **100% offline** and asks for **only one user permission**:
- `POST_NOTIFICATIONS` — to show low/full watch battery alerts on your phone.
- `RECEIVE_BOOT_COMPLETED` — to reschedule the widget and background checks after reboot.

**Zero** `INTERNET`, **zero** `LOCATION`, **zero** `BLUETOOTH`, **zero** `REQUEST_INSTALL_PACKAGES`, no accounts, no analytics, no ads.

---

## Download & Install

1. Download **`WatchBattery-1.0.0.apk`** from [GitHub Releases](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest) (you can also track updates automatically with **[Obtainium](https://github.com/ImranR98/Obtainium)**).
2. Install it on your Android phone.
3. Open **Settings → Install / update on watch** to save/share the bundled Wear OS APK to your watch (using *Wear Installer 2*, *WearLoad*, *Bugjaeger*, or `adb install`).
4. Add the **1×1 Watch Battery widget** from **Settings → + Add 1×1 widget**.

---

## Support

Watch Battery is completely free and ad-free. If it saves your watch from dying at the wrong moment and you'd like to buy the author a coffee:

- **USDT (TRC-20 / Tron network):**
  ```text
  TVPQiBg6y6hu8hYAScKifCxzUHHzq4d5K2
  ```

---

## License

Copyright © Alex (`poluno4eff`). **All Rights Reserved.**  
Free for personal use. Redistribution, modification, or commercial use without permission is prohibited.  
Contact: `poluno4eff@gmail.com`
