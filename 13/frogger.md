### Pre-installation:

* Latest Nothing OS 5.0 firmware on the phone (vendor blobs come from CQ2A.260522.002). Install it first from Nothing's own update or flasher if you are on something older.
* Bootloader unlocked (*adb reboot bootloader*, then *fastboot flashing unlock*). This wipes the phone.
* The ROM zip and the images (boot, vendor_boot, dtbo, recovery, vbmeta, vbmeta_system, vbmeta_vendor, super_empty) from the *recovery* folder on the download page.
  * Optional: instead of downloading them one by one, get *images.zip* from the same folder. It has all of these images in one file. Extract it on your computer and run the commands below from that folder. Do not sideload it, it is not a flashable zip.
* Gapps (optional, from the download page, gapps button).


### First time installation (clean flash):

* Boot to bootloader

```
adb reboot bootloader
```
* Flash the images to both slots, with explicit slot names (do not use *--slot=all*, it fails on this bootloader). After any failed fastboot command run *fastboot reboot bootloader* before continuing.

```
fastboot flash boot_a boot.img
fastboot flash boot_b boot.img
fastboot flash vendor_boot_a vendor_boot.img
fastboot flash vendor_boot_b vendor_boot.img
fastboot flash dtbo_a dtbo.img
fastboot flash dtbo_b dtbo.img
fastboot flash recovery_a recovery.img
fastboot flash recovery_b recovery.img
fastboot flash vbmeta_a vbmeta.img
fastboot flash vbmeta_b vbmeta.img
fastboot flash vbmeta_system_a vbmeta_system.img
fastboot flash vbmeta_system_b vbmeta_system.img
fastboot flash vbmeta_vendor_a vbmeta_vendor.img
fastboot flash vbmeta_vendor_b vbmeta_vendor.img
```
* Reset the super partition:

```
fastboot reboot fastboot
fastboot wipe-super super_empty.img
fastboot reboot recovery
```
* In recovery choose Factory reset (format data).
* Choose Apply update, Apply from ADB and sideload the ROM:

```
adb sideload crDroidAndroid-17.0-<date>-frogger-v13.<version>.zip
```
* If you want Gapps, choose Apply from ADB again and sideload NikGapps crDroid official before the first reboot.
* Reboot to system.


### Update installation:

#### Via recovery:
* Reboot to recovery.
* Apply update, Apply from ADB and sideload the new rom zip.
* Sideload Gapps again if you use them.
* Reboot to system.

#### Via OTA:
* Go to Settings -> System -> Updater and download the latest build.
* Choose install and let it finish.
* If you use Gapps, reboot to recovery and sideload the Gapps package again.
* Reboot to system.
