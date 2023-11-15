# Introduction
This page will guide you to install custom ROM properly. I will try to make this guide easy to understand as possible, so you can install custom ROM with ease.

## Pre-requisities
- **Unlocked phone bootloader. This is important, because without it you can't perform fastboot flash.**
- Phone data cable
- [Google USB Driver](https://developer.android.com/studio/run/win-usb) (Windows only)
- [Stock MIUI Fastboot ROM](https://xiaomifirmwareupdater.com/miui/fog)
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
- A SD Card, to make things easy.

# Before Continuing...
First of all, I assume most of you know how to do some command prompt stuff. **Be sure you have backed up your data to somewhere else before proceeding. This entire process will erase your phone data and void your phone's warranty. Proceed with caution.**

# Steps
## Unpacking things
1. Unpack your MIUI ROM to somewhere accessible, like in `C:\`
2. Unpack the `platform-tools` content to `C:\Windows\`, just so that you can easily access them in `cmd`.
3. Move your ROM files to SD card, so you don't have to move the files after flashing.

## Clean flashing
1. Shut down your phone
2. Boot into `fastboot` mode by holding down `Vol Down` + `Power`
3. Plug in your phone to your PC, wait for a moment for your PC to recognize your phone
4. Run command prompt, and check your device by running `fastboot devices`
   ![2023-11-11-12-49-23](https://github.com/Loominagit/fog-stuff/assets/35314624/dedb07f0-4b0d-4e73-87d8-1adc69364443)
5. If it's recognized, you can clean flash your phone by running **`flash_all.bat`** in the ROM directory.
6. While you wait, you can sit back and relax, grab some coffee and touch some grass for a while. Because clean flashing can take some time, depending on your PC hardware.
7. After it finished flashing, it should automatically reboot and let it perform its first boot.
8. Congrats, your phone is just like new!

## Going to TWRP
TBA

## Installing Custom ROM
TBA

## Additional touches
TBA

## End
TBA
