# Implementation plan

## Phase A — Board Manager UI
- Keep bundled AVR compiler completely unchanged.
- Display these two profiles under **Boards → Add board**.
- Treat `planned` as **Coming soon**; never permit Compile/Upload until a package is actually installed and verified.
- Download catalogue over HTTPS, use last-good cache offline, validate JSON size/schema and board IDs.
- Place installed packages in Android app-private storage; only load the selected compiler.

## Phase B — ESP8266 NodeMCU 1.0
- Choose/pin a known working upstream Arduino ESP8266 core and dependencies, compile or port the actual toolchain to a permitted on-device runtime (e.g. WASM, if technically viable).
- Validate Blink, WiFi and typical libraries on a test Android phone/tablet.
- Implement ESP8266 ROM UART flash protocol, ESP8266 reset/boot sequence with permission handling.
- Test NodeMCU boards with real CH340 and CP2102 adapters. Do not assume permission bypass for Halo Fort-managed tablets.

## Phase C — DOIT ESP32 DEVKIT V1
- Pin specific classic ESP32 Arduino core and ESP-IDF/toolchain versions.
- Confirm 30- and 38-pin hardware pinouts (not interchangeable diagrams), flash sizes and peripheral details.
- Implement ESP32 ROM UART upload protocol, reset and manual BOOT/EN fallback.
- Test with physical DOIT boards and constrained RAM/storage Android tablets.

## Release gate
All of the following required before `package_status: available`:
1. 3 offline compilation cases (Blink, Serial, Wi-Fi) plus invalid-code diagnostics.
2. Physical USB upload, monitor and reset tests on an Android phone and target school tablet.
3. Measured package footprint, peak RAM and download integrity checks.
4. Firmware checksum/readback verification if supported; preserve AVR regression tests.
5. Verify legal redistribution of core, compiler binaries and firmware data.

## References
- ESP8266 Arduino core board ID: `nodemcuv2`.
- DOIT ESP32 DEVKIT V1 PlatformIO board ID: `esp32doit-devkit-v1`.
- Flash speeds default to conservative 115200; final settings depend on verified hardware/core.
