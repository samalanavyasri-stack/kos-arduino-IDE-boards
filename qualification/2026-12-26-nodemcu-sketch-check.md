# NodeMCU 1.0 ESP-12E qualification — 2026-12-26

## Physical Android result
The separate KOS ESP8266 CHECK 0.1 diagnostic passed on an ARM64 Android 16 (API 36) phone: C++ frontend exit 0, assembler exit 0, linker exit 0, valid Xtensa ELF, changed source produced a different executable, and invalid source was rejected. The first ELF SHA-256 matched the prior host emulation run. Network state was not independently verified; the diagnostic has no internet permission.

## Complete sketch pipeline — host qualification
ESP8266 Arduino core 3.1.2, NodeMCU 1.0 (ESP-12E), GCC 10.3.0; DIO, 40 MHz, 4 MB. ARM64 binaries under QEMU-user compiled fresh sketch sources and linked the real precompiled core and ESP8266WiFi archives. Blink, changed Blink, Serial, and WiFi scan all linked to Xtensa executables; invalid code rejected. Java flash-image generation matched the official Arduino elf2bin.py byte-for-byte for all four ELF images. This is not yet a full Android sketch compilation or physical upload result.

## Release gate
A separately signed 0.2 diagnostic will test the same full sketch pipeline on Android without USB or network. The student IDE and downloadable board manifest remain unchanged: ESP8266 is testing, ESP32 is planned. USB flashing, physical board execution, arbitrary library compilation and prototype generation still require qualification. Do not publish this diagnostic as an installable board pack.