# S3 Ethernet Adapter for Harman MMIS

[Русский](#русский) · [English](#english)

This public repository contains firmware binaries and documentation only; it does not publish source code.

## Русский

Экспериментальный USB Ethernet адаптер на ESP32-S3 с Wi-Fi и BLE управлением. **Совместимость именно с Harman MMIS пока не подтверждена аппаратно.** Успешная USB enumeration и совпадение VID/PID не доказывают работу IP-сервисов головного устройства.

### Что умеет эта сборка

- Четыре переключаемых USB Ethernet профиля: ASIX AX88172, AX88772, Netgear FA-120 и D-Link DUB-E100 B1.
- USB Ethernet транспорт, Wi-Fi и локальная маршрутизация/NAPT.
- BLE Nordic UART Service с текстовой консолью, диагностикой и настройками.
- BLE pairing со строгой аутентификацией и физическим подтверждением через BOOT.
- Локальные веб-страницы только для диагностики соединения: Overview, USB/Ethernet, Network, BLE и Connection events. Веб Telnet, веб FTP и веб-формы credentials/config в этой сборке отключены.
- Telnet через BLE-консоль и FTP через внешнее приложение остаются доступными; веб-клиент FTP в этот вариант не входит.
- Публичная сборка не содержит встроенных CIC credentials и отключённого BLE pairing.

### Бинарники

| Плата | App-only BIN | Размер | SHA-256 | Merged BIN | Размер | SHA-256 |
|---|---|---:|---|---|---:|---|
| Waveshare S3 Zero, 4 MB Flash / 2 MB Quad PSRAM | [Скачать](firmware/waveshare-s3-zero-4mb/cic-wireless-gateway-connection-only-app.bin) | 1,133,808 B | `2ff26b9ea0529b52951c136cb471d27341d275d546f6b3f2fd4d2682d8e3b1dc` | [Скачать](firmware/waveshare-s3-zero-4mb/cic-wireless-gateway-connection-only-merged.bin) | 1,199,344 B | `cbc11dab5b8ccd13ffb62b5448c6ef0e2d129ea4f08793b5dfa2c301a7e3add0` |
| ESP32-S3 N16R8, 16 MB Flash / 8 MB Octal PSRAM | [Скачать](firmware/esp32s3-n16r8/cic-wireless-gateway-connection-only-app.bin) | 1,138,128 B | `c0ab7565bc5283d48b1fbb635d35d4124248c8f0c1cb40de97c8850700056d45` | [Скачать](firmware/esp32s3-n16r8/cic-wireless-gateway-connection-only-merged.bin) | 1,203,664 B | `6fc195e2c544df380677e5f1c3e36aee79cac46d69bf18b62c20c515ea3830a0` |

Все четыре файла собраны из source revision [`34269d0`](https://github.com/Maseg535/S3-usb-ethernet-emu-for-cic/commit/34269d07c867a56cb3179ea678489da72f23a872) и прошли SHA256-проверку в CI [run 52723226014](https://github.com/Maseg535/S3-usb-ethernet-emu-for-cic/actions/runs/52723226014). CI проверяет воспроизводимую сборку и host-тесты, но не подтверждает аппаратную совместимость с Harman MMIS.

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

### Поддержка и лицензия

Сообщайте об ошибках и предлагайте сотрудничество через [GitHub Issues](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/issues) или по email владельца из его GitHub профиля.

Лицензия — [PolyForm Noncommercial 1.0.0](LICENSE.md): разрешено некоммерческое личное использование и встраивание в некоммерческие проекты с сохранением обязательного указания авторства и ссылки на репозиторий. Для коммерческого использования нужно отдельное разрешение.

## English

Experimental ESP32-S3 USB Ethernet adapter firmware with Wi-Fi and BLE control. **Hardware compatibility with Harman MMIS has not yet been confirmed.** USB enumeration or a matching VID/PID does not establish that the head unit's IP services work.

### Features in this build

- Four selectable USB Ethernet profiles: ASIX AX88172, AX88772, Netgear FA-120, and D-Link DUB-E100 B1.
- USB Ethernet transport, Wi-Fi, local routing and NAPT.
- BLE Nordic UART Service text console, diagnostics, and configuration.
- Strict BLE pairing with physical BOOT confirmation.
- Local read-only connection pages: Overview, USB/Ethernet, Network, BLE, and Connection events. Web Telnet, Web FTP, and web credential/configuration forms are disabled.
- Telnet through the BLE console and FTP through an external client remain available; the browser FTP client is not part of this build.
- No built-in CIC credentials; open BLE access is disabled.

### Firmware files

The table above lists direct app-only and merged BIN downloads for Waveshare ESP32-S3 Zero and ESP32-S3 N16R8. All four were built from source revision [`34269d0`](https://github.com/Maseg535/S3-usb-ethernet-emu-for-cic/commit/34269d07c867a56cb3179ea678489da72f23a872). CI run [52723226014](https://github.com/Maseg535/S3-usb-ethernet-emu-for-cic/actions/runs/52723226014) passed host tests and all board/web-variant builds. This does not confirm physical Harman MMIS compatibility.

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

For issues and collaboration proposals, use [GitHub Issues](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis/issues) or the owner's email address listed on their GitHub profile.

License: [PolyForm Noncommercial 1.0.0](LICENSE.md). Personal noncommercial use and embedding in noncommercial projects are permitted with the required attribution and repository link. Commercial use requires separate permission.
