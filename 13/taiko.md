### Pre-installation:

* These steps are only for the Redmi Pad 2 11.0" Wi-Fi (**taiko**, model 25040RP0Ax). Do not use them on the 4G model (koto), its firmware is different
* Make sure your bootloader is unlocked and you know how to go back to stock
* Make sure you are on the latest HyperOS 3 (Android 16) firmware. The rom already contains firmware, so do not flash any separately.
* Gapps package for Android 17, arm64 (optional)
* Backup your data, it will be wiped

### First time installation (clean flash):

* Go to bootloader (**adb reboot bootloader**, or hold volume down + power while the tablet is off)
* Then flash the images:

```
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot flash vbmeta_vendor vbmeta_vendor.img
```
* After that reboot to recovery (**fastboot reboot recovery**, or hold volume up + power while the tablet is off)
* Format your data (Factory reset -> Format data). Do this **before** installing the rom, formatting between the installation and the first boot can leave you without a bootable system
* Go to Apply update -> Apply from ADB and sideload the rom

```
adb sideload crDroid.zip
```
* If you want gapps, reboot to recovery again when it asks and sideload gapps.zip the same way, before the first boot
* After all reboot the system

### Update installation:
#### Via recovery (recommended way):
* Reboot to recovery
* Sideload rom.zip
* If you had gapps, reboot to recovery again and sideload the gapps package before booting to system
* Reboot to system, do not format data

#### Via OTA:
* Go to Settings -> System -> Updater and download latest build
* Choose install and let it finish
* Reboot to system

### Warning:
* Never relock the bootloader while crDroid is installed, the tablet will not boot anymore
