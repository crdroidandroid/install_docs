### Pre-installation:

* Make sure your bootloader is unlocked.
* Make sure your device is running the latest Motorola stock firmware for your region.
* Stock firmware for payton is available on [Lolinet](https://mirrors-obs-2.lolinet.com/firmware/lenomola/2017/payton/official/). Choose the package matching your device's region and software channel.
* Download the crDroid 13 (Android 17) build for your device (referred to as **crdroid.zip**).
* Download the crDroid boot image, which carries the crDroid recovery (referred to as **boot.img**), from [crDroid sourceforge](https://sourceforge.net/projects/crdroid/files/payton/13.x/recovery/).
* Optionally, download compatible Android 17 GApps. crDroid is vanilla.
* Make sure ADB and Fastboot (Android Platform Tools) are installed on your computer.
* Back up your important files before proceeding.

*(Files may have YYYYMMDD date in file name, download latest files in that case)*

---

### First time installation (clean flash):

*Warning: A clean installation will erase all user data, including internal storage.*

1. Reboot your device into bootloader mode:

```
adb -d reboot bootloader
```

*(You can also power off the device, and boot it into bootloader mode by holding **Volume Down + Power**)*

2. Once the device is in fastboot mode, verify your PC finds it by typing:

```
fastboot devices
```

3. payton has no recovery partition: the crDroid recovery lives in the boot image. Flash it with:

```
fastboot flash boot boot.img
```

4. Reboot into crDroid Recovery: use the volume keys to select **Recovery mode** in the bootloader menu and press **Power**.

*Note: If your recovery does not show the crDroid logo, you accidentally booted into the wrong recovery. Please start at the top of this section!*

5. In recovery, navigate to:

   *Factory Reset > Format data / factory reset > Format data*

6. Return to the recovery main menu and select:

   *Apply Update > Apply from ADB*

7. On your computer, sideload the crDroid ROM:

```
adb sideload crdroid.zip
```

8. payton is an A/B device: the ROM is installed to the other slot. Once installation finishes, go to *Advanced > Reboot to recovery*, so that the recovery runs from the slot that now has crDroid.

9. For GApps:
    * Select *Apply Update > Apply from ADB* again.
    * Sideload your compatible Android 17 GApps ZIP using **adb sideload** followed by its filename.
    * Do not boot into Android before installing GApps.

10. Once everything is installed, select **Reboot system now**.

11. Wait for the first boot to complete and finish the Android setup.

---

### Update installation:

* If you're updating to a newer version, you can either:
  - **Via OTA**: Use the in-built **Updater**. (Settings > System > Update)
  - **Via Recovery**: Reboot into crDroid Recovery, select *Apply Update > Apply from ADB* and sideload the new **crdroid.zip**, **without factory reset**.

*(No need to flash GApps again unless newer version of gapps is available)*
