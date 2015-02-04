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


### `sniffer_aggregator` ###

The `sniffer_aggregator` is the sniffer version of the `serial_aggregator`.
It allows connecting to all or several nodes sniffer port, and parse the
received data to extract ZEP packets.

It can then:

 * either save the ZEP packet encapsulated in UDP packet to be decoded by wireshark as ZEP.
 * or extract the 802.15.4 payload and save them as a 802.15.4 layer pcap file.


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
The `length` in ZEP Header will be the sent paylod +2.

    ZEP header | packet | FCS

### Source ###

 * [wireshark.org:zep.html](https://www.wireshark.org/docs/dfref/z/zep.html)
 * [`wireshark:epan/dissectors/packet-zep.c`](https://code.wireshark.org/review/gitweb?p=wireshark.git;a=blob_plain;f=epan/dissectors/packet-zep.c;hb=HEAD)



Encapsulation in PCAP
---------------------

To make Wireshark decode ZEP packets, it should be encapsulated in an UDP
packet sent to port `17754` like shown in the [Sewio - OpenSniffer](http://www.sewio.net/open-sniffer/) image
![www.sewio.net/sniffer_encapsulation.jpg](http://www.sewio.net/wp-content/uploads/2013/12/sniffer_encapuslation-1024x395.jpg)


The encapsulation is performed manually by
[aggregation-tools:iotlabaggregator/zeptopcap.py](https://github.com/iot-lab/aggregation-tools/blob/master/iotlabaggregator/zeptopcap.py)
on packet reception by the `sniffer_aggregator`.



### Source ###

 * [wiki.wireshark.org:IEEE_802.15.4#Discussion](http://wiki.wireshark.org/IEEE_802.15.4#Discussion)


 * [www.sewio.net - Open-Sniffer](http://www.sewio.net/open-sniffer/how-sniffer-works/)
 * [LibpcapFileFormat](http://wiki.wireshark.org/Development/LibpcapFileFormat)
 * [tcpdump.org/linktypes.html](http://www.tcpdump.org/linktypes.html)
 * [Simple write pcap from python](http://www.codeproject.com/Tips/612847/Generate-a-quick-and-easy-custom-pcap-file-using-P)

