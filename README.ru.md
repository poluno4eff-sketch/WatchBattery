# Заряд часов (Watch Battery)

[![Release](https://img.shields.io/github/v/release/poluno4eff-sketch/WatchBattery?label=Release&color=3CE088)](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest)
[![Wear OS](https://img.shields.io/badge/Wear%20OS-3.0%2B-4285F4?logo=wearos&logoColor=white)](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest)
[![Offline](https://img.shields.io/badge/Разрешения-Без%20интернета%20и%20геолокации-informational)](#приватность-и-разрешения)
[![Support](https://img.shields.io/badge/Поддержать-CloudTips-FFDD2D?logo=buymeacoffee&logoColor=black)](https://pay.cloudtips.ru/p/29909eac)

**[English README →](README.md)**

**Заряд часов (Watch Battery)** — сверхлёгкое (~824 КБ), бесплатное и **полностью офлайн-приложение** для контроля заряда часов **Wear OS** (Galaxy Watch, Pixel Watch, OnePlus Watch, TicWatch и др.) с простым **виджетом `1×1`** и уведомлениями на телефон.

---

## Возможности

- **Компактный виджет `1×1`:** аккуратное кольцо заряда с процентом, индикатором зарядки / паузы и 4 стилями фона (*Прозрачный*, *Стекло*, *Тёмный*, *Светлый*). Работает на любых Android-смартфонах (включая Pixel, Xiaomi, OnePlus в паре с Galaxy Watch).
- **Гибкие пороги уведомлений:** выбор любых значений от 90% до 10% с умным гистерезисом +5% без повторных срабатываний.
- **Уведомление о полной зарядке и «Защите батареи» Samsung (80–85%):** оповещает, когда часы зарядились до 100% или дошли до лимита зарядки.
- **Бережное энергопотребление на часах:** адаптивный опрос (раз в 15 минут, и раз в 5 минут только перед ближайшим порогом или на 95–99% зарядки), прямая локальная передача по Wear OS Data Layer.
- **APK «2 в 1» (~824 КБ):** часовой APK уже встроен внутрь — откройте **Настройки → Установить на часы**, чтобы сохранить файл в «Загрузки» и отправить его через *WearLoad*, *Wear Installer 2*, *Bugjaeger* или ADB.
- **Автоматический язык (русский / английский)** и темы **Авто / Светлая / Тёмная / AMOLED**.

---

## Приватность и разрешения

Приложение **на 100% офлайн** и запрашивает только уведомления:
- `POST_NOTIFICATIONS` — показ уведомлений о низком и полном заряде часов.
- `RECEIVE_BOOT_COMPLETED` — восстановление виджета и фоновых проверок после перезагрузки.

**Нет** разрешений `INTERNET`, `LOCATION`, `BLUETOOTH` и `REQUEST_INSTALL_PACKAGES`. Без рекламы, трекеров и аккаунтов.

---

## Установка

1. Скачайте **`WatchBattery-1.0.0.apk`** со страницы [GitHub Releases](https://github.com/poluno4eff-sketch/WatchBattery/releases/latest) (поддерживается автообновление через **[Obtainium](https://github.com/ImranR98/Obtainium)**).
2. Установите на телефон.
3. В приложении откройте **Настройки → Установить на часы**, сохраните встроенный APK для Wear OS и отправьте на часы через *WearLoad*, *Wear Installer 2*, *Bugjaeger* или ADB.
4. Добавьте виджет через **Настройки → + Виджет 1×1**.

---

## Поддержать проект

Приложение полностью бесплатное и без рекламы. Если оно экономит вам время и нервы — можно угостить автора кофе:

- **[Поддержать через CloudTips (СБП / карты РФ)](https://pay.cloudtips.ru/p/29909eac)**
- **USDT (TRC-20 / сеть Tron):**
  ```text
  TVPQiBg6y6hu8hYAScKifCxzUHHzq4d5K2
  ```

---

## Лицензия

Copyright © Alex (`poluno4eff`). **Все права защищены (All Rights Reserved).**  
Бесплатно для личного использования.  
Контакт: `poluno4eff@gmail.com`
