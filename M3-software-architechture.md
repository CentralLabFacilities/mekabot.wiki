## Overview
This schema illustrates the different software components that runs on the robot. You can also see the user interfaces in pink.
[![M3 Software architecture](https://docs.google.com/drawings/d/1k4oZghxkHyQGyi3N8z-f0xTZeHwmo-l4X53LVXrH0QY/pub?w=1121&amp)](http://goo.gl/OcNcvQ)

### EtherCAT
This is the communication protocol of the robot, it's a realtime ethernet protocol (i.e. fast, allocation-free and deterministic). Every motor is connected to the realtime computer (meka-mob) via ethernet cables and firewire cables (ethercat over firewire). More info here: http://www.beckhoff.com/EtherCAT/
### Hardware :
Each motor (series elastic or not) is connected to a board which deals with low-level control and EtherCAT communication.
