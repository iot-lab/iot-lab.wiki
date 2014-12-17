## Introduction

The pack of libraries gives a good starting point for writing applications. As a part of them or simply as an examples to develop completely new things.  It can be found in directory TBD.

##Mac Layers

### OS-Free implementation

Senstools provides a small set of MAC layers implementations not using an OS, as described below. They are designed OS-free, executing mainly on interrupt routines for timing purpose, but may be integrated in C-based OSes.

So far, these implementations are designed for the CC1101 radio chip, and they use the DS2411 for address generation and the timerB of the MSP430 for the timings.
The os-free implementation source code is available in the source repository in directory TBD.

### FreeRTOS implementation

There is a FreeRTOS-based MAC layer implementations, compatible with both hardware platform, the WSN430v13b (using a CC1101 radio chip) and the WSN430v14 (using the CC2420 radio chip). They make use of the features of FreeRTOS and hence provide better real-time performance.
The source code is contained in the FreeRTOS port for WSN430 in the lib directory, from the source repository.

### Implementation description

#### CSMA: the easy way

The Carrier-Sense Multiple Access (CSMA) MAC implementation is a general-purpose low-latency non-energy-optimized MAC layer.
It a simple listen-before-talk mechanism where the node checks if the radio channel is active before sending (i.e. data is being transmitted by another node). If it appears busy, they will wait for a random time before trying again.
The nodes are always in RX mode, hence they consume a lot of energy.
The implementation provides user-defined number of send retries before dropping packet and allow acknowledgment of the receiver upon packet reception.

An example of use for [M3 nodes](https://github.com/iot-lab/openlab/tree/master/appli/iotlab_examples/tutorial) or [WSN430 nodes](https://github.com/iot-lab/wsn430/tree/master/lib/mac).


#### TDMA: the synchronized way

The Time Division Multiple Access (TDMA) MAC implementation defines the network as one coordinator node, and several end nodes. Time is divided in slots, managed by the coordinator. Slots may be allocated to the nodes by the coordinator, thus they will use this defined time duration to send packets to the coordinator.
This type of network is useful to handle a large number of nodes (>10) on a same channel while offering an interesting throughput from the nodes to the coordinator.

An example of use for [M3 nodes](https://github.com/iot-lab/openlab/blob/master/appli/examples/tdma/README.md) or [WSN430 nodes](https://github.com/iot-lab/wsn430/tree/master/lib/mac/tdma).

#### XMAC: the low-power way

The XMAC protocol is a preamble-sampling low-power duty-cycled MAC protocol. It is especially suited for low traffic networks.
When using this MAC implementation, the nodes in the network listen to the radio channel once in a while. If they detect some activity they wake up, otherwise the go back to sleep.

 1. When a node wants to send a data packet to another node, it will repeatedly send a preamble frame and listen for a preamble acknowledgment, until an acknowledgment is received.
 1. The destination node, during its periodic wake up, should receive one preamble frame, recognize its address in the destination field, and send an acknowledgment frame.
 1. The sending node, upon reception of the preamble ACK, sends the data packet. The destination node after receiving the data packet, sends a data ACK, to tell the sender the transaction is successful.

In order to send broadcast messages, a node sends the preamble frames during a complete listening period, in order to wake all the neighbor nodes, then sends the data packet. No ACK is transmitted after the broadcast.
Sending a packet thus takes some time, but it may be worth it to save power.</p>

## Protocols

All the implementation can be found in the WSN430 library archive in directory TBD.

### SINGLE – Simple IN-door Geo-Localization system

SINGLE is a wireless sensors network application to localize wireless sensors in an indoor environment. It features energy saving, routing algorithm and data aggregation.


### Gradient routing algorithm

Gradient is a simple routing algorithm for wireless sensors networks.
The goal is to simply route messages from specific nodes which can be mobiles to a sink.

 1. Each anchor able to comunicate to the sink attach to it and then create the first level of a tree.
 1. A level two is created by attaching to nodes at level one and so on for other levels.
 1. When a mobile node want to communicate with the sink, it’s broadcast its message and all anchors able to receive the message are sending the message to a node in the upper level in the tree.
 1. Hop by hop the message finally arrive to the sink.

## GPS Synchronization Library

This library illustrated in an example shows how to use the [GPS Synced Sniffer software on A8 open-nodes](https://github.com/iot-lab/openlab/blob/master/appli/iotlab_examples/gps_synced_sniffer/README.md). 

The next step is to integrate this functionnality in the control-node sniffer.

## Unique IDs Library

[[Lib-iotlab_uid]]
