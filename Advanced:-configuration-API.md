The P1-dongle has a REStful API to view and set the configuration. This API can be accessed over HTTP or MQTT.

## HTTP API
**Endpoint** `<dongle ip>/config`
**Supported methods** GET, POST

### Viewing the configuration
A `GET` to the config endpoint returns a JSON formatted string containing the current configuration.

**Example output:**

`{
    "HOSTNAME": {
        "varName": "Dongle hostname",
        "type": "string",
        "value": "P185978"
    },
    "FW_VER": {
        "varName": "Firmware version",
        "type": "numeric",
        "value": 2.13
    },
    "EID_INTV": {
        "varName": "Allowed upload interval",
        "type": "string",
        "value": "Not yet set"
    }}`

Each config variable has the following possible properties:
* **varName**: Human readable name of the config parameter
* **type**: Type of variable, supported types are `bool`, `int32`, `uint32`, `uint64`, `numeric`, `string`, `password`, `secret`, `ipaddress`.
* **value**: The current value of the variable
* **defaultValue**: The factory default value of the variable

Note that variables of the type `password` and `secret` do not contain a `value` property, but instead contain a `filled` key, indicating if this variable has been set by the user or not.

### Setting the configuration
#### PUT
The preferred way of setting configuration variables is with a JSON formatted string which is `POST` to the configuration endpoint. This config string should be key:value pairs, with the key being the config variable name and its value the desired value.

**Example config string:**

`{"MQTT_TLS":false,"MQTT_PORT":1883,"MQTT_PASS":"password","EMAIL":"test@example.org"}'`

#### GET
You can also pass configuration variables as arguments of a `GET` to the config endpoint.

**Example GET URL**:
<dongle-ip>/config?MQTT_TLS=false&MQTT_PORT=1883&EMAIL=test@example.org