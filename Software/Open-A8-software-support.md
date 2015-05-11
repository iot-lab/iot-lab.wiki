Open A8 software support
========================

Linux Distribution
------------------

* Open A8 are running a customized `OpenEmbedded - Yocto Daisy` Linux distribution.
* Open A8 mount their file-system using NFS.
* The same file-system is shared on all the A8 boards of an experiment.
* The `~/A8` directory is shared with the ssh-frontend `~/A8` directory and mounted with your user permissions.

Filesystem details
------------------

### Volatile Filesystem ###

On an experiment submission, a reference filesystem is extracted and used for all the nodes of the experiment.
It is volatile and will be deleted between two experiments, which means that you can damage it, your next experiment will still work.


### Non-volatile directory ###

A shared non-volatile directory is available in `~/A8/` it is also shared with the ssh frontend.
So if you want to have programs/firmwares available for each experiment, this the place.

Also, if you need a compiled program, compile it in the `~/A8/` directory so it will be available on any experiment.


Access
------

* Accessing the Open A8 board is done by using `ssh root@node-a8-<id>.<site>.iot-lab.info` from the `<site>` frontend.
* Your ssh-frontend public key and your web-portal registered keys have already been added to the `authorized_keys` of the board `root` account
    * web-portal registered keys are added so that you can use a `ProxyCommand` to access nodes if you want to.

Tools
-----

* Building toolchain is available on the boards.
* Node management script based on `openocd` are installed on the node:

    ```
root@node-a8-1:~# find /usr/bin/*_a8_m3
/usr/bin/debug_a8_m3
/usr/bin/flash_a8_m3
/usr/bin/reset_a8_m3
```

I'm missing XXXX program
------------------------

You can compile it from source, or tell it in the users mailing list. We can try to cross-compile it in the OpenEmbedded environment and make it available for all users.

