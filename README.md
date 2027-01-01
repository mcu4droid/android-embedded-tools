# Android Embedded Tools

Prebuilt microcontroller development tools for Android (arm64, API 24+).

## Tools

| Tool | Purpose | Upstream |
|---|---|---|
| espflash | Flash Espressif chips | [gudiri1/espflash](https://github.com/gudiri1/espflash) |
| avrdude | Program AVR microcontrollers | [avrdudes/avrdude](https://github.com/avrdudes/avrdude) |
| clangd | C/C++ language server | [llvm/llvm-project](https://github.com/llvm/llvm-project) |

## Installation

Download an archive from [Releases](https://github.com/mcu4droid/android-embedded-tools/releases) and extract it.

## Package index

For compatible command-line clients (host `aarch64-linux-android`):

```
https://raw.githubusercontent.com/mcu4droid/android-embedded-tools/main/package_android_index.json
```

## Building

Each tool has its own GitHub Actions workflow. Run it from the **Actions** tab. Enable **rebuild** to replace an existing release.

## Licensing

Each tool is distributed under its upstream project's license.
