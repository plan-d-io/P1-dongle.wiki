The P1 dongle is basically a ESP32 Pico D4 microcontroller with a small level shifter/inverter to interface the 3.3V ESP32 pins to the 5V P1-port of the digital meter. If you want to learn more about the physical aspects of the P1-port and the DSMR data telegram, we suggest you read up on the [P1 Companion Standard](https://www.netbeheernederland.nl/_upload/Files/Slimme_meter_15_a727fce1f1.pdf).

# Building from scratch
There are multiple ways to realise the 5V-to-3.3V level shifter and inverter. Ours is based around a basic NPN transistor like the BC547 or 2N3904, a staple in most electronic home labs, and 3 resistors.

The P1 port is transmit-only. We use ESP32 pin 21 as the receiving pin, but you can use any pin you like provided you change the pin number in the ´HWSERIAL.begin´ line in the setup() part of the code and recompile it.