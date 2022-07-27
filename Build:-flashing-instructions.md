**Only required for DIY builds!**  
Instructions on how to get the P1-dongle firmware loaded on your ESP32.
## Binaries
The easiest (and preferred) way of loading the firmware on your ESP32 is by using the pre-compiled binaries, which you can find in the [/bin](https://github.com/plan-d-io/P1-dongle/tree/main/bin) folder. You will need 3 files:
- P1-dongle-V**X**.**YY**.ino.bin
- P1-dongle-V**X**.**YY**.ino.partitions.bin
- P1-dongle-V**X**.**YY**.spiffs.bin  

With V**X**.**YY** being the release number of the latest release (e.g. V0.91).
### Using the Espressif Flash Download Tool (Windows)
Espressif provides a graphical tool to transfer firmware to and from a ESP-microcontroller. You can download it from [their website](https://www.espressif.com/en/support/download/other-tools).

Unzip the file, and open the flash download tool executable inside.
>Depending on your Windows install, you might get some security warnings and/or require admin privileges

In the dialogue box, select `chipType: ESP32` and click `OK`

