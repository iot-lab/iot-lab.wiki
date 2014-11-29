IoT-LAB nodes are managed per-site and can be accessed via their respective site ssh-frontend.  Each of the 6 sites ssh-frontends expose their M3 & A8 nodes serial ports, and provide ssh proxy for A8 nodes.
For easy, direct ssh access to A8 nodes and for serial port access, put the following in file ``~/.ssh/config``:

```
# IoT-LAB ssh frontends
Host euratech grenoble lille rennes rocquencourt strasbourg
    Hostname %h.iot-lab.info
    User <login>

# IoT-LAB A8 nodes ssh access (grenoble)
Host a8-*
  HostName node-%h
  User root
  ProxyCommand ssh grenoble -W %h:%p
  StrictHostKeyChecking no
```
