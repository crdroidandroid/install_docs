### Pre-installation:

* Make sure you are on the latest stable Android 17 firmware. Use [Android Flash Tool](https://flash.android.com/) to install if not on it
* Necessary files to install crDroid (from download page, select "Download older versions")
* Gapps ([my NikGapps Elite variants](https://sourceforge.net/projects/nikgapps-elite-ionut/files) optimized for the devices or official [NikGapps](https://nikgapps.com/))
* The ROM is coming with blu_spark kernel, install KernelSU-Next to activate root: [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next/releases)

### First time installation (clean flash):

* On your computer open Command Prompt or Terminal and go to ADB/fastboot folder location
* Reboot phone to fastboot with adb reboot bootloader
* Flash crDroid Recovery with command:

```
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash init_boot init_boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash vendor_kernel_boot vendor_kernel_boot.img
```
* fastboot will flash recovery to active slot
* With volume buttons, go to Recovery Mode
* In crDroid Recovery, go to Apply update -> Apply from ADB
* After that execute this command:

```
adb sideload zip_name.zip (where zip_name is crDroid zip for your device)
```
* After ROM installation finished, recovery will ask you to switch to the opposite slot to flash Gapps. Select yes.
* After reboot to recovery, adb sideload Gapps.
* Reboot to recovery
* After reboot -> Factory reset.
* Reboot and enjoy

###  Dirty flash via recovery:
* On your computer open Command Prompt or Terminal and go to ADB folder location
* Reboot into Recovery using adb reboot recovery
* In crDroid Recovery, go to Apply update -> Apply from ADB
* After that execute this command:

```
adb sideload zip_name.zip (where zip_name is crDroid zip for your device)
```
* After ROM installation finished, recovery will ask you to switch to the opposite slot to flash Gapps. Select yes.
* After reboot to recovery, adb sideload Gapps.
* Reboot and enjoy

### Update installation:
#### Via OTA:
* Go to Settings -> System -> System updates and download latest build
* Use System updates to update to the latest version. Gapps (if installed) are being kept
* If newer version of Gapps was released, use recovery to dirty flash ROM and Gapps to update them. You cannot update Gapps with System updates
* Before updating, go to System update preferences and enable "Prioritise update process". It speeds up the update but with the cost of device performance
* Choose install and let it finish
* Reboot
