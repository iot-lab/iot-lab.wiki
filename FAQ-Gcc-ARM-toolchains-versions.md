By **default**, the GNU Toolchain for ARM version installed on the IoT-LAB SSH frontends is **4.9.3** provided by [ARM](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm):

Example on the Saclay SSH frontend:

    <your computer>$ ssh <user>@saclay.iot-lab.info
    <user>@saclay:~$ arm-none-eabi-gcc --version
    arm-none-eabi-gcc (GNU Tools for ARM Embedded Processors) 4.9.3 20150303 (release)
    [ARM/embedded-4_9-branch revision  221220]
    Copyright (C) 2014 Free Software Foundation, Inc.
    This is free software; see the source for copying conditions.  There is NO
    warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

The latest version of the GNU Toolchain for ARM (**7.2**) is also installed on the SSH frontends in **/opt/gcc-arm-none-eabi-7-2017-q4-major/bin**.
This location is not added to the `$PATH` variable so in order to use this version instead of the default, the `$PATH` has to be updated.
This has to be done by each user (either by editing his `~/.bashrc` or by exporting a new `$PATH` variable in the current shell):

    <user>@saclay:~$ export PATH=/opt/gcc-arm-none-eabi-7-2017-q4-major/bin:$PATH
    <user>@saclay:~$ arm-none-eabi-gcc --version
    arm-none-eabi-gcc (GNU Tools for Arm Embedded Processors 7-2017-q4-major) 7.2.1 20170904 (release)
    [ARM/embedded-7-branch revision 255204]
    Copyright (C) 2017 Free Software Foundation, Inc.
    This is free software; see the source for copying conditions.  There is NO
    warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.


To Install the toolchain arm-gcc