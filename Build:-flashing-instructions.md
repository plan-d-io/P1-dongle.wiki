**Only required for DIY builds!**  
Instructions on how to get precompiled P1-dongle firmware loaded on your ESP32.
## Using binaries
The easiest (and preferred) way of loading the firmware on your ESP32 is by using the pre-compiled binaries, which you can find in the [/bin](https://github.com/plan-d-io/P1-dongle/tree/main/bin) folder. You will need the `P1-dongle-merged-flash.bin` file.

These binaries are compiled for a ESP32-PICO-D4 with a flash size of at least 4MB. If you have another ESP32 microcontroller, you will need to compile them yourself (see [Build: compiling instructions](https://github.com/plan-d-io/P1-dongle/wiki/Build:-compiling-instructions)).

Note that in order to download binaries from Github, you need to click the `Download` button after opening them.  
![](images/flash_flashtool_download.PNG)
### Using the Espressif Flash Download Tool (Windows)
Espressif provides a graphical tool to transfer firmware to and from a ESP-microcontroller. You can download it from [their website](https://www.espressif.com/en/support/download/other-tools).

Unzip the file, and open the flash download tool executable inside.
>Depending on your Windows install, you might get some security warnings and/or require admin privileges

In the dialogue box, select `chipType: ESP32` and click `OK`  

![](images/flash_flashtool_dialogue.PNG)

In the following screen, be sure to select the right `COM` port your ESP32 is attached to, and set the `BAUD` rate to 115200. We recommend to click `ERASE` first, so any existing firmware and data on your ESP32 are deleted.

After clicking `ERASE`, wait for the green box to display `FINISH`.  

Next you need to add the firmware file and set the right memory location on the ESP32 to flash them to.
- `P1-dongle-merged-flash.bin`@ 0x0000

All other options should be left like in the example above.

Click `START`. The firmware is now being uploaded. This can take a few minutes.

After the green box displays `FINISH` again you need to restart the ESP32, e.g. by pressing the reset button on the side if you use an M5 ATOM.

The firmware loading is now complete. You can close the ESP32 download tool. If using an M5 ATOM, the LED should first turn red, then green. This means the firmware flashing has executed successfully.

### Using esptool (Windows, Mac, Linux)
[esptool](https://github.com/espressif/esptool) is a Python-based, open-source, platform-independent utility to communicate with the ROM bootloader in Espressif chips. It requires your system to have Python installed, and some command line experience. Please use their instructions on how to get it up and running.

> Note: you need Python 3 installed on your system to use esptool

Flashing with esptool requires the same file as above. Open a terminal or command prompt and navigate to the location where you stored the binary file. Then, use the following commands (change the serial port and binary name):
```
esptool --port COM3 erase_flash
```
```
esptool --port COM3 write_flash 0x0000 P1-dongle-merged-flash.bin
```
> Note: depending on how you installed esptool, you might need to prefix the commands with `python3 -m`

After uploading has been completed you need to restart the ESP32, e.g. by pressing the reset button on the side if you use an M5 ATOM.  If using an M5 ATOM, the LED should first turn red, then green. This means the firmware flashing has executed successfully.

## Using the Arduino IDE (compiling it yourself)
The P1-dongle firmware is written as an Arduino project which can be opened through the Arduino IDE or any compatible IDE (e.g. PlatformIO). This allows anyone to compile or change the firmware themselves. However, at the start of this project (2019) I made a platform freeze. This means compiling might or might not work on more recent versions of the Arduino IDE, used library versions or current ESP core version. YMMV.

Below are instructions that work on Arduino IDE 1.8.16 with ESP core 1.0.6. They require experience with the Arduino IDE.

- Download the repo into your Arduino sketch folder
- Replace default WiFiClientSecure library in your Arduino library folder with the version included here
> The default WiFiClientSecure library did not support verification of arbitrary TLS certificates in 2019,
> which is required to connect to user provided MQTTS or HTTPS servers. I made a bespoke version of the library to support this.
- Open and compile the P1-dongle.ino sketch in the Arduino IDE
> The Arduino IDE will throw errors indicating missing libraries, which you can 
> install through the library manager
- Flash the sketch to the ESP32 using the following settings:
  - Flash mode: DIO
  - Partion mode: minimal SPIFFS
- After flashing, use the ESP32 Sketch Data Upload function to transfer the web interface files to the ESP32