1 - on our computer, you need to install
     * gcc arm compiler : see this [FAQ](https://github.com/iot-lab/iot-lab/wiki/FAQ_Gcc_arm_version)
     * openocd (on ubuntu/debian) : ```> apt-get install openocd```

2 - To test the tools, you can take an example from openlab
    * clone [openlab](https://github.com/iot-lab/openlab)
    * [compile openlab](https://github.com/iot-lab/openlab/blob/master/README_COMPILING) 
    * Plug the M3 node on our PC through USB line, then you can see
         You can see 2 Linux usb ports :
        * ```/dev/ttyUSB0``` for jtag programmation
        * ```/dev/ttyUSB1``` for printf debug on uart1 
   * you can program and flash an openlab example :
```
       > cd build.m3/
       > make flash_test_leds
```
   * reset the node : ```> make reset```

   That's it !

3 - If you have firmware with uart interaction (printf,..) we must use minicom or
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

4 - For debug :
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