### Pre-installation

* These instructions are for the **POCO X3 NFC (surya)** running crDroid 13 (Android 17).
* **Back up your files to another device first.** Unlocking the bootloader and formatting data both erase the phone's internal storage. A clean installation is required when coming from another ROM, an older Android version or the unofficial test-key beta.
* Unlock the bootloader with [Mi Unlock](https://en.miui.com/unlock/download_en.html) if needed. Keep it unlocked while running crDroid.
* Install the latest [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) on your computer. Use a USB data cable.
* Download the **surya** ROM from the crDroid download page. Verify its SHA-256 checksum against the published value. The ZIP includes firmware.
* Copy **recovery.img**, **boot.img**, **dtbo.img**, **vbmeta.img** and **vbmeta_system.img** from the root of that ZIP into your Platform Tools folder. Keep the original ZIP intact. Use all five images from the same build.
* Put the ROM ZIP in the same folder and rename it to **crdroid.zip**. Google apps are optional. If you want them, download the Android 17 arm64 package linked on the download page and rename it to **gapps.zip**.

### First time installation (clean flash)

* Power off the phone. Hold **Volume Down + Power** to enter fastboot mode, then connect it to the computer.
* Open a terminal in the Platform Tools folder and run:

```
fastboot devices
fastboot getvar product
```

* Check that the phone is listed and that the product is **surya**. Stop if either check fails.
* Run these commands one at a time. Wait for `OKAY` after each command. Stop if any command fails.

```
fastboot flash recovery recovery.img
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
```

* Hold **Volume Up + Power** until the phone restarts and the POCO or MI logo appears. Release the buttons and verify that crDroid recovery opens. Do not boot the previous system first.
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
