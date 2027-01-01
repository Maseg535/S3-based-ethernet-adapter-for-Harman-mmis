# S3 Ethernet Adapter for Harman MMIS

[Русский](#русский) · [English](#english)

This public repository contains firmware binaries and documentation only; it does not publish source code.

## Latest release · v0.1.1 connection-only (prerelease)

[Open release page and download counts](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/tag/v0.1.1-connection-only)

Choose **App-only** for an application update at offset 0x10000; it preserves NVS. Choose **Merged** for a clean install at offset 0x0; it can erase saved settings and BLE bonds.

| Board | App-only | Merged |
|---|---|---|
| Waveshare ESP32-S3 Zero, 4 MB | [Download BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-s3zero-app.bin) | [Download BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-s3zero-merged.bin) |
| ESP32-S3 N16R8, 16 MB | [Download BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-n16r8-app.bin) | [Download BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-n16r8-merged.bin) |


## Русский

Экспериментальный USB Ethernet адаптер на ESP32-S3 с Wi-Fi и BLE управлением. **Проверено в машине:** более ранняя сборка этой прошивки на плате Waveshare ESP32-S3 Zero работала с BMW CIC High в E90 (профиль D-Link DUB-E100 B1, сеть по USB в обе стороны, вход в Telnet через BLE-консоль). **Именно опубликованная здесь сборка в машине ещё не проверялась**, как и остальные USB-профили, плата N16R8 и другие головные устройства Harman.

### Что умеет эта сборка

- Четыре переключаемых USB Ethernet профиля: ASIX AX88172, AX88772, Netgear FA-120 и D-Link DUB-E100 B1.
- USB Ethernet транспорт, Wi-Fi и локальная маршрутизация/NAPT.
- BLE Nordic UART Service с текстовой консолью, диагностикой и настройками.
- BLE pairing со строгой аутентификацией и физическим подтверждением через BOOT.
- Локальные веб-страницы только для диагностики соединения: Overview, USB/Ethernet, Network, BLE и Connection events. Веб Telnet, веб FTP и веб-формы credentials/config в этой сборке отключены.
- Telnet через BLE-консоль и FTP через внешнее приложение остаются доступными; веб-клиент FTP в этот вариант не входит.
- Публичная сборка не содержит встроенных CIC credentials; включены строгая BLE-аутентификация и подтверждение через BOOT.

### Бинарники

| Плата | App-only BIN | Размер | SHA-256 | Merged BIN | Размер | SHA-256 |
|---|---|---:|---|---|---:|---|
| Waveshare S3 Zero, 4 MB Flash / 2 MB Quad PSRAM | [Скачать BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-s3zero-app.bin) | 1,133,808 B | `2ff26b9ea0529b52951c136cb471d27341d275d546f6b3f2fd4d2682d8e3b1dc` | [Скачать BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-s3zero-merged.bin) | 1,199,344 B | `cbc11dab5b8ccd13ffb62b5448c6ef0e2d129ea4f08793b5dfa2c301a7e3add0` |
| ESP32-S3 N16R8, 16 MB Flash / 8 MB Octal PSRAM | [Скачать BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-n16r8-app.bin) | 1,138,128 B | `c0ab7565bc5283d48b1fbb635d35d4124248c8f0c1cb40de97c8850700056d45` | [Скачать BIN](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/releases/download/v0.1.1-connection-only/cic-wireless-gateway-n16r8-merged.bin) | 1,203,664 B | `6fc195e2c544df380677e5f1c3e36aee79cac46d69bf18b62c20c515ea3830a0` |

Все четыре файла собраны из source revision `34269d0` (private repository) и прошли SHA256-проверку в закрытой CI. CI проверяет воспроизводимую сборку и host-тесты, но не заменяет проверку в машине.

Проверить все опубликованные файлы из корня репозитория:

```sh
sha256sum -c SHA256SUMS
```

### Прошивка

- **Обновление приложения:** прошить App-only BIN с offset `0x10000`. Существующие bootloader, partition table и NVS сохраняются.
- **Чистая установка:** прошить Merged BIN с offset `0x0`. Этот образ содержит bootloader и partition table, поэтому NVS и bonding могут быть очищены.
- После прошивки настройте устройство через BLE NUS. AP по умолчанию требует настройки пароля через BLE; веб-интерфейс для изменения конфигурации намеренно отключён.
- Перед подключением к MMIS проверьте enumeration, USB profile, IP-параметры и BLE связь на лабораторном стенде.

Профили USB содержат исторические идентификаторы совместимости; не все варианты проверены на физическом MMIS. Настраиваемые USB identity и сетевые параметры не означают автоматическую совместимость.

### Другие наши открытые проекты

- [eseries-cic-plugins-project](https://github.com/Maseg535/eseries-cic-plugins-project): Bluetooth, Android Auto, виджеты и стили карты для головного устройства BMW CIC, установка с флешки. Бета, есть [страница проекта](https://maseg535.github.io/eseries-cic-plugins-project/)
- [E90-and-e8x-DBC-mega-merge-project](https://github.com/Maseg535/E90-and-e8x-DBC-mega-merge-project): DBC-файл с сообщениями CAN для E90, E8x и E9x и [таблица с поиском](https://maseg535.github.io/E90-and-e8x-DBC-mega-merge-project/can_ids_reference.html)
- [c64x-emu](https://github.com/Maseg535/c64x-emu): симулятор сигнального процессора Texas Instruments C64x на C, с моделью DM642
- [pico2w-btstack-spp-notes](https://github.com/Maseg535/pico2w-btstack-spp-notes): практические заметки о Bluetooth Classic SPP на Raspberry Pi Pico 2 W

### Поддержка и лицензия

Сообщайте об ошибках и предлагайте сотрудничество через [GitHub Issues](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/issues).

Лицензия — [PolyForm Noncommercial 1.0.0](LICENSE.md): разрешено некоммерческое личное использование и встраивание в некоммерческие проекты с сохранением обязательного указания авторства и ссылки на репозиторий. Для коммерческого использования нужно отдельное разрешение. Чужие библиотеки в прошивке остаются под своими лицензиями: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## English

Experimental ESP32-S3 USB Ethernet adapter firmware with Wi-Fi and BLE control. **Tested in a car:** an earlier build of this firmware on a Waveshare ESP32-S3 Zero worked with the BMW CIC High in an E90 (D-Link DUB-E100 B1 profile, USB network traffic in both directions, Telnet login through the BLE console). **The exact build published here has not been tested in a car yet**, nor have the other USB profiles, the N16R8 board or other Harman head units.

### Features in this build

- Four selectable USB Ethernet profiles: ASIX AX88172, AX88772, Netgear FA-120, and D-Link DUB-E100 B1.
- USB Ethernet transport, Wi-Fi, local routing and NAPT.
- BLE Nordic UART Service text console, diagnostics, and configuration.
- Strict BLE pairing with physical BOOT confirmation.
- Local read-only connection pages: Overview, USB/Ethernet, Network, BLE, and Connection events. Web Telnet, Web FTP, and web credential/configuration forms are disabled.
- Telnet through the BLE console and FTP through an external client remain available; the browser FTP client is not part of this build.
- No built-in CIC credentials; open BLE access is disabled.

### Firmware files

The latest release page links directly to the app-only and merged BIN downloads for Waveshare ESP32-S3 Zero and ESP32-S3 N16R8. GitHub shows download counts beside each release asset. All four were built from source revision `34269d0` (private repository). Our private CI passed host tests and all board/web-variant builds. This does not replace a test in a car.

Verify downloads from the repository root:

```sh
sha256sum -c SHA256SUMS
```

### Flashing

- **Application update:** flash the App-only BIN at offset `0x10000`; the existing bootloader, partition table, and NVS remain in place.
- **Fresh install:** flash the Merged BIN at offset `0x0`. It includes the bootloader and partition table, so NVS and BLE bonds may be erased.
- Configure the device through BLE NUS after flashing. The AP password must be set through BLE; web configuration is disabled in this variant.
- Verify enumeration, USB profile, IP settings, and BLE on a bench before connecting to an MMIS.

USB profile IDs are historical compatibility references, and not every profile has been physically tested with MMIS. Configurable USB identity and network settings do not guarantee compatibility.

### Our other public projects

- [eseries-cic-plugins-project](https://github.com/Maseg535/eseries-cic-plugins-project): Bluetooth, Android Auto, widgets and map styles for the BMW CIC head unit, installed from a USB stick. Beta, with a [project page](https://maseg535.github.io/eseries-cic-plugins-project/)
- [E90-and-e8x-DBC-mega-merge-project](https://github.com/Maseg535/E90-and-e8x-DBC-mega-merge-project): DBC file with the CAN messages of E90, E8x and E9x, and a [table to search in](https://maseg535.github.io/E90-and-e8x-DBC-mega-merge-project/can_ids_reference.html)
- [c64x-emu](https://github.com/Maseg535/c64x-emu): simulator of the Texas Instruments C64x signal processor in C, with a model of the DM642
- [pico2w-btstack-spp-notes](https://github.com/Maseg535/pico2w-btstack-spp-notes): practical notes on Bluetooth Classic SPP with the Raspberry Pi Pico 2 W

### Support and license

For issues and collaboration proposals, use [GitHub Issues](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/issues).

License: [PolyForm Noncommercial 1.0.0](LICENSE.md). Personal noncommercial use and embedding in noncommercial projects are permitted with the required attribution and repository link. Commercial use requires separate permission. Libraries of others inside the firmware keep their own licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
