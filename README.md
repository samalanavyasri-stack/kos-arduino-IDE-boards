# KOS ARDUINO LAB — Board Packages

Teacher-maintained board catalogue for the **KOS ARDUINO LAB** Android app by KOS ROBO LABS.

## Priority boards
- **NodeMCU 1.0 (ESP-12E Module)** (ESP8266, 4 MB flash; Arduino core board ID `nodemcuv2`)
- **DOIT ESP32 DEVKIT V1** (classic ESP32, commonly 4 MB flash; PlatformIO board ID `esp32doit-devkit-v1`)

The existing **UNO R3, Nano, Mega 2560 AVR toolchain remains built in**. ESP boards are **planned** as optional, installable packages.

## Current status
`boards.json` publishes the board profiles, **not finished compiler packages**. An ESP board cannot be compiled or flashed by merely selecting a profile. Each board needs a tested Android-compatible/offline compiler, runtime/core, linker, libraries, and ESP ROM serial uploader. Do not label ESP compilation or upload as working until validated on a real Android device and physical board.

## Distribution process
1. Build an Android-compatible offline board package from appropriately licensed upstream sources; keep its manifest, toolchain and uploader aligned.
2. Test Blink, Wi-Fi examples, error handling and real USB OTG flash on target tablets.
3. Publish a versioned archive through a GitHub Release and verify its SHA-256.
4. Update `boards.json` fields `status`, `package_url`, `package_sha256`, and `package_bytes`.
5. Students download a supported package once and use it offline. No student-facing GitHub settings or storage permissions.

Never point a package at desktop Linux/Windows compiler binaries. The board catalogue is not an arbitrary-code execution source; only trusted verified packages should be installed. School device management policies can still block USB authorisation.

## Notes
- DOIT ESP32 DEVKIT V1 variants may use 30 or 38 pins and CP210x/CH340 USB serial bridges. Verify physical variant before pinout/upload.
- Boot/reset: offer automatic DTR/RTS where supported with a manual BOOT/EN fallback.
- Default flash transfer speed: 115200 baud initially; higher speeds only after device verification.
- `boards.json` schema version 1 is informational; clients must validate every entry and ignore unsupported statuses.
