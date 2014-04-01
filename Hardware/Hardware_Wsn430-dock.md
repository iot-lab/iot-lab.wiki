The WSN430 can be used stand-alone using an additional board called "Dock" and a JTAG programmer which allows to program and debug software on the WSN430.

## JTAG programmer

[[/Images/msp-fet430uif.jpg | MSP-FET430UIF programmer]]

We use the MSP430 USB-DEBUG-Interface [MSP-FET430UIF](http://www.ti.com/tool/msp-fet430uif) from Texas Instrument.

## Dock board

There is two version of the dock board :
  * Version 1 'WSN430 JTAG adapter' with 3 connectors : serial, JTAG, external power (+5v)
  * Version 2 'Senstools WSN430' with 4 connectors : USB, JTAG, external power (+5v)

For the dock baord Version 2 [ [[/Images/pdf.jpg]] ](http://github.com/iot-lab/iot-lab/wiki/Docs/wsn430-doc.pdf)  verify that the hardware patches [ [[/Images/pdf.jpg]] ](http://github.com/iot-lab/iot-lab/wiki/Docs/wsn430-doc-patch.pdf) have been applied. 

[ [[/Images/pdf.jpg]] ](http://github.com/iot-lab/iot-lab/wiki/Docs/3-wsn430-v1.3b-schema.pdf)

Concerning the external power, it is mandatory on the Version 1 and due to a hardware bug, the WSN430 battery must be connected. For the Version 2, the power can be bring by the USB link.





