### Pre-installation:
* **CRITICAL WARNING:** Do **NOT** flash any third-party custom recovery (OrangeFox / TWRP). They are not supported on the 6.6 kernel platform and **will cause a hard brick**. Use only the official `recovery.img` provided with this ROM.
* Unlocked bootloader
* Latest **HyperOS 3** stock ROM for your region installed
* Android platform-tools (`adb` and `fastboot`) installed on your PC
* Recovery & boot images (`boot.img`, `dtbo.img`, `vendor_boot.img`, `recovery.img`): [Download here](https://sourceforge.net/projects/crdoid-4-flame/files/crdroidbt/)
* Optional GApps: [MindTheGapps 17.0.0-arm64](https://github.com/MindTheGapps/17.0.0-arm64/releases)
* ROM: [crDroidAndroid-17.0-20261128-flame-v13.1.zip](https://sourceforge.net/projects/crdoid-4-flame/files/crdroidbt/crDroidAndroid-17.0-20261128-flame-v13.1.zip/download)

### First time installation (clean flash):
* Ensure your device is running the latest **HyperOS 3** stock ROM for your region and back up all your data before proceeding.
* Power off your device, then hold **Volume Down + Power** until **FASTBOOT** appears and release.
* Flash the required images using fastboot:
`fastboot flash boot boot.img`
`fastboot flash dtbo dtbo.img`
`fastboot flash vendor_boot vendor_boot.img`
`fastboot flash recovery recovery.img`
* Reboot into crDroid recovery:
`fastboot reboot recovery`
* Once in recovery, select **Apply update** > **Apply from ADB**.
* Sideload the crDroid ROM zip from your PC:
`adb sideload crDroidAndroid-17.0-20261128-flame-v13.1.zip`
* (Optional) If you want GApps, select **Yes** when prompted to reboot to recovery for addons (or go to **Apply update** > **Apply from ADB**) and sideload your GApps package:
`adb sideload <gapps_filename>.zip`
* Go back to the recovery main menu, select **Factory reset** > **Format data/factory reset**, and confirm.
* Select **Reboot system now**.

### Update installation:
#### Via OTA (recommended):
* Go to **Settings** > **System** > **Updater** and download the latest build.
* Tap **Install** and wait for it to finish.
* Reboot your device.

#### Via Recovery (dirty flash from a 6.6-based crDroid build):
* *(Note: If coming from any other custom ROM, you must perform a clean flash with Factory reset as detailed above. Dirty flashing is only supported when updating within the same ROM unless release notes state otherwise.)*
* Reboot into bootloader mode (**Volume Down + Power**) and flash the updated recovery image if required:
`fastboot flash recovery recovery.img`
`fastboot reboot recovery`
* In recovery, select **Apply update** > **Apply from ADB**.
* Sideload the updated crDroid ROM zip:
`adb sideload <crdroid_update_filename>.zip`
* (Optional) If you had GApps installed, reboot to recovery when prompted and re-flash your GApps package:
`adb sideload <gapps_filename>.zip`
* Select **Reboot system now**.
* 
