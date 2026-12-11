## Pre-installation

- An unlocked bootloader is required.
- The latest Android Platform Tools (`adb` and `fastboot`) are required.
- Use the recovery and `vendor_boot` images intended for **TB376FC (China)**.
- Optional: NikGapps for Android 17 (ARM64).

## Required files

Download the following files from the official download page:

- `crDroidAndroid-17.0-YYYYMMDD-malbecc-v13.x.zip`
- `recovery.img`
- `vendor_boot_TB376FC.img`

Make sure all files are from the same release.

## First-time installation (clean flash)

A clean installation is required when upgrading from Android 16 or switching from another ROM.

1. Reboot the device into bootloader mode:

   ```bash
   adb reboot bootloader
   ```

2. **IMPORTANT: Flash the correct `vendor_boot` image for your device variant first, then flash `recovery.img`. Do not change the order.**

   ```bash
   fastboot flash vendor_boot vendor_boot_TB376FC.img
   fastboot flash recovery recovery.img
   ```

3. Reboot into recovery:

   ```bash
   fastboot reboot recovery
   ```

4. In LineageOS Recovery, select **Factory Reset → Format Data** and confirm the formatting process.

5. Return to the main menu and select **Apply Update → Apply from ADB**.

6. Sideload the ROM:

   ```bash
   adb sideload crDroidAndroid-17.0-YYYYMMDD-malbecc-v13.x.zip
   ```

7. To install Google Apps (optional), reboot to recovery if prompted, select **Apply Update → Apply from ADB**, and sideload your NikGapps package:

   ```bash
   adb sideload NikGapps-basic-arm64-17-YYYYMMDD-signed.zip
   ```

8. Reboot to system.

## Update installation

### Via recovery (recommended)

1. Reboot into recovery.
2. Select **Apply Update → Apply from ADB**.
3. Sideload the latest crDroid build:

   ```bash
   adb sideload crDroidAndroid-17.0-YYYYMMDD-malbecc-v13.x.zip
   ```

4. If you use GApps, reboot to recovery if necessary and reinstall the same NikGapps package. The ROM update may overwrite GApps files installed previously.
5. Reboot to system.

### Via OTA

1. Go to **Settings → System → Updater**.
2. Download the latest available build.
3. Select **Install** and wait for the process to finish.
4. Reboot if prompted.
5. If Google Apps are missing after the update, reinstall NikGapps from recovery.

## Important

- These instructions are specifically for **Lenovo TB376FC (China)**.
- Do not use images intended for TB390FU (ROW).
- Do not flash firmware separately unless explicitly required by a future release.
- Always use the recovery and `vendor_boot` images matching your device variant and ROM release.

