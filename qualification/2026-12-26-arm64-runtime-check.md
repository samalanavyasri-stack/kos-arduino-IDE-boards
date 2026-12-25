# ARM64 ESP8266 runtime diagnostic — 2026-12-26

Status: **Android device test pending. No board package available.**

The exact ARM64 GCC 10.3.0 frontend, Xtensa GNU assembler/linker, and Debian glibc 2.31 loader/library components were tested with Linux user-mode ARM64 emulation. Running directly through the packaged loader generated a 4,808-byte ELF32 Xtensa executable from C++ source. Changing source produced a different ELF SHA256; an invalid function produced a real compiler error. All APK-native component bytes match the host-tested files.

A private teacher diagnostic APK, KOS ESP8266 CHECK 0.1, has been built and verified with the original KOS signing certificate. It is a separate package, ARM64 only, and requests no network permissions. Its test does not require Arduino hardware. Android device testing remains necessary; the diagnostic is not a complete Arduino compiler or USB uploader. KOS Arduino Lab V2.1.1 remains unchanged.

No package URL is added to boards.json. Test phone and Lenovo K11 first, then qualify full offline Arduino ESP8266 core builds and develop physical upload support.