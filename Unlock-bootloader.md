## **[Dump all](#Dump-all) before doing this. I repeat, [DUMP ALL](#Dump-all) BEFORE DOING THIS.**
If you continue this without dumps, **You can lost IMEI or hard brick your device and is irreversible.**

Think twice before typing and Do not erase partition by rage. There is many time to make your device great, so keep calm and follow the guide.

# With UI
Unlocking bootloader is done by mtkclient, therefore you don't have to patch or flash vbmeta.

 - Enable Devoleper options (click on `About tabled -> Software verion` many times).
 - Unlock OEM `General Settings -> Devoleper options -> OEM unlocking`.
   - **Important.** If you have not enabled this and unlocked bootloader, device will run into Red State softbrick.
 - Power off the tablet
 - Enter to the [BROM mode](#brom-mode)
 - In the MtkClientUI go to `Flash Tools`
 - Click to the button `Unlock bootloader`
 - bootloader is unlocked and you can unplug USB wire.
 - Check `General Settings -> Devoleper options -> OEM unlocking`. If this option disabled, you have successfully unlocked bootloader.
