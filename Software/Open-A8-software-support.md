Open A8 software support
========================

Linux Distribution
------------------

* Open A8 are running a customized `OpenEmbedded - Yocto Daisy` Linux distribution.
* Open A8 mount their file-system using NFS.
* The same file-system is shared on all the A8 boards of an experiment.
* The `~/A8` directory is shared with the ssh-frontend `~/A8` directory and mounted with your user permissions.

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

