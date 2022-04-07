# Cloud configuration
This menu allows you to setup data integrations with both local and remote (cloud) servers and services.

## MQTT configuration
MQTT is a lightweight protocol that transports small messages between devices. The P1 dongle can act as a MQTT client, to both local or remote brokers, using a plaintext or encrypted (TLS) channel. In this section you can configure the MQTT settings.
>Currently, it's not possible to configure a bespoke topic structure or payload formatting. Please see the *MQTT formatting* page for more information about the default topic structure and payload formatting used. 

#### Use MQTT Client
When checked, the P1 dongle will push every meter data update to the configured broker
#### Broker hostname or IP address
Set the hostname, IP address or URL of the MQTT broker. The following entries are allowed.
|**Type**|**Example**|**Info**|
|---|---|---|
|IP address|10.42.0.1|Local or remote IP address of broker|
|hostname|homeserver|hostname of broker on **local** network|
|mDNS hostname|homeserver.local|mDNS hostname of broker on **local** network|
|URL|io.adafruit.com|URL of local or remote broker|
>When using a hostname, the P1 dongle will try a mDNS resolve to find the IP address of the broker on your local network. Depending on the settings of your router, this may or may not work. If not, use the IP address of your local broker.
#### Broker hostname or IP address
Set port number of the MQTT broker. Standard values are
|Port|Info|
|1883|Plaintext connections (insecure when not local)|
|8883|Encrypted TLS connections|