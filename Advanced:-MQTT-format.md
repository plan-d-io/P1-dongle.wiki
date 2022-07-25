The P1-dongle is mainly meant as a P1-telegram-to-mqtt forwarder. Each measurement value that is extracted from the meter telegram (see: [digital meter configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-digital-meter-configuration)) is sent to its respective MQTT topic as a specially crafted MQTT payload. The MQTT topic structure and payload format is the Community Flexbility (COFY) format developed for the [COFY-box](https://www.cofybox.io/en/).

### MQTT topic structure
The MQTT topic structure is `data/devices/utility_meter/[MEASUREMENT]`, with `[MEASUREMENT]` the name of the measurement. 

E.g. the value of the `active power consumption` measurement is sent to `data/devices/utility_meter/active_power_consumption`.

If you run mosquitto as MQTT broker on your server, you can scan the topics with the command `mosquitto_sub -v -t data/devices/utility_meter/#`.

### MQTT payload format

```
{  
	"entity": "utility_meter",  
	"sensorId": "utility_meter.active_power_consumption",  
	"metric": "GridElectricityPower",  
	"metricKind": "gauge",  
	"unit": "kW",  
	"friendly_name": "Utility meter total active power",  
	"value": 1.54,  
	"timestamp": 1294569020,  
	"sensorId": "utility_meter.total_active_power"  
}
```