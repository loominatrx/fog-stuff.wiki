# Introduction
This page will guide you to install custom ROM properly. I will try to make this guide easy to understand as possible, so you can install custom ROM with ease.

## Pre-requisities
- **Unlocked phone bootloader. This is important, because without it you can't perform fastboot flash.**
- [Google USB Driver](https://developer.android.com/studio/run/win-usb) (Windows only)
- [Stock MIUI ROM](https://xiaomifirmwareupdater.com/miui/fog)
> **NOTE:** This depends on what custom ROM's Android version are you installing.<br/>
If you are installing Android 12 ROM, you should grab the latest MIUI with Android 12 ROM.
- Android platform-tools (adb and fastboot)
  - Windows: https://dl.google.com/android/repository/platform-tools-latest-windows.zip
  - macOS: https://dl.google.com/android/repository/platform-tools-latest-darwin.zip
  - Linux: 
    - Arch-based distribution: `sudo pacman -Sy android-tools`
    - Ubuntu-based distribution: `sudo apt install android-sdk-platform-tools`
    - Fedora/openSUSE-based distribution: `sudo dnf install android-tools`
- [Custom recovery](https://github.com/Loominagit/fog-stuff/blob/main/custom_recovery/README.md)
- Your favorite custom ROM file (can be downloaded [here](https://t.me/Redmi10CUpdates))

# Before Continuing...
First of all, I assume most of you know how to do some command prompt stuff. **Be sure you have backed up your data to somewhere else before proceeding. This entire process will erase your phone data. Proceed with caution.**

# Steps
## 