# [[/Images/img_3254s.jpg|width=150px]] Welcome to the IoT-LAB wiki! 

These pages are dedicated to supporting git-hub code documentation for the IoT-LAB platform. 

General information about the project is available at www.iot-lab.info

## Hardware

Experiments can be done on three different types of open node :
 * [Wsn430 node](wiki/Hardware_Wsn430-node) based on MSP430F1611 MCU
 * [M3 node](wiki/Hardware_M3-node) based on STM32F103REY (Arm Cortex M3)
 * [A8 node](wiki/Hardware_A8-node) based on TI SITARA AM3505 (Arm Cortex A8); these are Linux nodes.

A complete IoT-LAB node consists of an open node hosted in a gateway.  The gateway provides power, connection to the global infrastructure, and allows to control and monitor the open node.  There are two generations of gateway : 
 * [Senslab gateway](wiki/Hardware_Senslab-gateway): operates WSN430 open node 
 * [Iotlab gateway](wiki/Hardware_Iotlab-gateway): operates M3 and A8 open node 


## Software

The IoT-LAB software can be found at https://github.com/iot-lab/iot-lab/

Documentation for software and tools is available at [[Software Home]]

## License 

IoT-LAB schematics are licensed under a [Creative Commons Attribution-NonCommercial 3.0 Unported License](http://creativecommons.org/licenses/by-nc/3.0). [[/Images/licence-cc.png]]

IoT-LAB software is licensed under a [CeCILL licence](http://www.cecill.info/licences.en.html), compatible with GNU GPL license.
