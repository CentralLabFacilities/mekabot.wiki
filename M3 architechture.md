## M3 Overview
This schema illustrates the different software components that runs on the robot, from the very end user interface to actually controlling the motors: 
[![M3 Software architecture](https://docs.google.com/drawings/d/1k4oZghxkHyQGyi3N8z-f0xTZeHwmo-l4X53LVXrH0QY/pub?w=1121&amp)](http://goo.gl/OcNcvQ)

## Hardware
### Motors
Each motor (series elastic or not) is connected to a board which deals with low-level control and EtherCAT communication. They are controlled at 4Khz by the EtherCAT boards, i.e the DSPs (for Digital Signal Processing unit).
You can read more about series elastic actuators [here](http://www.cc.gatech.edu/fac/Chris.Atkeson/legs/jh1c.pdf), [here](http://groups.csail.mit.edu/lbr/hrg/1995/mattw_ms_thesis.pdf) or [here](http://www.ihmc.us/users/jpratt/publications/2004_Pratt_SPIE.pdf).
### EtherCAT boards / DSP
The DSP are tiny electronic boards designed and programmed by Meka robotics. They contain alll necessary configuration for the electronic components, a communication applet (EtherCAT applet) and an internal PID for control. Source code can be found in mekabot/m3meka/m3dsp.
There is also a python script m3qa_batch_firmware_update.py that allow to upgrade the DSP's firmware, but I would not recommend it.

### EtherCAT
This is the communication protocol of the robot, it's a realtime ethernet protocol (i.e. fast, allocation-free and deterministic). Every motor is connected to the realtime computer (meka-mob) via ethernet cables and firewire cables (EtherCAT over firewire). The official EtherCAT berkhoff : http://www.beckhoff.com/EtherCAT/
On the realtime computer runs the 'EtherCAT master', the core program. We use an open source implementation of the EtherCAT Master program by [IgH](http://etherlab.org/en/ethercat/). When you launch the EtherCAT master (it is launched automatically on the robot), it scans the ethernet bus to find all the EtherCAT slaves connected (i.e. the boards connected to the motors) via a patch ethernet driver, ping all the slaves and preallocate all necessary resources to be realtime safe.
To see the master status (might need sudo privileges): 
```bash
ethercat master
``` 
To see all the connected slaves and their status:
```bash
ethercat slaves
```
### RTAI for realtime applications
https://www.rtai.org/
### Kernel Module m3ec.ko
This module is the bridge between kernel and user space.
