IoT-LAB M3 nodes feature two types of flash memory:

* on-chip flash (512KB) - this is the one containing the firmware
* external NOR flash (64MB)

Both flash memories can be read and written from the micro-controller code using specific APIs.  As is usual with flash, an erase operation should be performed prior to writing. 

Openlab provides two separate APIs, one for each type of flash, both available in FreeRTOS and Contiki.  APIs offer write and erase primitives, and reading the flash is either performed directly in mapped memory or via a specific read primitive. 

Below are code examples showing how to use the relevant APIs.

* [external flash API example](https://github.com/iot-lab/openlab/blob/master/appli/iotlab_examples/nvram/main.c)
* [on-chip flash API example](https://github.com/iot-lab/contiki/blob/master/examples/openlab/stm32-flash/stm32-flash.c)
