### Pre-installation

* These instructions are for the **POCO X3 NFC (surya)** running crDroid 13 (Android 17).
* **Important:** make sure the phone is running the latest **MIUI 14 firmware for your region** before installing crDroid. The ROM package includes firmware images and flashes them during installation, but it is meant to be installed on top of MIUI 14 firmware.
* **Back up your files to another device first.** Unlocking the bootloader and formatting data both erase the phone's internal storage. A clean installation is required when coming from another ROM, an older Android version or the unofficial test-key beta.
* Unlock the bootloader with [Mi Unlock](https://en.miui.com/unlock/download_en.html) if needed. Keep it unlocked while running crDroid.
* Install the latest [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) on your computer. Use a USB data cable.
* Download the **surya** ROM from the crDroid download page (the filename includes the build date) and verify its SHA-256 checksum against the published value. Keep the ZIP intact.
* Copy **recovery.img** from the root of the ROM ZIP into your Platform Tools folder. The ZIP also contains **boot.img**, **dtbo.img**, **vbmeta.img**, **vbmeta_system.img** and the firmware images, and the installer writes them automatically. You can optionally copy **boot.img**, **dtbo.img**, **vbmeta.img** and **vbmeta_system.img** too and flash them beforehand (see below).
* If you downloaded **recovery.img** separately from the download page and its filename has a date prefix (for example **20261217-recovery.img**), rename it to **recovery.img** or use that exact filename in the fastboot command.
* Put the ROM ZIP in the same folder and rename it to **crdroid.zip**. Google apps are optional. If you want them, download the Android 17 arm64 package linked on the download page and rename it to **gapps.zip**.

### First time installation (clean flash)

* Power off the phone. Hold **Volume Down + Power** to enter fastboot mode, then connect it to the computer.
* Open a terminal in the Platform Tools folder and run:

```
fastboot devices
fastboot getvar product
```

* Check that the phone is listed and that the product is **surya**. Stop if either check fails.
* Flash the recovery image:

```
fastboot flash recovery recovery.img
```

* Wait for **OKAY** and stop if the command fails. If you did not rename a dated recovery image, use its exact filename in the command above.
* **Optional:** flash the other boot and verification images from the same ROM ZIP:

```
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
```

* Flashing these four images manually is not required, because the ROM installer writes them during sideload. It is useful when coming from another ROM or modified boot/verification images, to ensure the phone starts the installation with the exact same-build images already in place, or to repair those partitions without reinstalling the ROM. Always use the images from the same ROM ZIP and stop if any command fails.
* Boot directly into crDroid recovery. Do not boot the previous system first, because it may overwrite the recovery you just installed.
  - Power off the phone, then hold **Volume Up + Power** until the POCO or MI logo appears, then release.
  - Verify that crDroid recovery opens.
* Select **Factory reset > Format data/factory reset** and confirm. **This erases apps, photos and all other files on internal storage.**
* Return to the main menu and select **Apply update > Apply from ADB**. On the computer, run:

```
adb -d sideload crdroid.zip
```

* Wait for recovery to confirm success. If ROM signature verification fails, stop and check the ZIP and recovery version.
* Optional: before the first boot, select **Apply update > Apply from ADB** again and run:

```
adb -d sideload gapps.zip
```

* Select **Reboot system now**. The first boot can take several minutes.

### Update installation

* For updates within the same official crDroid 13 series using the same signing keys, use **Settings > System > Updater** and follow the prompts.
* Alternatively, boot into crDroid recovery, select **Apply update > Apply from ADB** and sideload the new ROM as shown above. Do not format data for a regular update.
* If you are switching from the unofficial beta, follow the clean installation steps instead, including flashing the matching recovery.
