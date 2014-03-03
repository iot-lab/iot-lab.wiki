[FreeRTOS](FreeRTOS-support) | [Contiki](Contiki-support) | **[Riot](Riot-support)** | [TinyOS](TinyOS-support) | [Linux](Linux support)

Riot support for WSN430 and M3 nodes is provided directly by the RIOT project on github, through two different dev environment.
On M3 nodes, use RIOT-OS third-party  boards repo.
On WSN430 nodes, support is provided directly in-tree. 

Node type       |  Dev env
-----------     |  ----------
 M3             |  [RIOT-OS](/RIOT-OS/thirdparty_boards/tree/master/iot-lab_M3)
 WSN430         |  [riot/wsn430 (1.3b)](/RIOT-OS/RIOT/tree/master/boards/wsn430-v1_3b), [riot/wsn430 (1.4)](/RIOT-OS/RIOT/tree/master/boards/wsn430-v1_4)


## How to get started?
### Prerequisites

To compile RIOT you need at least msp430-gcc version 4.6.3, this version comes with ubuntu quantal (12.10), debian wheezy, fedora 18 and their successors. The msp430-gcc on senslab is currently version 3.2.3 and can't be used to compile RIOT. Also the msp430-gcc shipped with ubuntu 12.04 LTS percise has been reported as not working.

### Get the code

Clone RIOT from the offical github page (https://github.com/RIOT-OS/). You will need at least RIOT and the boards repository. Additional the projects repository contains some sample applications.

### Step by step example

This example will create the sample hello-world project for RIOT.

First clone the three github projects in one folder.

```
git clone https://github.com/RIOT-OS/RIOT.git
git clone https://github.com/RIOT-OS/boards.git
git clone https://github.com/RIOT-OS/projects.git
```

Change into the projects/hello-world directory and open the Makefile in any editor of your choice.

You have to set the BOARD variable to either ``export BOARD=wsn430-v1_3b`` or ``export BOARD=wsn430-v1_4`` depending on the node you want to use.

Close your editor and call make in the hello-world directory. A folder called bin will be created, containing among other files a hex file which you can flash via the senslab portal on the node. The output can be seen when connecting with netcat to port 20000 of the node.

The code of the hello-world application can be customized in main.c.

