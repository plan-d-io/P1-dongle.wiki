**Only required for DIY builds!**  
Instructions on how to get the P1-dongle firmware loaded on your ESP32.
## Using binaries
The easiest (and preferred) way of loading the firmware on your ESP32 is by using the pre-compiled binaries, which you can find in the [/bin](https://github.com/plan-d-io/P1-dongle/tree/main/bin) folder. You will need 5 files:
- boot_app0.bin
- bootloader_dio_80m.bin
- P1-dongle-V**X**.**YY**.ino.bin
- P1-dongle-V**X**.**YY**.ino.partitions.bin
- P1-dongle-V**X**.**YY**.spiffs.bin  

With V**X**.**YY** being the release number of the latest release (e.g. V**0**.**91**).

These binaries are compiled for a ESP32-PICO-D4 with a flash size of at least 4MB. If you have another ESP32 microcontroller, you will need to compile them yourself (see below).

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
- `P1-dongle-VX.YY.ino.bin` @ 0x10000
- `P1-dongle-VX.YY.ino.partitions.bin` @ 0x8000
- `P1-dongle-VX.YY.spiffs.bin` @ 0x3D0000

All other options should be left like in the example above.

Click `START`. The firmware is now being uploaded. This can take a few minutes.

After the green box displays `FINISH` again you need to restart the ESP32, e.g. by pressing the reset button on the side if you use an M5 ATOM.

The firmware loading is now complete. You can close the ESP32 download tool. If using an M5 ATOM, the LED should first turn red, then green. This means the firmware flashing has executed successfully.

### Using esptool (Windows, Mac, Linux)
[esptool](https://github.com/espressif/esptool) is a Python-based, open-source, platform-independent utility to communicate with the ROM bootloader in Espressif chips. It requires your system to have Python installed, and some command line experience. Please use their instructions on how to get it up and running.

Flashing with esptool requires the same 5 files as above. From a command line, launch the following command (change the serial port and binary name):
```
python3 -m esptool --chip esp32 --port /dev/YOURSERIALPORTHERE --baud 115200 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 80m --flash_size detect 0xe000 boot_app0.bin 0x1000 bootloader_dio_80m.bin 0x10000 P1-dongle-VX.YY.ino.bin 0x8000 P1-dongle-VX.YY.ino.partitions.bin 0x3D0000 P1-dongle-VX.YY.spiffs.bin
```

After uploading has been completed you need to restart the ESP32, e.g. by pressing the reset button on the side if you use an M5 ATOM.  If using an M5 ATOM, the LED should first turn red, then green. This means the firmware flashing has executed successfully.