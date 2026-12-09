### Pre-installation:

* Latest Nothing OS 5.0 firmware on the phone (vendor blobs come from CQ2A.260522.002). Install it first from Nothing's own update or flasher if you are on something older.
* Bootloader unlocked (`adb reboot bootloader`, then `fastboot flashing unlock`). This wipes the phone.
* The ROM zip and the images (boot, vendor_boot, dtbo, recovery, vbmeta, vbmeta_system, vbmeta_vendor, super_empty) from the release page.
* Gapps (optional, from the download page, gapps button). Use the official crDroid package, NikGapps crDroid official (nikgapps.com/crdroid-official). It includes the Google Setup Wizard, without it Factory Reset Protection stays active and the phone refuses to set a screen lock.


### First time installation (clean flash):

* Boot to bootloader (`adb reboot bootloader`).
* Flash the images to both slots, with explicit slot names (do not use `--slot=all`, it fails on this bootloader). After any failed fastboot command run `fastboot reboot bootloader` before continuing.

```
fastboot flash boot_a boot.img
fastboot flash boot_b boot.img
for p in vendor_boot dtbo recovery vbmeta vbmeta_system vbmeta_vendor; do for s in a b; do fastboot flash ${p}_$s $p.img; done; done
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
adb sideload crDroidAndroid-17.0-<date>-frogger-v13.2.zip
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
