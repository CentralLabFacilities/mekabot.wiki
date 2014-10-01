## Overview
This schema illustrates the different software components that runs on the robot. You can also see the user interfaces in pink.
[![M3 Software architecture](https://docs.google.com/drawings/d/1k4oZghxkHyQGyi3N8z-f0xTZeHwmo-l4X53LVXrH0QY/pub?w=1121&amp)](http://goo.gl/OcNcvQ)

## Hardware
### Motors
Each motor (series elastic or not) is connected to a board which deals with low-level control and EtherCAT communication. They are controlled at 4Khz.
### EtherCAT
This is the communication protocol of the robot, it's a realtime ethernet protocol (i.e. fast, allocation-free and deterministic). Every motor is connected to the realtime computer (meka-mob) via ethernet cables and firewire cables (ethercat over firewire). The official EtherCAT berkhoff : http://www.beckhoff.com/EtherCAT/
On the realtime computer runs the 'Ethercat Master', the core program. We use an open source implementation of the Ethercat Master program by IgH (http://etherlab.org/en/ethercat/). We you launch the ethercat master (it is launched automatically on the robot), it scans the ethernet bus to find all the EtherCAT slaves connected (i.e. the boards connected to the motors) via a patch ethernet driver, ping all the slaves and preallocate all necessary resources to be realtime safe.
To see the master status (might need sudo privileges): 
```bash
ethercat master
``` 
To see all the connected slaves and their status:
```bash
ethercat slaves
```


