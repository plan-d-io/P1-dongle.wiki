**Only required for DIY builds!**  
Instructions on how to get the P1-dongle firmware loaded on your ESP32.
## Binaries
The easiest (and preferred) way of loading the firmware on your ESP32 is by using the pre-compiled binaries, which you can find in the [/bin](https://github.com/plan-d-io/P1-dongle/tree/main/bin) folder. You will need 5 files:
- boot_app0.bin
- bootloader_dio_80m.bin
- P1-dongle-V**X**.**YY**.ino.bin
- P1-dongle-V**X**.**YY**.ino.partitions.bin
- P1-dongle-V**X**.**YY**.spiffs.bin  

With V**X**.**YY** being the release number of the latest release (e.g. V**0**.**91**).

Note that in order to download binaries from Github, you need to click the `Download` button.
### Using the Espressif Flash Download Tool (Windows)
Espressif provides a graphical tool to transfer firmware to and from a ESP-microcontroller. You can download it from [their website](https://www.espressif.com/en/support/download/other-tools).

Unzip the file, and open the flash download tool executable inside.
>Depending on your Windows install, you might get some security warnings and/or require admin privileges

In the dialogue box, select `chipType: ESP32` and click `OK`

In the following screen, be sure to select the right `COM` port your ESP32 is attached to, and set the `BAUD` rate to 115200. We recommend to click `ERASE` first, so any existing firmware and data on your ESP32 are deleted.

After clicking `ERASE`, wait for the green box to display `FINISH`.  

Next you need to add the 5 firmware files and set the right memory location on the ESP32 to flash them to.
- `boot_app0.bin`@ 0xe000
- `bootloader_dio_80m.bin` @ 0x1000
- `P1-dongle-V**X**.**YY**.ino.bin` @ 0x10000
- `P1-dongle-V**X**.**YY**.ino.partitions.bin` @ 0x8000
- `P1-dongle-V**X**.**YY**.spiffs.bin` @ 0x3D0000

All other options should be left like in the example above.

Click `START`. The firmware is now being uploaded. This can take a few minutes.

After the green box displays `FINISH` again you need to restart the ESP32, e.g. by pressing the reset button on the side if you use an M5 ATOM.

The firmware loading is now complete. You can close the ESP32 download tool. If using an M5 ATOM, the LED should turn first turn red, then green. This means the firmware flashing is executing successfully and you can now proceed to configure the P1-dongle.