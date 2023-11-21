## Development roadmap
_A provisional roadmap for future developments. The timeline is roughly the order of items below._

**PS: if anyone would be interested in developing a native Home Assistant integration, please drop me a line. This requires Python/webdev skills (beyond my embedded capabilities).**

### Code rewrite/refactoring/documentation ![](https://img.shields.io/badge/Type-Improvement-brightgreen)  ![](https://img.shields.io/badge/Priority-High-brightgreen) ![](https://img.shields.io/badge/Status-In%20progress-brightgreen)

Optimising and refactoring the code to improve collaboration with other developers. Updating the documentation.

### LoRa based long range dongle ![](https://img.shields.io/badge/Type-New%20development-orange) ![](https://img.shields.io/badge/Priority-Medium-yellowgreen) ![](https://img.shields.io/badge/Status-In%20progress-brightgreen)

Version of the P1 dongle using the LoRa (Low power, long range) wireless protocol. Useful for digital meters in places without wifi coverage (e.g. cellar, outside, meter battery of appartment building, ...). See my [separate project](https://github.com/plan-d-io/P1-LoRa-receiver).

### WiFi relay control based on capacity tariff ![](https://img.shields.io/badge/Type-Feature-blue) ![](https://img.shields.io/badge/Priority-Medium-yellowgreen) ![](https://img.shields.io/badge/Status-Planned-orange)

Allow the dongle to switch Shelly wifi relays or smart plugs based on a configurable max power draw peak. The dongle will automatically detect the Shelly wifi relay or smart dongle on the local network. The user will be able to select the wifi relay or smart plug and configure a max power peak. If the quarter hourly power draw, as monitored and extrapolated by the dongle, is expected to surpass this peak, the wifi relay or smart plug will be turned off.

### MQTT broker ![](https://img.shields.io/badge/Type-Feature-blue) ![](https://img.shields.io/badge/Priority-Low-orange) ![](https://img.shields.io/badge/Status-Long%20term-red)

Add MQTT broker functionality to the dongle, allowing the device to act as a (basic) gateway device for HEMS/CEMS.

### Data ringbuffer ![](https://img.shields.io/badge/Type-Feature-blue) ![](https://img.shields.io/badge/Priority-Low-orange) ![](https://img.shields.io/badge/Status-Long%20term-red)

Keep track of failed/successful uploads of P1 data to remote host/broker. Buffer failed uploads in RAM to be resent later.

### Support for Dutch DSMR ![](https://img.shields.io/badge/Type-Improvement-brightgreen) ![](https://img.shields.io/badge/Priority-Low-orange) ![](https://img.shields.io/badge/Status-Done-brightgreen)

Adding specific DSMR fields.

### RESTful API for configuration ![](https://img.shields.io/badge/Type-Feature-blue) ![](https://img.shields.io/badge/Priority-Medium-yellowgreen) ![](https://img.shields.io/badge/Status-Done-brightgreen)

Replacing the current HTTP interface with a RESTful API, exposing all configurable settings, using JSONified data, adding POST method. This will make interfacing to third-party configuration apps much easier.

### Extended EnergieID integration ![](https://img.shields.io/badge/Type-Feature-blue) ![](https://img.shields.io/badge/Priority-Medium-yellowgreen) ![](https://img.shields.io/badge/Status-Done-brightgreen)

A one-click flow to integrate the dongle with the [EnergieID platform](https://energieid.be/nl), delivering powerful visualisation and insights in your consumption data.

### RESTful API for data access ![](https://img.shields.io/badge/Type-Feature-blue) ![](https://img.shields.io/badge/Priority-Low-orange) ![](https://img.shields.io/badge/Status-Done-brightgreen)

Add RESTful API exposing all configured data points from the smart meter. Could be given higher priority for possible HA native integration.