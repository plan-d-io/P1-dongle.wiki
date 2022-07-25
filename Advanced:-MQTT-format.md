The P1-dongle is mainly meant as a P1-telegram-to-mqtt forwarder. Each measurement value that is extracted from the meter telegram (see: [digital meter configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-digital-meter-configuration) is sent to its respective MQTT topic as a specially crafted MQTT payload. The MQTT topic and payload format is the Community Flexbility (COFY) format developed for the [COFY-box](https://www.cofybox.io/en/).
`{
	"entity": "utility_meter",
	"metric": "GridElectricityPower",
	"metricKind": "gauge",
	"unit": "kW",
	"friendly_name": "Utility meter total active power",
	"value": 1.54,
	"timestamp": 1294569020,
	"sensorId": "utility_meter.total_active_power"
}`