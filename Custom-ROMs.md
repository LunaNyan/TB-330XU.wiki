# Custom ROM
 - [LineageOS GSI](https://github.com/MisterZtr/LineageOS_gsi/releases)
 - or any Treble GSIs you will use. Since devices from A12 and Kernel 5.10 uses GKI from Google, preety much GSIs will work fine.
 - A14 or above is recommended.

# GSI
There is [list](https://github.com/salivo/TB-330FU/wiki/GSI-Roms-I've-tried) of GSIs that I have tried,
but you can use any from this [list](https://github.com/phhusson/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list)

## Installation:
 - enable Developer options (click on `About tablet -> Software version` many times).
 - Unlock USB debugging `General Settings -> Developer options -> USB debugging`.
 - Connect to computer and allow connection.
 - reboot to fastbootd
```console
adb reboot fastboot
```
- flash your GSI ROM don't forget to change with your path to GSI image.
> It will choose right slot and flash GSI ROM to it.
```console
fastboot flash system gsi.img
```
 - reboot to bootloader
```console
fastboot reboot bootloader
```
 - wipe userdata, cache and metadata
> If not wiped, this can cause booting issues or other problems.
```console
fastboot -w
```
or manually wipe userdata from recovery mode
```console
fastboot reboot recovery
```

 - reboot to system
```console
fastboot reboot
```
- Done your gsi is must boot and go and enjoy it.
## Posible issues with GSI
 I don't know why but fastboot can't found system_a so if `current-slot:a` it would not flash
 > To read current slot use this command
```console
fastboot getvar all
```
 - solution is flash not to `system` but to `system_b`
 > To set current slot to b, do this
```console
fastboot --set-active=b
```