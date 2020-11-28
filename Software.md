# ROM Bootloader

### Enter ROM Bootloader Mode
Entering the bootloader is easy. Complete the following steps.

1. Make sure your microS2 is plugged into USB port to your computer using a data/sync cable. _Charge-only cables will not work!_
2. Check that you see the NeoPixel light on. _So you know the board is powered, a prerequisite!_
3. Press and hold the Boot button down. _Don't let go of it yet!_
4. Press and release the Reset button. _You should have the Boot button pressed while you do this._
5. Now you can release the Boot button.
6. Check your computer for a new serial / COM port. On windows check the Device manager.

### Run esptool and check connection
Once you have entered ROM bootloader mode, you can then use [Espressif's esptool program](https://github.com/espressif/esptool) to communicate with the chip!
 - You will need to use the command line / Terminal to install and run esptool.
 - You will also need to have pip and Python installed (any version!)
 - Install the latest version using pip (you may be able to run `pip` without the `3` depending on your setup):

`pip3 install --upgrade esptool`

Then, you can run: `esptool.py` _Make sure you are running esptool v3.0 or higher, which adds ESP32-S2 support_

Run the following command, replacing the identifier after --port with the COMxx, /dev/cu.usbmodemxx or /dev/ttySxx you found above.

`esptool.py --port COM88 chip_id`

You should get a notice that it connected over that port and found an ESP32-S2.

You can now upload a binary file with the following command

`esptool.py --port COM88 --after=no_reset write_flash 0x0 firmware.bin` 

_don't forget to change the --port name to match, and the file name from firmware.bin to whatever the firmware file name is._

Once the data is verified, press the Reset button once more to launch the code you just programmed in!