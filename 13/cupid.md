### Pre-installation:

* Firmware: HyperOS OS3.0.x (Android 15) for your region must be installed.
* Unlocked bootloader.
* Download the ROM and the boot, dtbo, vendor_boot and recovery images (download page, recovery button).
* Optional gapps (download page, gapps button). They must be flashed before the first boot.
* Coming from a ROM with Google apps: remove your Google account and screen lock first, or run *fastboot erase frp*. Otherwise factory reset protection stays active and screen lock can't be set without gapps.

### First time installation (clean flash):

* Reboot to bootloader and flash the images:

```
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash boot boot.img
fastboot flash recovery recovery.img
fastboot reboot recovery
```
* In recovery: Factory reset > Format data / factory reset.
* Apply update > Apply from ADB, then:

```
adb sideload crDroidAndroid-17.0-<date>-cupid-v<version>.zip
```
* Optional: to flash gapps, go to Advanced > Reboot to recovery, then Apply update > Apply from ADB and *adb sideload <gapps>.zip*.
* Reboot system.

### Update installation:

* Reboot to recovery.
* Apply update > Apply from ADB, then:

```
adb sideload crDroidAndroid-17.0-<date>-cupid-v<version>.zip
```
* If you use gapps, go to Advanced > Reboot to recovery and sideload the same gapps package again before booting.
* Reboot system.
