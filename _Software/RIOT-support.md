[FreeRTOS](../FreeRTOS-support) | [Contiki](../Contiki-support) | [OpenWSN](../OpenWSN-support) | **[RIOT](../Riot-support)** | [TinyOS](../TinyOS-support) | [Zephyr](../Zephyr-support) | [Linux](../Linux-support)

RIOT support for all IoT-LAB nodes apart from the legacy WSN430 devices is provided directly by the RIOT project
on GitHub.

Node type    |  Sources
-----------     |  ----------
 M3             |  [RIOT/boards/iotlab-m3](/RIOT-OS/RIOT/tree/master/boards/iotlab-m3)
 A8-M3          |  [RIOT/boards/iotlab-a8-m3](/RIOT-OS/RIOT/tree/master/boards/iotlab-a8-m3)
 SAMR21         |  [RIOT/boards/samr21-xpro](/RIOT-OS/RIOT/tree/master/boards/samr21-xpro)
 Arduino Zero   |  [RIOT/boards/arduino-zero](/RIOT-OS/RIOT/tree/master/boards/arduino-zero)
 ST-LRWAN1      |  [RIOT/boards/b-l072z-lrwan1](/RIOT-OS/RIOT/tree/master/boards/b-l072z-lrwan1)
 ST-IOTNODE     |  [RIOT/boards/b-l475e-iot01a](/RIOT-OS/RIOT/tree/master/boards/b-l475e-iot01a)
 nRF52840DK     |  [RIOT/boards/nrf52840dk](/RIOT-OS/RIOT/tree/master/boards/nrf52840dk)
 NRF52DK        |  [RIOT/boards/nrf52dk](/RIOT-OS/RIOT/tree/master/boards/nrf52dk)
 nRF51DK        |  [RIOT/boards/nrf51dk](/RIOT-OS/RIOT/tree/master/boards/nrf51dk)
 FRDM-KW41Z     |  [RIOT/boards/frdm-kw41z](/RIOT-OS/RIOT/tree/master/boards/frdm-kw41z)
 Firefly        |  [RIOT/boards/firefly](/RIOT-OS/RIOT/tree/master/boards/firefly)
 Micro:bit      |  [RIOT/boards/microbit](/RIOT-OS/RIOT/tree/master/boards/microbit)

See [RIOT Quick Start Guide](https://doc.riot-os.org/index.html#the-quickest-starte) in the RIOT documentation.

### GNU Toolchain for ARM

With recent versions of RIOT (2018.01+), the default version of the GNU Toolchain for ARM (4.9) doesn't work.
RIOT recommends to use 7.2+. See [this page](../Versions-of-the-GNU-toolchain-for-ARM) for details on how to use it on IoT-LAB.

### Tutorials

See the [RIOT wiki](https://github.com/RIOT-OS/RIOT/wiki) and the tutorials on the [IoT-LAB page](https://www.iot-lab.info/learn/):
 * [Get and compile one RIOT OS example for M3 nodes](../Tutorial-about-RIOT-Operating-System-for-IOT-LAB-M3-nodes)
 * [Integration of IoT-LAB into the RIOT buildsystem](https://github.com/RIOT-OS/RIOT/blob/master/dist/testbed-support/README.iotlab.md)
 * [Compile RIOT OS from IoT-LAB SSH frontend](https://www.iot-lab.info/docs/os/riot/)
 * [Public IPv6/6LoWPAN network on M3 nodes](https://www.iot-lab.info/learn/tutorials/riot/riot-public-ipv6-m3/)
 * [Public IPv6/6LoWPAN network on A8-M3 nodes](https://www.iot-lab.info/learn/tutorials/riot/riot-public-ipv6-a8-m3/)
 * [CoAP server with public IPv6/6LoWPAN network on M3 nodes](https://www.iot-lab.info/learn/tutorials/riot/riot-coap-m3/)
 * [CoAP server with public IPv6/6LoWPAN network on A8-M3 nodes](https://www.iot-lab.info/learn/tutorials/riot/riot-coap-a8-m3/)
 * [MQTT-SN with RIOT on A8-M3 nodes](https://www.iot-lab.info/learn/tutorials/riot/riot-mqtt-sn-a8-m3/)
 * [Running RPL routing with RIOT on M3 nodes](https://github.com/RIOT-OS/RIOT/wiki/Tutorial%3A-RIOT-and-Multi-Hop-Routing-with-RPL#routing-with-rpl-using-the-iot-lab-testbed)
