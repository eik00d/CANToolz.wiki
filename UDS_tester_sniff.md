# UDS Client - Service siniffing

**Target**: we want to find how configuration of ECU can be changed over OBD2. We have UDS Clients software, so we can connect it to OBD2, also put CANToolz to same wires and sniff how this software works there.
 
## Connect to OBDII and ... just sniff

UDS Client software connected to OBD2. Use USBtin of CANToolz to connect to same PINS(6,14) of OBD2. Now we can sniff all communication to **mod_stat**. (please see examples/can_sniff.py as config for this example and how config works you can read [here](https://github.com/eik00d/CANToolz/wiki/find_frames#prepare-config-for-cantoolz))