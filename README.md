# Привет! Я `enot6436-afk` 👋

Автор проектов для Android, Linux и HyperOS. Собираю кастомные ядра под реальное железо, инструменты и интерфейсы — и проверяю всё на живых устройствах.

## 🔥 Основной проект: ядро Kali NetHunter для Redmi Note 15 4G (`spinel`)

### ➡️ [github.com/enot6436-afk/spinel-nethunter-kernel](https://github.com/enot6436-afk/spinel-nethunter-kernel)

**Кастомное ядро Linux 6.12.69 (GKI) для Xiaomi Redmi Note 15 4G (`spinel`, код 2510DRA23E, MediaTek MT6789I / Helio G100 Ultra, платформа G99) с поддержкой Kali NetHunter Full и инъекцией внешнего USB Wi-Fi.**

Что внутри:
- **Kali NetHunter Full** на стоковой базе HyperOS 4.0.8.0 (Android 17): HID / BadUSB, USB-гаджеты, chroot и приложение NetHunter.
- **Инъекция USB Wi-Fi** (rt2870 / RT5370 `148f:5370`, rt2x00, ath9k_htc, mt76, rtl8xxxu) — проверена на реальном железе.
- **Сохранение KMI и CRC** для совместимости с вендорскими модулями MediaTek (`vendor_dlkm`).
- Готовый собранный `boot.img` (`prebuilt/nethunter-boot-v2.img`), полный `.config`, фрагменты конфигурации, скрипты сборки и проверки `KMI` / `Module.symvers`, а также готовый Magisk-модуль `rt2870_module.zip`.

Ключевые слова для поиска: Redmi Note 15 4G `2510DRA23E` `spinel` NetHunter kernel, Kali NetHunter Helio G100 Ultra / MT6789 / G99 GKI kernel, HyperOS 4 NetHunter, USB Wi-Fi injection Android kernel 6.12.

## 🧩 Другие публичные репозитории

- [empty-keyboard](https://github.com/enot6436-afk/empty-keyboard) — умная Android-клавиатура: RU/EN, офлайн-подсказки, свайп-ввод, темы.
- [desktop-animation](https://github.com/enot6436-afk/desktop-animation) — живой компаньон для рабочего стола Hyprland (QML).
- [Linux_bot](https://github.com/enot6436-afk/Linux_bot) — проект для Linux.

---

Полный список моих репозиториев: https://github.com/enot6436-afk?tab=repositories
