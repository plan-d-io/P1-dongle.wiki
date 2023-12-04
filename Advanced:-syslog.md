The P1-dongle keeps an internal syslog. This can be helpful for debugging purposes. The syslog can be accessed over HTTP or MQTT.

## HTTP API
**Endpoint** `<dongle ip>/syslog`, `<dongle ip>/syslog0`

**Supported methods** GET, POST

`/syslog` displays the current running syslog, `syslog0` contains an older, archived syslog.

## MQTT API
When MQTT is enabled, the dongle pushes every new entry of the syslog to the `<mqtt-prefix>/sys/syslog` topic. By subscribing to this topic, you can view the current syslog of the dongle as new entries are generated.

During periods when the connection to the MQTT broker is down, the dongle keeps track of which syslog entries have not been pushed over MQTT yet. When the MQTT connection is restored, the dongle pushes the missing syslog entries. Each syslog line is timestamped, enabling a user to piece the total syslog back together.