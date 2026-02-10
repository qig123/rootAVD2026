# rootAVD (Windows-focused fork)

This is a streamlined fork of `rootAVD` for rooting Android Studio AVDs with modern Magisk (tested with Magisk v30.6 and Android 16 / API 36).

## What It Does
- Patches an AVD `ramdisk.img` using Magisk
- Installs Magisk APK into the emulator
- Supports `FAKEBOOTIMG` flow required by Magisk 26+
- Handles `ps16k` images by using 16K pagesize when creating fake boot images

## Requirements
- Android Studio AVD running
- `adb` working (`adb devices` shows your emulator)
- Magisk APK placed in repo root and renamed to `Magisk.zip`

## Quick Start (Windows)
1. List your AVD ramdisk paths:

```bat
rootAVD.bat ListAllAVDs
```

2. Run root (recommended for modern AVDs):

```bat
rootAVD.bat system-images\android-36\google_apis_playstore\x86_64\ramdisk.img FAKEBOOTIMG
```

3. When Magisk opens, patch `/sdcard/Download/fakeboot.img`, then press Enter in the terminal.

## Common Commands
- Install APKs in `APPS\` only:

```bat
rootAVD.bat InstallApps
```

- Restore original ramdisk from backup:

```bat
rootAVD.bat system-images\android-36\google_apis_playstore\x86_64\ramdisk.img restore
```

## Notes
- For Android 13+ / API 33+, always use `FAKEBOOTIMG`.
- `rootAVD.bat` expects a **relative path** under `%ANDROID_HOME%` / `%LOCALAPPDATA%\Android\Sdk`.
- If your system image path includes `ps16k`, the script automatically uses 16K pagesize.

## Credits
This fork is based on the original work by NewBit and contributors. Please refer to the upstream repo for history and additional context:

```
https://gitlab.com/newbit/rootAVD
```
