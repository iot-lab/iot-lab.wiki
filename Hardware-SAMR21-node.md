The SAMR21 open node is based on an [Atmel SAM R21 Xplained Pro evaluation kit](http://www.atmel.com/Images/Atmel-42243-SAMR21-Xplained-Pro_User-Guide.pdf) built on top of an Atmel ARM Cortex M0 micro-controller. This new open node also contains an IEEE 802.15.4 Atmel radio interface at 2.4 GHz.

<div style="text-align:center"><img src="http://www.atmel.com/Images/SAM_R21_Xplained_Pro_angled_view.jpg"/></div>

The SAMR21 Open Node can reset, debug and program the ARM Cortex M0 through the embedded debugger (EDBG) connected to the gateway USB port. This component also allows a UART connection to the M0. The input power source is configured through the power management.

## IoT-LAB special configuration

The serial connection baudrate is configured at **115200 bauds**.

## Schematics and Datasheets

In details, the main hardware components  contained in the node are :
  * [ATSAMR21G18A](http://www.atmel.com/Images/Atmel-42223%E2%80%93SAM-R21_Datasheet.pdf) (48 MHz, 32bits, 32kB RAM, 256kB flash)
  * Radio interface 2.4 GHz [AT86RF233](http://www.atmel.com/images/Atmel-8351-MCU_Wireless-AT86RF233_Datasheet.pdf)
  * One on-board LED (orange)

## Extensions with sensors

Some nodes in **Saclay site (custom-1 to custom-5)** are equipped with [Atmel I/01 Xplained extension](http://www.atmel.com/images/atmel-42078-io1-xplained-pro_user-guide.pdf). On those nodes, extra sensors are also available:
  * a Light sensor [Vishay TEMT600](http://www.vishay.com/docs/81579/temt6000.pdf)
  * a Temperature sensor [Atmel AT30TSE758](http://www.atmel.com/Images/Atmel-8751-DTS-AT30TSE752-754-758-Datasheet.pdf)
  * an extra LED (orange)
  * a microSD Card Connector

## Example firmware

IoT-LAB provides an [example firmware](https://raw.githubusercontent.com/wiki/iot-lab/iot-lab/firmwares/custom/samr21-default.elf) that can be tested on SAMR21 board.
This firmware is based on [RIOT-OS default example](https://github.com/RIOT-OS/RIOT/tree/master/examples/default). It uses the [saul](http://doc.riot-os.org/group__drivers__saul.html) automatic device initialization and can interact with the I/O1 Xplained extension (only temperature sensor and LED are supported for the moment).
Example of RIOT shell commands:
<pre>
% list available commands
help
% list network interface
ifconfig
% broadcast a message
txtsnd 4 bcast "Hello IoT-LAB"
% read temperature sensor
saul read 0
</pre>


