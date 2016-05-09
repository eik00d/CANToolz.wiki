# UDS Scan: how to find UDS services

**Target**: we want to find if some UDS services are available from OBDII socket. And if yes, then what ID they have
 
## Connect to OBDII and scan

Our task is pretty simple. We want to connect CANToolz to OBDII, and find few UDS services (those service most interestiong from security point of view, and they available from OBD2!). Problem with UDS that it is not sending any messages in the bus, so until you send UDS request, you will find nothing in the bus. On some cars OBD2 is totally empty. If course if you have UDS Client software/device, you can sniff it, but also it is possible to scan all arbitration ID from OBD2 to find if we have some services (maybe even those that not used by Client Software). Anyway our method here is VERY CLOSE to simple TCP PORT scanning. You send request - and if service available you will get a response. First of all we need a config for CANtoolz:

    load_modules = {
       'hw_USBtin':    {'port': 'auto', 'debug': 1, 'speed': 500},                # IO hardware module
       'gen_ping' :    {},                                                     # Generator/Ping
       'mod_stat':     {}                                                      # Mod stat to see results
    }

    actions = [
      {'hw_USBtin':   {'action': 'read'}}, # Read to PIPE 1
      {'mod_stat':    {}},                 # Mod stat (with CAN traffic analyzer)
      {'gen_ping':    {                    # Generate UDS requests
          'pipe': 2,
          'delay': 0.06,
          'range': [1, 2047],           # ID range (from 1790 to 1794)
          'services':[{'service': 0x10, 'sub': 0x01},
                    {'service': 0x3E, 'sub': None},
                    {'service': 0x3E, 'sub': 0x01}],
          'mode':'UDS'}
      },
      {'mod_stat':    {'pipe': 2}},
      {'hw_USBtin':   {'action': 'write','pipe':2}}
      ]
