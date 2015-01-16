# Introduction
RIOT is an operating system designed for the particular requirements of Internet of Things (IoT) scenarios. These requirements comprise a low memory footprint, high energy efficiency, real-time capabilities, a modular and configurable communication stack, and support for a wide range of low-power devices. RIOT is open for users who are welcome to contribute to it (see [this page] (https://github.com/RIOT-OS/RIOT/wiki/Contributing-to-RIOT)).

Previous demonstrations and tutorials about RIOT usage have been published. Inspired from these tutorials (see References Section), this tutorial is a further detailed "Get Started" page of RIOT for the IoT-LAB users with M3 nodes. In particular, we explain how to:
* Get RIOT and compile it.
* Launch experiments with [IoT-LAB M3 nodes] (https://github.com/iot-lab/iot-lab/wiki/Hardware_M3-node).
* Run RIOT with two examples from RIOT repository: data exchange between two nodes and the [RPL routing protocol] (https://tools.ietf.org/html/rfc6550).
* We explain how to use the [Foren6] (http://cetic.github.io/foren6/) tool (a [6LoWPAN] (http://en.wikipedia.org/wiki/6LoWPAN) network analysis tool) to diagnose in realtime the experiment and visualize the routing structure of RPL.

# Get RIOT and compile it

**Download RIOT**

RIOT is available as a GIT repository in GitHub. For new users of GIT, [this page] (https://help.github.com/articles/good-resources-for-learning-git-and-github/) provides good resources for Learning Git and GitHub.
```
git clone git://github.com/RIOT-OS/RIOT.git
```

**Compiling RIOT** 

######1 On the frontend of IoT-LAB: 
For the IoT-LAB users, IoT-LAB provides the toolchain to compile RIOT, so we can easily use it.

`<login>@<site>:~/iot-lab$ make setup-riot`
`make setup-riot`

`git clone https://github.com/RIOT-OS/RIOT.git parts/RIOT`

`Cloning into 'parts/RIOT'...`
...

`<login>@<site>:~/iot-lab$ cd parts/RIOT`

######2 On your computer:
Depending on the hardware you want to use, you need to first install a corresponding toolchain.
The toolchains needed for RIOT for different platforms are available [here] (https://github.com/RIOT-OS/RIOT/wiki/RIOT-Platforms). 
For this tutorial, we compile RIOT for the M3 IoT-LAB boards. We need the GCC compiler for ARM.
Proceed with the following steps (as [in] (https://launchpad.net/~terry.guo/+archive/ubuntu/gcc-arm-embedded)):
- Step1: Inside Ubuntu, open a terminal and input
  ``sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded``
- Step2: Continue to input
  ```sudo apt-get update```
- Step3: Install toolchain
  ```sudo apt-get install gcc-arm-none-eabi```

Manually, for the IoT-Lab nodes we recommend to use gcc-arm-embedded toolchain that can be downloaded [here] (https://launchpad.net/gcc-arm-embedded).
You need to:
- download the 4_8-2014q1 version in /opt folder for instance.
- ```cd /opt; sudo tar -xvf gcc-arm-none-eabi-4_8-2014q1-20140314-linux.tar.bz2 -C .```
- add the bin folder to your PATH by adding the following line to your ~/.bashrc file:
```export PATH="$PATH:/opt/gcc-arm-none-eabi-4_8-2014q1/bin```


# Run first example 
The first example we consider is provided with RIOT repository: RIOT/examples/default/main.c.

**Compile the example** 
To compile this example: 
```
[PATH to RIOT]/RIOT/examples/default$BOARD=iot-lab_M3 make all
```
The generated ".elf" file is: 
```
[PATH to RIOT]/RIOT/examples/default/bin/iot-lab_M3/default.elf
```
**Launch the experiment**

IoT-LAB provides a web portal for reserving nodes, submitting experiments, flashing nodes, etc. Submitting an experiment with the IoT-LAB M3 nodes is documented [here] (https://www.iot-lab.info/tutorials/submit-an-experiment-with-web-portal-and-m3-nodes/).
Now we run our example using the IoT-LAB platform with the following setting:
- Experiment Name: `RIOT` for instance
- Select `6 M3 nodes` from `Grenoble site`
- Experiment duration is 120 minutes for instance

![Run Experiment](_Tutorials/RIOT-Images/experiment.png)
- Then click `Next`
- Upload the firmware `default.elf`
- Select M3 nodes, the profile you want to associate to your experiment if any, and the firmware
- Click on Submit to submit your experiment

![Upload Firmware](_Tutorials/RIOT-Images/experiment2.png)

**Monitor the experiment**
* Connect to the SSH frontend of the experiment site: open two terminals and type on each of them:
````
ssh <login>@grenoble.iot-lab.info
 ````
* We can access the serial port of each device (nodes m3-6 and m3-8 in this example); on each terminal type:
````
<login>@grenoble:~$nc m3-6 20000
````
````
<login>@grenoble:~$nc m3-8 20000
````
* Type `help` to explore available commands on the devices:
````
<login>@grenoble:~$ nc m3-6 20000
help
> help
Command              Description
---------------------------------------
reboot               Reboot the node
ps                   Prints information about running threads.
isl29020_init        Initializes the isl29020 sensor driver.
isl29020_read        Prints data from the isl29020 sensor.
lps331ap_init        Initializes the lps331ap sensor driver.
lps331ap_read        Prints data from the lps331ap sensor.
l3g4200d_init        Initializes the l3g4200d sensor driver.
l3g4200d_read        Prints data from the l3g4200d sensor.
lsm303dlhc_init      Initializes the lsm303dlhc sensor driver.
lsm303dlhc_read      Prints data from the lsm303dlhc sensor.
addr                 Gets or sets the address for the transceiver
eui64                Gets or sets the EUI-64 for the transceiver
chan                 Gets or sets the channel for the transceiver
txtsnd               Sends a text message to a given node via the transceiver
pan                  Gets or sets the pan id for the transceiver
monitor              Enables or disables address checking for the transceiver
````
* For instance, type addr to get the default address of the device:
```
addr
> addr
[transceiver] got address: 65535

```
* Type `addr some-value` to set the address to `some-value`, for instance choose 12 and 34 for the devices selected above:
```
addr 12
> addr 12
[transceiver] trying to set address 12
[transceiver] got address: 12
```
```
addr 34
> addr 34
[transceiver] trying to set address 34
[transceiver] got address: 34

```
* Now, we can perform send/receive between the two nodes, on node 12, use `txtsnd` command to send a packet with "Hello!!" payload to node 34. Node 34 receives the packet and reports some information like the packet source etc. 

```
> txtsnd 34 "Hello!!"
[transceiver] Sending packet of length 8 to 34: Hello!!
[transceiver] Packet sent: 18

```
```
> Got radio packet:
	Length:	19
	Src:	0
	Dst:	34
	LQI:	178
	RSSI:	0
Payload Length:8
Payload:Hello!!

```
* Notice that we can access serial port directly from the local computer: 
```
<local-computer>$ ssh -L 2001:m3-<id>:20000 <login>@grenoble.iot-lab.info
```
Then:
```
nc localhost 2001
```

## RPL example on RIOT
[RPL] (https://tools.ietf.org/html/rfc6550) is an IPv6 Routing Protocol for Low-Power and Lossy Networks. RPL provides a mechanism for multipoint-to-point and point-to-point communications. RPL routing is based on DAG (Directed Acyclic Graph) structures. 
RIOT provides an implementation of the RPL routing protocol. An example is also provided in the `examples/rpl_udp` folder. In the following, we compile and run this example on M3 IoT-LAB nodes.
* Compile the example:
```
[PATH TO RIOT]/examples/rpl_udp/$BOARD=iot-lab_M3 make all
```
(Note: as of 16 january 2015, compilation may block, see [section below](#fix-rpl-compilation) for a fix)

This will generate an `.elf` file:
```
[PATH TO RIOT]/examples/rpl_udp/bin/iot-lab_M3/rpl_udp.elf
```
* We now submit an experiment using M3 IoT-LAB nodes and flash nodes with the generated firmware.
* In RPL, two types of nodes are used: simple router nodes and root nodes (the root of the DAG). We can initialize node type by typing:
 
    * on node 2 and 3 type `init n`
	```
	init n
	> init n
	INFO: Initialize as routing node on address 20098
	6LoWPAN and RPL initialized.
	[at86rf231] channel out of range!
	Channel set to 10
	Transport layer initialized
	```
    * on node 1, type `init r` 
	```
	init r
	> init r
	INFO: Initialize as routing root on address 31833
	6LoWPAN and RPL initialized.
	[at86rf231] channel out of range!
	Channel set to 10
	Transport layer initialized
	```
    * It is advised to start all nodes before running the root node, because the interval for sending root messages increases over time.
* Nodes start sending RPL messages:
```
IPv6 datagram received (next header: 3A) from fe80::ff:fe00:7c59 
```
* To show the dodag at any node, we can use the dodag command:
```
dodag
---------------------------
Part of Dodag:
fe80::ff:fe00:7c59
my rank: 512
my preferred parent:
fe80::ff:fe00:7c59
---------------------------
```
* At node 1 (the root), this command returns:
```
dodag
---------------------------
Part of Dodag:
fe80::ff:fe00:7c59
my rank: 256
---------------------------
```
* Show the routing table, at the root for instance:
```
route
--------------------------------------------------------------------
Routing table
 #    target              next hop            lifetime
--------------------------------------------------------------------
 000: fe80::ff:fe00:4e82  fe80::ff:fe00:4e82  321
 001: fe80::ff:fe00:748c  fe80::ff:fe00:4e82  306
--------------------------------------------------------------------
 2 routing table entries
```

# Use Foren6 to visualize the network
At this part, we explain how to use the Foren6 tool to analyse the network.
[Foren6](http://cetic.github.io/foren6/) is non-intrusive 6LowPan network analysis tool provided by the Belgian research center CETIC. Foren6 uses sniffers to capture 6LoWPAN traffic and renders the network state in a graphical user interface. 
Foren6 performs its analysis either on pcap files or 'snif' real-time streams. We use Foren6 to visualize the RPL tree built in our experimentation. IoT-LAB provides a mote firmware whose purpose is to capture radio traffic around an IoT-LAB node and stream it on its serial line. This firmware can be found in [the openlab github project] (https://github.com/iot-lab/openlab/tree/master/appli/iotlab_tests/foren6_sniffer). It must be compiled and flashed on one or several nodes near the nodes experiment. Also, the compiled version of this firmware can be found [here] (http://github.com/iot-lab/iot-lab/wiki/_Contributions/Firmwares/foren6_sniffer.elf).

* The first step is to launch an experiment with some nodes and flash them with the firmware of the sniffer. Notice that sniffers should be near the RPL nodes to be able to capture data. We select 3 nodes and flash them as sniffers: let us say: m3-2, m3-7 and m3-9.

* Foren6 is available on [GitHub] (https://github.com/cetic/foren6). However, the analyzer module in this version does not support short addresses. We provide a new version available [here] (https://github.com/ichrak-amdouni/foren6).

* Now we need to connect Foren6 to the sniffers to visualize their binary stream. Indeed, sniffers generate a serial output binary stream with some 'SNIF' text header. This serial line output can be read on an ethernet socket (port 20000) on the Gateway of the corresponding node. We can tunnel this stream from the Iot-LAB front-end to the local desktop:

    * For each sniffer, we can do (while modifying the identifier of the node and the port number):
	```
	ssh <login>@site.iot-lab.info -L 40001:m3-2:20000 
	```
    * The port 40001 of your machine can be used to read data captured by the sniffer m3-2:
	```
	nc 127.0.0.1 40001
	```

    * The next step consists in linking this stream to a pseudo tty (/tmp/mytty1 for the port 40001), thanks to this socat command:
	```
	socat TCP4:127.0.0.1:40001 pty,link=/tmp/mytty1,raw
	```
     * Now, we can run Foren6:
	```
	foren6/$ make run
	```
     * We should set the Foren6 interface to the files /tmp/mytty1, /tmp/mytty2 and /tmp/mytty3:
	![Foren6 setting](_Tutorials/RIOT-Images/foren6-setting.png)

    * Now, we can see the RPL tree on Foren6 interface. 
	![RPL Tree](_Tutorials/RIOT-Images/tree.png)
 
	Notice that some nodes are not yet connected to the tree. 


# References

This tutorial is based on the materials on the following links:

* [IoT-LAB launch experiment with M3 nodes]
(https://www.iot-lab.info/tutorials/get-compile-a-m3-firmware-code/)

* [Toolchain for M3 nodes]
(https://github.com/iot-lab/iot-lab/wiki/FAQ_Gcc_arm_versions)

* [RIOT Quick Start Guide](https://github.com/RIOT-OS/RIOT/wiki/Quick-Start-Guide)

* [RIOT Wiki] (https://github.com/RIOT-OS/RIOT/wiki/Introduction)

* [IoT Boards supported by RIOT] (https://github.com/iot-lab/iot-lab/wiki/Riot-support)

* ["Get Started" Tutorial about RIOT]
(http://www.codeproject.com/Articles/840499/RIOT-Tutorial)

* [Using Foren6 for IoT-LAB Experiment] (https://github.com/iot-lab/iot-lab/wiki/Using-Foren6-to-diagnose-in-realtime-your-6LoWPAN-experiment)

-----

### Fix RPL Compilation ###

Note: as of 16 january 2015, compilation may block, Gaëtan Harter proposed the following change in
the file `examples/rpl_udp/Makefile`:

```
    harter@devgrenoble:~/iot-lab/parts/RIOT/examples/rpl_udp$ git diff
    diff --git a/examples/rpl_udp/Makefile b/examples/rpl_udp/Makefile
    index 2ab05c8..b24478b 100644
    --- a/examples/rpl_udp/Makefile
    +++ b/examples/rpl_udp/Makefile
    @@ -27,13 +27,13 @@ CFLAGS += -DDEVELHELP
    # Change this to 0 show compiler invocation lines by default:
    QUIET ?= 1

    -# get rid of the mandatory RPL warning
    -ifeq ($(shell $(CC) -Wno-cpp -E - 2>/dev/null >/dev/null dev/null ; echo $$?),0)
    -       ifeq ($(shell LANG=C $(CC) -Wno-cpp -E - 2>&1 1>/dev/null dev/null | grep warning: | grep -- -Wno-cpp),)
    -               CFLAGS += -Wno-cpp
    -       endif
    -endif
    -
    +#     # get rid of the mandatory RPL warning
    +#     ifeq ($(shell $(CC) -Wno-cpp -E - 2>/dev/null >/dev/null dev/null ; echo $$?),0)
    +#      ifeq ($(shell LANG=C $(CC) -Wno-cpp -E - 2>&1 1>/dev/null dev/null | grep warning: | grep -- -Wno-cpp),)
    +#              CFLAGS += -Wno-cpp
    +#      endif
    +#     endif
    +
    BOARD_INSUFFICIENT_RAM := chronos msb-430h redbee-econotag telosb wsn430-v1_3b wsn430-v1_4 z1 samr21-xpro

    # arduino-mega2560: time.h missing from avr-libc
```