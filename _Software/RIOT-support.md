[FreeRTOS](FreeRTOS-support) | [Contiki](Contiki-support) | [OpenWSN](OpenWSN-support) | **[RIOT](Riot-support)** | [TinyOS](TinyOS-support) | [Linux](Linux-support)

RIOT support for WSN430, M3, Atmel SAMR21 XPlained, Arduino Zero and ST B-L072Z-LRWAN1 nodes is provided directly by the RIOT project on GitHub.

Node type    |  Sources
-----------     |  ----------
 M3             |  [RIOT/boards/iotlab-m3](/RIOT-OS/RIOT/tree/master/boards/iotlab-m3)
 WSN430     |  [RIOT/boards/wsn430 (1.3b)](/RIOT-OS/RIOT/tree/master/boards/wsn430-v1_3b), [RIOT/boards/wsn430 (1.4)](/RIOT-OS/RIOT/tree/master/boards/wsn430-v1_4)
 SAMR21        |  [RIOT/boards/samr21-xpro](/RIOT-OS/RIOT/tree/master/boards/samr21-xpro)
 Arduino Zero  |  [RIOT/boards/arduino-zero](/RIOT-OS/RIOT/tree/master/boards/arduino-zero)
 ST-LRWAN1     |  [RIOT/boards/b-l072z-lrwan1](/RIOT-OS/RIOT/tree/master/boards/b-l072z-lrwan1)

See [RIOT Quick Start Guide](https://github.com/RIOT-OS/RIOT/wiki/Quick-Start-Guide) in the RIOT wiki.

### GNU Toolchain for ARM

With recent versions of RIOT (2018.01+), the default version of the GNU Toolchain for ARM (4.9) doesn't work.
RIOT recommends to use 7.2+. See [this page](Versions-of-the-GNU-toolchain-for-ARM) for details on how to use it on IoT-LAB.

### Tutorials

See the [RIoT-LAB tutorial](http://www.riot-os.org/files/riotlab-tutorial.pdf) and the tutorials on the [IoT-LAB page](https://www.iot-lab.info/tutorials/):
 * [Get and compile one RIOT OS example for M3 nodes](https://www.iot-lab.info/tutorials/riot-compilation/)
 * [RIOT default example for M3 nodes](https://www.iot-lab.info/tutorials/riot-os-example-for-m3/)
 * [Use Atmel SAMR21 Xplained Nodes](https://www.iot-lab.info/tutorials/use-samr21-nodes/)
 * [Running RPL routing with RIOT on M3 nodes](https://www.iot-lab.info/tutorials/rpl-riot)
 * [Public IPv6/6LoWPAN network on M3 nodes](https://www.iot-lab.info/tutorials/riot-public-ipv66lowpan-network-with-m3-nodes/)
 * [Public IPv6/6LoWPAN network on A8-M3 nodes](https://www.iot-lab.info/tutorials/riot-public-ipv66lowpan-network-with-a8-m3-nodes/)
 * [CoAP server with public IPv6/6LoWPAN network on M3 nodes](https://www.iot-lab.info/tutorials/coap-using-riot-with-m3-nodes)
 * [CoAP server with public IPv6/6LoWPAN network on A8-M3 nodes](https://www.iot-lab.info/tutorials/coap-riot-with-a8-m3-nodes/)
 * [MQTT-SN with RIOT on A8-M3 nodes](https://www.iot-lab.info/tutorials/mqtt-sn-using-riot-with-a8-m3-nodes)