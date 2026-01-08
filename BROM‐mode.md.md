## install mtkclient
 - get [mtkclient](https://github.com/bkerler/mtkclient). you can clone or download release
 - Install dependency. see mtkclient README.md.
   - In Windows, install UsbDk and WinFsp, then reboot
 - making Python venv is recommended. In Ubuntu, do `python3 -m venv ./venv && source ./venv/bin/activate`
 - install Python dependency. like `pip install -r requirements.txt`

## go to BROM mode
 - Execute `./mtk_gui.py`
 - USB wire must be disconnected at first.
 - Hold down all three keys (power, volume up and volume down) at the same time, then connect the USB wire to the computer and at that moment release the keys
 - The MtkClientUI will show your device connected.
   - If connection fails, Hold down power & volume up to turn off your device