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
>When using a hostname, the P1 dongle will attempt a mDNS resolve to find the IP address of the broker on your local network. Depending on the settings of your router, this may or may not work. If not, use the IP address of your local broker.
#### Broker hostname or IP address
Set port number of the MQTT broker. Standard values are
|Port|Info|
|---|---|
|1883|Plaintext connections (insecure when not local)|
|8883|Encrypted TLS connections|
#### Use TLS (SSL)
When checked, the P1 dongle will use a secure, encrypted channel to the MQTT broker (MQTT over TLS).
>Make sure your broker accepts TLS connections, and that you have set the correct port. Otherwise, the P1 dongle will hang for some time while trying to negotiate the secure channel, and no data will ever be transferred.
>TLS is **strongly** recommended when using a remote broker, but not recommended when using a local broker.
#### Client ID
The name the P1 dongle will use to identify itself with the MQTT broker. Defaults to the unique P1 dongle ID.
#### Use MQTT auth (optional)
When checked, the P1 dongle will authenticate itself with the MQTT broker.
#### Client username
Username to be used while authenticating (only used if MQTT auth is checked).
#### Client password
Password to be used while authenticating (only used if MQTT auth is checked).
#### Use Home Assistant MQTT discovery
When checked, the P1 dongle will perform a Home Assistant MQTT autodiscovery. This will automatically create a *Utility meter* card and associated sensors in the MQTT integration panel, which you can then add to your dashboard. See the Home Assistant support page for more details.