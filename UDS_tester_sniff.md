# UDS Client - Service siniffing

**Target**: we want to find how configuration of ECU can be changed over OBD2. We have UDS Clients software, so we can connect it to OBD2, also put CANToolz to same wires and sniff how this software works there.
 
## Connect to OBDII and ... just sniff

UDS Client software connected to OBD2. Use USBtin of CANToolz to connect to same PINS(6,14) of OBD2. Now we can sniff all communication to **mod_stat**. (please see examples/can_sniff.py as config for this example and how config works you can read [here](https://github.com/eik00d/CANToolz/wiki/find_frames#prepare-config-for-cantoolz)). Then we can review traffic, and see, that for ISO-TP padding is uses (0x55 in request, 0xAA in response), also UDS shift is 0x6A. We have talked about how to find the same with [black-box methods](https://github.com/eik00d/CANToolz/wiki/uds_scan), and here it is much easier to find. 

Ok,that is what Anton has sniffed:

![](http://imagizer.imageshack.us/v2/1024x768q90/922/SxsFkK.png)


SecurityAccess was found... but with strange sub-commands. Normally there should be 0x01/0x02 for sub-commands. I did not heard about 0x03/0x04. Looks like simple seed/challenge and response? Who knows... Anyway i have asked Anton to make one more action with that ECU and see another authentication through SecurityAccesss, this is second dump:

![](http://imagizer.imageshack.us/v2/1024x768q90/924/6jdhcB.png)

If this is SecurityAccess auth. for action (Parameter Write) to ECU 0x7a4, then you can see that it is pretty easy. Because pass code is equal CHALLENGE/SEED +0x1102.  

Actually this is PIN code from this ECU, that should be provided by Tester software user, so in this case it is NOT a vulnerability, but this is a good example of how CANToolz can be used for such kind of analysis 8) 
Next steps will be - trying to bruteforce this PIN (with ECU reset/DoS attempts to reset fails counter on this ECU), but this is another story...

By Alexey Sintsov and Anton Sysoev