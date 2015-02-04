Control-Node Sniffer
====================

The control node sniffer is the equivalent of open node serial port redirection
but for radio packets.

While serial redirection writes the nodes `printf` to tcp port `20000`,
the sniffer writes the received packets to tcp port `30000`.


Basic Principle
---------------

### Infrastructure description ###

The control node, has the same radio chip as M3 and A8 nodes. It listens on the
configured packet for incoming packets. On reception, it encapsulates them as
ZEP-(ZigBee Encapsulation Protocol) and forward them to the gateway via its
serial link.

The zep packets are then made available on a tcp socket on port `30000` and can
be received on the ssh frontend by connecting to the tcp port.

### Access from the frontend ###

You can then connect to the nodes port and get the encapsulated packets:

    harter@grenoble:~$ nc m3-1 30000
    EX~
        0~��|�k'-^)���i��Hello World!: 2*,`EX~
                                                    0~��|�p�U�9�B�i��Big Hello World!: 1 012345678901234567890123456789012345678���^C

IoT-Lab dedicated tool to parse the ZEP sniffer data is `sniffer_aggregator`.
It reads multiple nodes sniffer data and writes it as a `pcap` out file.
Which can then be read with `wireshark` or for example `foren6`.


Implementation details
----------------------

In the control node code, on valid packet reception (crc errors packets are
dropped by phy layer), the packet is encapsulated as `ZEPv2` by the `to_zep`
function here:
[openlab/abbli/iotlab/lib/zep_sniffer_format.c](https://github.com/iot-lab/openlab/blob/master/appli/iotlab/lib/zep_sniffer_format.c)


### ZEPv2 Format ###

We are only managing `type==Data` packets as ACKs are not managed by the phy layer.

    # ZEP v2 Header has the following format (if type==1/Data):
    Preamble|Version| Type |Channel ID|Device ID|CRC/LQI Mode|LQI Val|NTP Timestamp|Sequence#|Reserved|Length
    2 bytes |1 byte |1 byte|  1 byte  | 2 bytes | 1 byte     |1 byte | 8 bytes     | 4 bytes |10 bytes|1 byte

The `reserved` space is also used to put some additional info

    |           Reserved           |
    |           10 bytes           |
    |rx_time_len(us)| rssi | unused|
    |2 bytes        |1 byte|7 bytes|

### Paylod description ###

According to `IEEE 802.15.4 wireless Personal Area Network` and at86rf231
configuration, the packet paylod will contain two additional `FCS` bytes (CRC).
The `length` will be the send paylod `payload length + 2`.

ZEP header len(packet)+2 | packet | FCS


IEEE 802.15.4 wireless Personal Area Network, with each packet having the FCS at
the end of the frame. 

ZEP_HEA

#### Source ####

 * [`wireshark:epan/dissectors/packet-zep.c`](https://code.wireshark.org/review/gitweb?p=wireshark.git;a=blob_plain;f=epan/dissectors/packet-zep.c;hb=HEAD)
 * [wireshark.org:zep.html](https://www.wireshark.org/docs/dfref/z/zep.html)
 * [wiki.wireshark.org:IEEE_802.15.4#Discussion](http://wiki.wireshark.org/IEEE_802.15.4#Discussion)





Encapsulation in PCAP

![www.sewio.net/sniffer_encapsulation.jpg](http://www.sewio.net/wp-content/uploads/2013/12/sniffer_encapuslation-1024x395.jpg)

http://wiki.wireshark.org/Development/LibpcapFileFormat
http://www.tcpdump.org/linktypes.html
