### Pre-installation:
* **CRITICAL WARNING:** Do **NOT** flash any third-party custom recovery (OrangeFox / TWRP). They are not supported on the 6.6 kernel platform and **will cause a hard brick**. Use only the official `recovery.img` provided with this ROM.
* Unlocked bootloader
* Latest **HyperOS 3** stock ROM for your region installed
* Android platform-tools (`adb` and `fastboot`) installed on your PC
* Recovery & boot images (`boot.img`, `dtbo.img`, `vendor_boot.img`, `recovery.img`) available on the download page
* Optional MindTheGapps (`17.0.0-arm64`) package available on the download page

### First time installation (clean flash):
1. Reboot your device into bootloader (`fastboot`) mode.
2. Flash the required partition images via `fastboot`:
   `fastboot flash boot boot.img`
   `fastboot flash dtbo dtbo.img`
   `fastboot flash vendor_boot vendor_boot.img`
   `fastboot flash recovery recovery.img`
3. Reboot into crDroid recovery:
   `fastboot reboot recovery`
4. In crDroid recovery, select **Factory reset** -> **Format data/factory reset** and confirm.
5. Return to the main menu, select **Apply update** -> **Apply from ADB**.
6. Sideload the ROM zip from your PC:
   `adb sideload crDroidAndroid-17.0-YYYYMMDD-flame-v13.x.zip`
7. *(Optional)* To install GApps, select **Advanced** -> **Reboot to recovery**, then select **Apply update** -> **Apply from ADB** and sideload the MindTheGapps zip:
   `adb sideload MindTheGapps-17.0.0-arm64-YYYYMMDD.zip`
8. Select **Reboot system now**.

### Update installation (dirty flash):
1. Reboot your device into crDroid recovery.
2. Select **Apply update** -> **Apply from ADB**.
3. Sideload the updated ROM zip from your PC:
   `adb sideload crDroidAndroid-17.0-YYYYMMDD-flame-v13.x.zip`
4. *(Optional)* If you use GApps, select **Advanced** -> **Reboot to recovery**, then select **Apply update** -> **Apply from ADB** and sideload the MindTheGapps zip again.
5. Select **Reboot system now**.
6. 
