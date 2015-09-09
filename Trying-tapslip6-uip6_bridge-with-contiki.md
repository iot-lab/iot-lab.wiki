Code is on 'contiki/uip6_bridge_iotlab' branch.
I may rebase it.

https://github.com/iot-lab/contiki/tree/uip6_bridge_iotlab/tools/iotlab


Compilation
-----------

* `slip.c`
    * handle 'set_sniffer_mode'
    * handle 'set_normal_mode'
    * handle 'set_channel'

* `sicslow_ethernet`
    * Change MTU

* `uip6-bridge-tap.c`
    * Change baudrate to 500000

* `tapslip6.c`
    * Allow baudrate 500000
    * Switch from 'ifconfig' to 'ip', issues with some commands
        * It forced to put addresses and put interfaces up manualy

Running
-------

Compile for 'iotlab-a8-m3'
Compile tapslip6

Flash firmware

    flash_a8_m3  uip6-bridge-tap.iotlab-a8-m3

THEN run tapslip6

    root@node-a8-1:~/A8/tapslip# ./tapslip6 -s /dev/ttyA8_M3 -B 500000 -p aaaa::/64 -vvv
    slip started on ``/dev/ttyA8_M3''
    opening: tap0
    opened device ``/dev/tap0''
    Setting sniffer mode to 0.
    *** Gateway's MAC address: 02:00:00:00:00:00:b5:64
    ip link set dev tap0 down
    ip link set dev tap0 addr 02:00:00:00:b5:64
    ip link set dev tap0 up
    ip addr add aaaa::200:0:0:b564/64 dev tap0
    sysctl -w net.ipv6.conf.all.forwarding=1
    net.ipv6.conf.all.forwarding = 1
    ip addr show tap0

    13: tap0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast qlen 500
        link/ether 02:00:00:00:b5:64 brd ff:ff:ff:ff:ff:ff
        inet6 aaaa::200:0:0:b564/64 scope global tentative 
           valid_lft forever preferred_lft forever
        inet6 fe80::ff:fe00:b564/64 scope link tentative 
           valid_lft forever preferred_lft forever
    Sending our MAC.
    Writing to serial  len: 90
    Writing to serial  len: 90
    Writing to serial  len: 130
    Writing to serial  len: 78


Testing
-------

    ping6 aaaa::200:0:0:a461
    PING aaaa::200:0:0:a461 (aaaa::200:0:0:a461): 56 data bytes
    64 bytes from aaaa::200:0:0:a461: seq=0 ttl=64 time=112.426 ms
    64 bytes from aaaa::200:0:0:a461: seq=1 ttl=64 time=103.485 ms
    64 bytes from aaaa::200:0:0:a461: seq=2 ttl=64 time=111.298 ms
    64 bytes from aaaa::200:0:0:a461: seq=3 ttl=64 time=110.352 ms


Improvements
------------

* Find why there is this "200:" in the ip address, is that a problem?
* Use this with wireshark on the side to check compression, for the moment there is None
