A complete IoT-LAB node consists of an ``open node`` hosted in a ``gateway``.  Experiments target a set of open nodes, exposed by their gateway.  The gateway provides power, connection to the global infrastructure, and allows to control and monitor the open node.

Open nodes come in 4 different flavours:
 * [Wsn430 node](Hardware-Wsn430-node) based on MSP430F1611 MCU
 * [M3 node](Hardware-M3-node) based on STM32F103REY (Arm Cortex M3)
 * [A8 node](Hardware-A8-node) based on TI SITARA AM3505 (Arm Cortex A8); these are Linux nodes.
 * [Robots](Turtlebot2-mobile-node)
 * [Custom nodes](Hardware-custom-node)

There are two generations of gateways: 
 * [Senslab gateway](Hardware_Senslab-gateway): operates WSN430 open node 
 * [Iotlab gateway](Hardware_Iotlab-gateway): operates M3 and A8 open node 

Hardware schematics are available in pdf format in individual pages and are subject to the terms of the [[License]].