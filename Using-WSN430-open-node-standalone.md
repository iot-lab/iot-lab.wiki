1 - on your computer, you need to install (on ubuntu/debian)
 * msp gcc compiler: ```> sudo apt-get install gcc-msp430```
 * msp gdb client:  ```> sudo apt-get install gdb-msp430```
 * mspdebug programmmer : ```> sudo apt-get install mspdebug```

2 - Then configure your account to allow flashing the node as your regular user. Put yourself in the `dialout` group:
```
sudo usermod -a -G dialout $USER
# Then logout/login to make it effective
```

3 - Plug the WSN430 node and [MSP430-JTAG-TINY-V2](https://www.olimex.com/Products/MSP430/JTAG/MSP430-JTAG-TINY-V2/) on your PC
*  For hardware connections see [openwsn](https://openwsn.atlassian.net/wiki/plugins/gliffy/viewer.action?inline=false&pageId=688171&attachmentId=33980429&name=wsn430_connections&lastPage=%2Fpages%2Fviewpage.action%3FpageId%3D688171)
* Plug the jtag on your PC through USB lines then you can see 1 Linux usb port :
    ```/dev/ttyACM0``` for jtag programming


4 - Flash a wsn430 example on the node 
 * clone [wsn430](https://github.com/iot-lab/wsn430.git)
 * compile the [tutorial](https://github.com/iot-lab/wsn430/tree/master/appli/tutorial) example
 * program the wsn430
```
       > git clone https://github.com/iot-lab/wsn430
       > cd wsn430/appli/tutorial/
       > make
       > mspdebug -j -d /dev/ttyACM0 olimex 'prog tutorial_cc2420.elf'
```
 * if you want to reset the node : ```> mspdebug -j -d /dev/ttyACM0 olimex 'reset'```
 * if you want to erase the node : ```> mspdebug -j -d /dev/ttyACM0 olimex 'erase'```

That's it !

5 - If you have firmware with uart interaction (printf,..), you can use miniterm (python-serial package) and a serial over usb converter (here mapped to /dev/ttyUSB0).
```
      > miniterm.py /dev/ttyUSB0 115200
        --- Miniterm on /dev/ttyUSB0: 115200,8,N,1 ---
        --- Quit: Ctrl+]  |  Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H ---
        IoT-LAB Simple Demo program
        Type command
	    h:	print this help
	    t:	temperature measure
	    l:	luminosity measure
	    s:	send a radio packet
       cmd > 
```
6 - For debug: the mspdebug can act as a GDB server (monitor) that listens by default to port 2000.
```
    > cd wsn430/appli/tutorial/
    > mspdebug -j -d /dev/ttyACM0 olimex 'gdb'
    > ....
    > Bound to port 2000. Now waiting for connection...
 ```
 In a new terminal, start the debugging session by connecting to the resulting gdb server:
 ```
    > msp430-gdb tutorial_cc2420.elf 
    Reading symbols from /tmp/wsn430/appli/tutorial/tutorial_cc2420.elf...done.
   (gdb) target remote localhost:2000
     Remote debugging using localhost:2000
     0x0000ffff in __ivtbl_16 ()
  (gdb) monitor prog tutorial_cc2420.elf
    Erasing...
    Programming...
    Writing 4096 bytes at 4000 [section: .text]...
    Writing 4096 bytes at 5000 [section: .text]...
    Writing  958 bytes at 6000 [section: .text]...
    Writing  404 bytes at 63be [section: .rodata]...
    Writing    6 bytes at 6552 [section: .data]...
    Writing   32 bytes at ffe0 [section: .vectors]...
    Done, 9592 bytes total
  (gdb) tb main
    Temporary breakpoint 1 at 0x4044: file main.c, line 241.
  (gdb) c
    Continuing.
    Temporary breakpoint 1, hardware_init () at main.c:153
    153	    set_mcu_speed_xt2_mclk_8MHz_smclk_1MHz();
  (gdb) c
```
At any time, you can type Ctrl+C to stop the running program. Ctrl+D to quit the debugging session.
