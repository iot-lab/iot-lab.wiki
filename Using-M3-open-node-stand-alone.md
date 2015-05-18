1 - on our computer, you need to install
 * gcc arm compiler : see this [FAQ](https://github.com/iot-lab/iot-lab/wiki/FAQ_Gcc_arm_versions)
 * openocd (on ubuntu/debian) : ```> apt-get install openocd```

2 - Plug the M3 node on our PC

 * Plug the M3 node on our PC through USB line, then you can see 2 Linux usb ports :
   * ```/dev/ttyUSB0``` for jtag programmation
   * ```/dev/ttyUSB1``` for printf debug on uart1 

 * Verify that the node is well configured (Manufacturer and Description). The expected output is the following: 

```
   > ./ftdi-devices-list
   FTx232 devices lister by IoT-LAB
   Listing FT2232 devices...
   Found 1 device(s)
   Device 0:
        Manufacturer: IoT-LAB
        Description: M3
        Serial:
   All done, success! 
```

3  - If the node is badly configured, you can reconfigure it, else goto 4
 * download and compile this [code](https://github.com/iot-lab/iot-lab/wiki/firmwares/iotlab-ftdi-utils.tar.gz).
 * ```> ./ftdi-eeprom-config M3```
 * and then plug/unplug the node

4 - Flash an openlab example on the node 
 * clone [openlab](https://github.com/iot-lab/openlab)
 * [compile openlab](https://github.com/iot-lab/openlab/blob/master/README_COMPILING)
 * you can program and flash an openlab example :
```
       > cd build.m3/
       > make flash_test_leds
```
 * if you want to reset the node : ```> make reset```

That's it !

5 - If you have firmware with uart interaction (printf,..), you should use minicom or
      ```miniterm.py``` on our PC.
```
      > miniterm.py /dev/ttyUSB1 500000
      To quit Ctrl+]
```
      You can also use minicom :
     ``` 
        > minicom -s
        * Serial port setup (A) /dev/ttyUSB1
        * (E) 500 000
        * (F) Hardware Flow control NO
        * Modem and Dialing : (A & B = null)
     ```

6 - For debug :
```
    > cd build.m3/
    > make debug
    > arm-none-eabi-gdb bin/test_leds.elf
    >gdb
     Make the connection
    (gdb) target remote localhost:3333
     Launch the program
    (gdb) br main
     Continue
    (gdb) c
    Reset the program to be restarted
     (gdb) monitor reset halt
```