# Physical Android full sketch compilation PASS — 2026-12-26

User-provided KOS ESP8266 CHECK 0.2 report: ARM64 Motorola moto g96 5G, Android 16 API 36. All four flash images exactly match the prior host reference SHA-256 values. Invalid source returned compiler error and exit 1. Core and WiFi archive precompiled, sketches compiled on device. Diagnostic has no Internet permission; airplane mode state not reported.

| Sketch | bytes | C++ ms | assembler ms | linker ms | SHA256 |
|---|---:|---:|---:|---:|---|
| Blink | 265632 | 602 | 104 | 603 | d92a293043a53d5395e5f3a69c85fb01d7849a20fc1e08c508a28c54c03d9ef4 |
| Changed Blink | 265632 | 602 | 101 | 604 | d6688001959cd084412a9ef943e08a3c5f25ecb483c53a35aeba1139c054c8d8 |
| Serial | 269728 | 606 | 103 | 604 | 8ea1f31ac878ed232bf2804597bfc94bee768692310428974a2b154d41e300f9 |
| WiFi scan | 272080 | 804 | 101 | 704 | a1497d4274a34d83debf20b5399211d69c45a1d41a04982d984e5bee91fdb7cb |

Invalid sketch rejected (601ms). Physical USB flashing and boot are not yet qualified. General library builds/prototype generation remain pending. Board catalog stays testing until ready.