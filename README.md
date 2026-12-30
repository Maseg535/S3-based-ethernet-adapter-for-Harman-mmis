# S3 Ethernet Adapter for Harman MMIS

[Русский](#русский) · [English](#english)

This public repository is the **binary and documentation distribution** for an ESP32-S3 USB Ethernet adapter project. It intentionally contains no source code.

## Русский

### О проекте

Прошивка предназначена для экспериментов с беспроводным Ethernet адаптером на ESP32-S3 и головными устройствами Harman MMIS. Она предоставляет USB Ethernet эмуляцию, Wi-Fi и BLE консоль для локальной настройки и диагностики.

**Совместимость с Harman MMIS пока не подтверждена аппаратно.** Совпадение USB VID/PID и успешная USB enumeration сами по себе не доказывают работу сетевых сервисов. До отдельного аппаратного тестирования устройство следует считать экспериментальным.

### Функции запланированной публичной сборки

- Одна прошивка с четырьмя переключаемыми USB Ethernet профилями: ASIX AX88172, AX88772, Netgear FA-120 и D-Link DUB-E100 B1.
- USB Ethernet транспорт с ограниченными очередями.
- Локальная Wi-Fi сеть; настройки IP и маршрутизации меняются через BLE.
- Nordic UART Service (NUS) с текстовой консолью и диагностикой.
- BLE pairing с физическим разрешением через BOOT и строгой аутентификацией.
- Веб-страницы только для подключения: dashboard, проверка сети и сведения об устройстве. В этом варианте нет Web Telnet и Web FTP.
- Настройки сохраняются в NVS; BLE остаётся каналом восстановления при проблемах с Wi-Fi.

### Прошивка

Публичный безопасный бинарник connection-only ещё не приложен. Текущие доступные app-only файлы являются приватными лабораторными сборками с отключённой строгой BLE-защитой и встроенными профилями CIC. Они намеренно не публикуются здесь. GitHub Actions для новой безопасной конфигурации сейчас завершается до старта шагов runner и не создаёт firmware artifacts.

После получения проверенной сборки в этом репозитории появятся прямые файлы `.bin` для Waveshare ESP32-S3 Zero (4 MB Flash, 2 MB Quad PSRAM) и ESP32-S3 N16R8 (16 MB Flash, 8 MB Octal PSRAM), а также SHA-256 и инструкции. Бинарник приложения обычно прошивается с offset `0x10000`; merged BIN — с `0x0`. Для обновления приложения с сохранением NVS используйте app-only образ и существующую partition table. Для чистой установки merged BIN может стереть NVS.

### Использование и поддержка

Репозиторий содержит только бинарники и описание. Не используйте тестовую сборку на публичной или недоверенной сети и не считайте её доказательством совместимости с автомобилем.

Вопросы, сообщения об ошибках и предложения по сотрудничеству — через [GitHub Issues](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/issues) или по адресу электронной почты владельца, указанному в его GitHub профиле.

Лицензия: [PolyForm Noncommercial 1.0.0](LICENSE.md). Для некоммерческого использования и включения в некоммерческие проекты сохраняйте указание авторства и ссылку на этот репозиторий. Для коммерческого использования требуется отдельное разрешение автора.

## English

### About

This repository is the **binary and documentation distribution** for an ESP32-S3 wireless USB Ethernet adapter project. It intentionally contains no source code.

The firmware is intended for experiments with Harman MMIS head units. **Hardware compatibility with Harman MMIS has not yet been confirmed.** Matching a USB VID/PID or enumerating successfully does not prove that network services work. Treat the device as experimental until it passes a dedicated hardware test.

### Planned public build features

- One firmware with four selectable USB Ethernet profiles: ASIX AX88172, AX88772, Netgear FA-120, and D-Link DUB-E100 B1.
- USB Ethernet transport with bounded queues.
- Local Wi-Fi networking, configured through BLE.
- Nordic UART Service (NUS) text console and diagnostics.
- BLE pairing with physical BOOT authorization and strict authentication.
- Connection-only web pages: dashboard, network checks, and device information. No Web Telnet or Web FTP in this variant.
- NVS configuration storage; BLE remains available for recovery when Wi-Fi is misconfigured.

### Firmware downloads

The public-safe connection-only firmware binary is not attached yet. The currently available app-only files are private lab builds with strict BLE protections disabled and built-in CIC credential profiles. They are intentionally withheld. GitHub Actions for the new safe configuration currently exits before runner steps start, so it has not produced firmware artifacts.

Once a verified build is available, this repository will contain direct `.bin` files for Waveshare ESP32-S3 Zero (4 MB Flash, 2 MB Quad PSRAM) and ESP32-S3 N16R8 (16 MB Flash, 8 MB Octal PSRAM), plus SHA-256 checksums and flashing instructions. The application-only image normally uses offset `0x10000`; a merged image uses `0x0`. Use app-only firmware with the existing partition table to preserve NVS. A merged image may erase NVS during a clean installation.

### Contact

Use [GitHub Issues](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/issues) for questions, bug reports, or collaboration proposals, or contact the owner at the email address listed on their GitHub profile.

License: [PolyForm Noncommercial 1.0.0](LICENSE.md). Noncommercial use and embedding in noncommercial projects are permitted under the license; retain attribution and a link to this repository. Commercial use requires a separate grant from the licensor.
