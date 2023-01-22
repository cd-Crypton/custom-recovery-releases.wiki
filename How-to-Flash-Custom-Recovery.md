## Introduction

Flashing a custom recovery on a device requires specific instructions depending on the device's partition format. There are three main types of partition formats: A-Only and (Virtual)A/B.

It's important to note that some devices may have their own specific guides for flashing a custom recovery, so it's best to check for those before attempting to flash.

Also this Instruction will only focus on flashing with PC (Desktop/Laptop), using mainly commandline.

## Prerequisite

* ADB/Fastboot Driver Installed in PC
* Platform Tools (ADB/Fastboot commandline)
* Unlocked Bootloader (Of course!)
* Recovery Image (Download only the recovery image specific for your device!)

## A-Only Partition

1. Assuming you already have/finished the prerequisite, then now connect your device in your PC using a data cable.
2. Open commandline in your PC, make sure to open it inside platform tools folder, and type: `adb reboot bootloader`.
3. After rebooting your device into bootloader mode, type again: `fastboot devices`
   - If you see your device's serial code, we can proceed—if not, then fix youe fastboot driver.
4. Place your recovery image inside platform folder; then type again: `fastboot flash recovery recovery-name.img`
   - If your recovery image was in different directory, use: `fastboot flash recovery your/local/directory/path/recovery-name.img`
   - To properly get the right path, go to your recovery image file, click and hold, and drag it in the commandline.
5. After flashing, type: `fastboot reboot recovery`.

## (Virtual) A/B Partition
1. Assuming you already have/finished the prerequisite, then now connect your device in your PC using a data cable.
2. Open commandline in your PC, make sure to open it inside platform tools folder, and type: `adb reboot bootloader`.
3. After rebooting your device into bootloader mode, type again: `fastboot devices`
   - If you see your device's serial code, we can proceed—if not, then fix youe fastboot driver.
4. Place your recovery image inside platform folder; then type again: `fastboot boot recovery-name.img`
   - If your recovery image was in different directory, use: `fastboot flash recovery your/local/directory/path/recovery-name.img`
   - To properly get the right path, go to your recovery image file, click and hold, and drag it in the commandline.
5. After flashing, type: `fastboot reboot recovery`.
6. Step No.4 was only a temporary boot, you still have to flash it in ramdisk. While in recovery, go to Advance > Tap Flash Current Recovery.