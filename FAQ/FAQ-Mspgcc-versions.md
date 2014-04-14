WSN430 drivers and examples have been developed for mspgcc3 and are compatible with mspgcc4. On the frontend SSH servers, msp430-gcc version 3.2.3 is installed ([Zolertia archive](http://sourceforge.net/projects/zolertia/files/Toolchain/msp430-z1.tar.gz))

The new uniarch version changed and moved some of the files so the drivers do not compile anymore.

### mspgcc uniarch beta support
***

So either than giving two versions for the drivers, a hack has been added to allow support for all the versions. When using the uniarch version, the included headers should be the ones found in the wsn430-drivers-v1.8/gcc-uniarch/ folder.

The Makefile architecture has been modified to use a Makefile.common found in the wsn430-drivers folder (since v1.8). And the hack is automatically managed by the Makefile.common.

For the moment, only the os-free and the FreeRTOS Makefiles have been updated, if you need to use the new gcc versions other OS’s or compilation toolchain, the trick is to include the patch folder at first, a way is to do

<pre># replace
CC = msp430-gcc
# by
CC = msp430-gcc -I_path-wsn430-drivers-folder_/gcc_uniarch</pre>

It has been tested on all the wsn430-lib, the drivers and the FreeRTOS examples but there may still be some support missing. If you get a problem, please report on iot-lab user mailing list.

### Note on mspgcc versions
***

mspgcc versions and the given headers have changed with time and not all versions are natively supported. Source : mspgcc wiki

**mspgcc3**

The original development by Dmitry Diky and Chris Liechti among others. Version stopped at 3.2.3

**mspgcc4**

mspgcc4 forked to provide MSP430 support on newer versions of the GNU toolchain when mspgcc3 was stuck at gcc 3.2.3 for several years. Versions ≤ 4.4.5

**uniarch**

Uniarch continued the work of mspgcc4, returning those contributions to the mspgcc project and generalizing the infrastructure to support all 300+ variants of the MSP430 microcontroller. The name “uniarch” is no longer used: the project is again simply “mspgcc“. Versions ≥ 4.5.X