# How to find control/signal CAN frames

**Target**: we want to find, which CAN frame do some chosen action. Let's say we want to control WINDOWS actions, like UP and DOWN.

## Find needed CAN bus.

First of all we need to find a CAN bus where those commands are flying. For 99% you will not find these frames on OBDII, since this used only for diagnostics. So maximum you can find there could be status frames (like information about currents status of WINDOW's). You need to find CAN bus where these messages can be found. In general CAN bus is a differential pair (but there also possible that in YOUR can there can be 1 wire's CAN BUS, not classical pair....). In the Interent you can find help - first, original documentation from the vendor. Yes, this is not so easy, but it is possible for some  vendors and models. Second - custom-anti-thief solution often have documentation about how to install this system on each CAR, and in 99% cases there should be description of where are CAN buses, how to reach it and finally what colors those wires are. Anyway, most useful tool here is **MULTIMETER**. With help of multimeter you can try to detect if those wires are CAN or not, simply by checking resistance: it should be 60 or 120 ohm (depends on configuration and situation).    

120 ohm example:

![120ohm CAN Bus](http://imagizer.imageshack.us/v2/640x480q90/921/4JBIBK.jpg)

60 ohm:

![60Ohm (terminated)](http://imagizer.imageshack.us/v2/640x480q90/924/3DSYQU.jpg)

When you have found needed CAN bus, you should connect device (USBtin, for example. For my opinion it is best USB2CAN device based on MCP2515). Be careful with HOW YOU connect to BUS. try do not CUT wires and etc. If possible use something like needles and connect into sockets, like we do. 

Neeeeeedles:

![](http://imagizer.imageshack.us/v2/640x480q90/922/zFNWDI.jpg)

Now we ready to use **CANToolz**. And the logic here is pretty simple. Just sniff tow sets of CAN traffic - with action and without, then do simple set difference and find needed frame. Sounds simple but there is some small details. Let's do it.

### Prepare config for CANToolz

First step we need to prepare config. We need next modules: **hw_USBTin** for CAN bus I/O, then we need **mod_stat** for DIFF sets and collecting traffic. Additionally we might need **gen_replay**if we want to replay DIFF dumps back to BUS.
Config file will look like that:

    # Load needed modules
    load_modules = {
        'hw_USBtin':    {'port':'auto', 'speed':500},  # IO hardware module
        'gen_replay':   {},                             # Module for sniff and replay
        'mod_stat':    {}                                         # Stats
    }
    # Now let's describe the logic of this test
    actions = [
        {'hw_USBtin':   {'action': 'read','pipe': 1}},   # Read to PIPE 1
        {'mod_stat':{}},                                 # Dump DIFF replay or replay from PIPE 1
        {'gen_replay':    {'pipe': 2, 'delay':0.06}},    # Load dumped and then replay to PIPE 2
        {'hw_USBtin':    {'action':'write','pipe': 2}}   # Write generated packets (pings)
        ]

load_modules - just describe modules we will need and o initial configuration. As we said, we need just 3 modules.