IoT-LAB gateway nodes can be accessed using ssh via one of the 6 ssh-frontends.
For easy, direct access to gateway nodes, put the following in file ``~/.ssh/config``:
 
```
Host fit-gre
    Hostname fit3-dev.inrialpes.fr
    Port 2222
    User root

Host a8-* m3-* node-a8-*
  HostName %h
  User root
  ProxyCommand ssh fit-gre -W %h:%p
  StrictHostKeyChecking no
```

Note: example above is for nodes located in Grenoble.
