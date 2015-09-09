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

Running
-------

Compile for 'iotlab-a8-m3'
Compile tapslip6

Flash firmware

    flash_a8_m3  uip6-bridge-tap.iotlab-a8-m3

THEN run tapslip6

    ./tapslip6 -s /dev/ttyA8_M3 -B 500000 -p aaaa::/64 -v
    slip started on ``/dev/ttyA8_M3''
    opening: tap0
    opened device ``/dev/tap0''
    Setting sniffer mode to 0.
    *** Gateway's MAC address: 02:00:00:00:00:00:a4:61
    ifconfig tap0 down
    ifconfig tap0 hw ether 02:00:00:00:a4:61
    ifconfig tap0 inet6 up                           # ERRORS
    ifconfig: bad address 'inet6'                    # ERRORS
    ifconfig tap0 inet6 add aaaa::200:0:0:a461/64    # ERRORS - should change this
    ifconfig: bad address 'inet6'
    sysctl -w net.ipv6.conf.all.forwarding=1
    net.ipv6.conf.all.forwarding = 1
    ifconfig tap0

    tap0      Link encap:Ethernet  HWaddr 02:00:00:00:A4:61  
          BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:500 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

    Sending our MAC.


IP address setup
    ip addr add aaaa::
