# Control-Node Sniffing for packet radio

The majority of experiments run on FIT IOT-LAB aims to capture exchanged packets for analysing results. In this IOT platform, control node sniffer is the equivalent of open node serial port redirection but for radio packets.Each node of an experiment is monitored by its Control Node  but users have no access to it.
For capturing exchanged packets, the experiment must be based on M3 node or M3 sub-system of A8 node. 
For sniffing on IoT-LAB testbed,the experiment should use the monitoring profile management.. Follow this tutorial (https://www.iot-lab.info/tutorials/monitoring-sniffer-m3/) for more details. The radio sniffer is done on IoT-LAB gateway (with another M3 subsystem) and works similary for A8 or M3 nodes.
The benefit of this sniffer is that is independent of the experiment nodes execution and ensure to view the radio packets from M3 nodes or A8-M3 nodes.
But this is a radio (802.15.4) sniffer and does not help for capturing Data Packets in higher OSI layers( routing layer and upper).

# Sniffing Data Packets with A8 nodes

A8 nodes are executing embedded Linux and it can be executed the principles commands. Wireshark  is the most sniffer used application but on A8 node it is not possible tu run GUI application. So, the Linux ” tcpdump ” command can resolve the problem
Capturing with “tcpdump” for viewing with Wireshark
Tcpdump is used to do a remote capture and either don’t have GUI access or don’t have Wireshark installed on the remote machine. Tcpdump command is a famous network packet analysing tool that is used to display TCP\IP and other network packets being transmitted over the network attached to the system on which tcpdump has been installed
To capture all exchanged packets over the serial interface of the A8 node, tcpsdump can be used with default options :

## root@node-a8-1:~# tcpdump
# Filtering Packets
Tcpdump can filter only for a special host :

## root@node-a8-1:~# tcpdump host 10.0.44.2
with 10.0.44.2 is th IP address of the second A8 node

The « -w » option make possible to save captured packets into a file to be analysed later. If the anlayse will be maken by Wireshark , add ".pcap " extension to the destination file :

## root@node-a8-1:~# tcpdump host 10.0.44.2 -w capture.pcap









