Open A8 software support
========================

* Your ssh-frontend public key has already been added to the `authorized_keys` of the board `root` account
* Open A8 boards mount their file-system using NFS.
* The same file-system is shared on all the A8 boards of an experiment.
* The `~/A8` directory is shared with the ssh-frontend `~/A8` directory and mounted with your user permissions.