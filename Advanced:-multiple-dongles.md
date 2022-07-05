It is possible to share the P1 port of the digital meter between the P1 dongle and other dongles (e.g. from your EV home charger). There are two ways to share the P1 port between dongles:
- Using a RJ12 splitter
- Using the downstream/slave port on the other dongle (if present)

Every method has some points to pay attention to (read below).

### Using a splitter
This method works independently of the type of other dongle. You will need a RJ12 splitter and cable. 

If you buy a splitter and cable, **please make sure they are both RJ12 6p6c!** Most splitters you will find in DIY shops are 6p4c, even if they claim to be RJ11/RJ12. RJ11 6p4c and RJ12 6p6c are the same form factor, but RJ11 only wires 4 of the 6 available contacts in the connector. 

![RJ11 vs RJ12 contact configuration](https://instrumentic.info/img/RJ11-vs-RJ12-mg.jpg)

The P1 port uses all 6 contacts. Telephones (the main use for these splitters) only use 4 contacts, so that's why most splitters you will encounter will be 6pc4. **A RJ11 6p4c splitter and cable will not work!**

### Using the downstream port
Some dongles have a downstream or slave port, which passes the P1 data telegram through. You can connect the P1 dongle to this port and it will assume it is connected to the digital meter directly. However there are some points to pay attention to (read below).

## Triggering
The digital meter only transmits a data telegram if its request line is asserted high (triggered). By default, the P1 dongle asserts the request line continuously, causing the digital meter to send data telegrams at its fastest rate (1 per second).

The default request line behaviour may or may not play well with the other dongle(s). For that reason, you can configure how the P1 dongle uses the request line on the _Configure digital meter page_, section _Triggering_.
- Continuous    
    Default behaviour: the P1 dongle keeps the request line high to trigger a data telegram every second
- External  
    The P1 dongle waits for the other dongle to assert the request line, triggering a data telegram. Use this setting if the other dongle malfunctions under the Continuous setting. The update rate of the data may be impacted.
- Interval  
    The P1 dongle raises the request line every _x_ seconds, with _x_ being the value set in the _Trigger interval (sec)_ field. This might be a middle ground between _Continuos_ and _External_.