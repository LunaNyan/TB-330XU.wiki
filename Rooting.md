# Magisk
 - Install `magisk.apk` from [Magisk releases](https://github.com/topjohnwu/Magisk/releases/latest)
 - Send boot_a.img, boot_b.img, vendor_boot_a.img, vendor_boot_b.img to the device
```console
adb push boot_a.bin /storage/emulated/0/Download
adb push boot_b.bin /storage/emulated/0/Download
adb push vendor_boot_a.bin /storage/emulated/0/Download
adb push vendor_boot_b.bin /storage/emulated/0/Download
```
 - In Magisk app click to the `install` button
 - Choose method `Select and Patch a File`
 - Choose `boot_a.img` from `Download` folder
 - Click to the `LET'S GO ->` button
 - Get patched images to computer
 > change random strings with yours
```console
adb pull /sdcard/Download/magisk_patched-[random_strings].img patched_boot_a.img
```
 - Reapeat that with `vendor_boot_a.img` `boot_b.img` `vendor_boot_b.img` if you have patched it
   - If patching boot_b or vendor_boot_b fails, then you can skip this. device has not used Treble Partition B.
 - reboot to bootloader
```console
adb reboot bootloader
```
 - flash kernel
```console
fastboot flash boot_a patched_boot_a.img
fastboot flash boot_b patched_boot_b.img
fastboot flash vendor_boot_a patched_vendor_boot_a.img
fastboot flash vendor_boot_b patched_vendor_boot_b.img
```
- Then reboot
```console
fastboot reboot
```
- Done 😃