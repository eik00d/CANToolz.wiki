# UDS Client - Service siniffing

**Target**: we want to find how configuration of ECU can be changed over OBD2. We have UDS Clients software, so we can connect it to OBD2, also put CANToolz to same wires and sniff how this software works there.
 
## Connect to OBDII and ... just sniff

UDS Client software connected to OBD2. Use USBtin of CANToolz to connect to same PINS(6,14) of OBD2. Now we can sniff all communication to **mod_stat**. (please see examples/can_sniff.py as config for this example and how config works you can read [here](https://github.com/eik00d/CANToolz/wiki/find_frames#prepare-config-for-cantoolz)). Then we can review traffic, and see, that for ISO-TP padding is uses (0x55 in request, 0xAA in response), also UDS shift is 0x6A. We have talked about how to find the same with [black-box methods](https://github.com/eik00d/CANToolz/wiki/uds_scan), and here it is much easier to find. 

Ok,that is what Anton has sniffed:

![](http://imagizer.imageshack.us/v2/1024x768q90/922/3bmSXS.png)


SecurityAccess was found... but with strange sub-commands. Normally there should be 0x01/0x02 for sub-commands. I did not heard about 0x03/0x04. Looks like simple seed/challenge and response? Who knows... Anyway i have asked Anton to make one more action with that ECU and see another authentication through SecurityAccesss, this is second dump:

![](http://imagizer.imageshack.us/v2/1024x768q90/921/yav936.png)

If this is SecurityAccess auth. for action (Parameter Write) to ECU 0x7a4, then you can see that it is pretty broken. Because pass code is equal CHALLENGE +0x1102. 

We tried the same action after "car's reboot" on another day, and the same +0x1102 was confirmed. We are not sure if this is big issue or important auth. action (that is why we publish this here, this ECU is not critical at all) but this is a good example of how CANToolz can be used for such kind of analysis 8)

By Alexey Sintsov and Anton Sysoev