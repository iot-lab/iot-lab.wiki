[FreeRTOS](FreeRTOS-support) | [Contiki](Contiki-support) | [OpenWSN](OpenWSN-support) | [RIOT](Riot-support) | [TinyOS](TinyOS-support) | **[Zephyr](Zephyr-support)** | [Linux](Linux-support)

Zephyr support for some IoT-LAB nodes is provided directly by the
[Zephyr project](https://github.com/zephyrproject-rtos/zephyr) on GitHub.

Node type    |  Sources
-----------     |  ----------
 Arduino Zero   |  [zephyr/boards/arm/arduino_zero](/zephyrproject-rtos/zephyr/tree/master/boards/arm/arduino_zero)
 ST-LRWAN1      |  [zephyr/boards/arm/b_l072z_lrwan1](/zephyrproject-rtos/zephyr/tree/master/boards/arm/b_l072z_lrwan1)
 ST-IOTNODE     |  [zephyr/boards/arm/disco_l475_iot](/zephyrproject-rtos/zephyr/tree/master/boards/arm/b_l475_iot)
 nRF52840DK     |  [zephyr/boards/arm/nrf52840_pca10056](/zephyrproject-rtos/zephyr/tree/master/boards/arm/nrf52840_pca10056)
 NRF52DK        |  [zephyr/boards/arm/nrf52_pca10040](/zephyrproject-rtos/zephyr/tree/master/boards/arm/nrf52_pca10040)
 nRF51DK        |  [zephyr/boards/arm/nrf51_pca10028](/zephyrproject-rtos/zephyr/tree/master/boards/arm/nrf51_pca10028)
 FRDM-KW41Z     |  [zephyr/boards/arm/frdm_kw41z](/zephyrproject-rtos/zephyr/tree/master/boards/arm/frdm_kw41z)
 Micro:bit      |  [zephyr/boards/arm/bbc_microbit](/zephyrproject-rtos/zephyr/tree/master/boards/arm/bbc_microbit)

See Zephyr [Getting Started](https://docs.zephyrproject.org/latest/getting_started/getting_started.html)
on the Zephyr project website.

### Using the SDK on SSH frontends

The Zephyr SDK is installed on all IoT-LAB SSH frontends in
`/opt/zephyr-sdk-<version>`. Current version is 1.0.0.

You can activate it by simply running:

    $ source /opt/zephyr.source

This command will also update your `$PATH` variable in order to include a very
recent version of CMake (>= 3.13), which is required by the Zephyr build
system.

<!--
### Tutorials

See the tutorials on the [IoT-LAB page](https://www.iot-lab.info/tutorials/):
 * [Get and compile a Zephyr sample for nRF52840DK nodes](https://www.iot-lab.info/tutorials/zephyr-compilation-nr52840dk/)
 * [Get and compile a Zephyr sample for nRF51DK nodes](https://www.iot-lab.info/tutorials/zephyr-compilation-nrf51dk/)

-->
