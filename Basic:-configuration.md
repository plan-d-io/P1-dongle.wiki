**Previous**: [Connecting the dongle](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-connecting-the-P1-dongle)  

Once the P1 port is [opened](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-preparing-the-digital-meter) and the P1-dongle is [connected](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-connecting-the-P1-dongle), its LED should start shining red (booting), changing to green (access point mode) after some seconds.

The dongle can now be configured through its web interface. Use a smartphone, tablet or laptop and scan for wifi networks. You should see a network named `COFY`, followed by a bunch of letters and number, e.g. `COFY33DC`. Connect to this network. 

>You might receive an error that this network has no internet connectivity, make sure your device still connects to this network.  
>When using a smartphone, it's recommended to turn off the mobile connection. When using a laptop, make sure it's not connected to a wired network.

After connecting, the configuration webpage should open automatically. If this is not the case, open a browser and surf to `http://192.168.4.1`. 

The splash page allows you to view the real-time data from your digital meter, as well as configure the state of the wifi connection, the connection to the cloud, the connection to the digital meter as the connected digital I/O.

![p1cookie1.png](https://docs.cofybox.io/p1cookie1.png)

Please make a note of the wifi networks' name. If your local network supports mDNS, you can use this to access the web interface after connecting the P1 dongle to the network. E.g. if the wifi network is called `COFY33DC`, you will find the web interface at `http://cofy33dc.local`.  

It is recommended to configure the cloud settings before the wifi settings. After saving the settings and rebooting, the dongle will exit access point mode and connect to your wifi network instead. If the cloud settings are not configured and your network does not support mDNS, you will need to find the P1 dongles' IP address in the client table of your network router in order to access the web interface again.

**Next:** [Cloud configuration](https://github.com/plan-d-io/P1-dongle/wiki/Installation:-cloud-configuration)