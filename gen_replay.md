
This module is designed for replaying CAN traffic as is. This traffic can be gathered by this module or replayed from file ([mod_stat](https://github.com/eik00d/CANToolz/wiki/mod_stat) could create this file as well).

### init parameters

**load_from**  - optional. default value is None.

If this parameter is set then gen+replay will try to load CAN frames from file on program start.

### action parameters

**delay**  - optional. default value is 0. 

If this parameter is set, then during replay action this delay (in seconds, but you could use float) will be set between sending each CAN frame. **!!WARNING!!** this parameter is very important (not only here, but also for gen_ping and gen_fuzz) because if you start sending CAN frames too often then you will make DoS in the CAN Bus. SO delay is very important for proper functionality. 

### user commands

**Enable/Disable sniff mode to collect packets** - cmd:g

Change working mode to sniff/non-sniff. If sniff then all input frames from PIPE will be saved in memory.

**Load packets from file** - cmd:l, parameter: filename

Load CAN frames from file (this file should be in replay format).
Replay format example:

    31339:8:0062616161616161
    31339:8:0361616161616161
    31340:4:00016162
    31340:4:00026364

4 frames to send. First row - ID in DEC or HEX (if hex, then should be started from 0x), second row frame length in DEC, third row frame data in ASCII HEX.

**Replay range from loaded, from number X to number Y**  - cmd:r <X>-<Y> 

Replay frames from memory (from X to Y, if X-Y not set then ALL frames will be replayed). If you want to reply first two frames from previous example (replay format), than just put 0-2 as X-Y.

**Save range of loaded packets, from X to Y** - cmd:d <X>-<Y>, <filename>

Save frames from memory into the file. X-Y works like in previous example.

**Clean loaded table** - cmd:c

Clean all frames and free memory.
 
 