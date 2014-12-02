This page shows how to use the openlab/appli/iotlab_example/gps_synced_sniffer

Overview
--------

4 components:
- radio sniffer outputing zep on serial line
- gps timestamping lib
- `control_node_i2c` lib to get current time
- serial2loopback.py script wrapping zep as udp

Running a demo
--------------

0. grab two A8 nodes in rocquencourt - all have GPS:
   - 1 sniffer node (M3 on A8 and A8 with GPS required)
   - 1 emitter node (M3 only required)

nodes need to be in range radio-wize

1. build M3 firmware files and copy to nodes
2. copy serial2loopback.py to sniffer node
3. flash sniffer and emitter M3's
4. run ./serial2loopback.py on sniffer node
5. run tcpdump -vvv -i lo on sniffer node
6. send packet from emitter node
7. check sniffer node's tcpdump output to see zep packet

Full trace of demo
------------------
```
ssh <login>@rocquencourt.iot-lab.info

Submit experiment 
-----------------
<login>@rocquencourt:~$experiment-cli submit -d 30 -l rocquencourt,a8,2+3

(use auth-cli if this is a first time init)

Compile firmwares
-----------------
<login>@rocquencourt:~$ git clone https://github.com/iot-lab/openlab.git
<login>@rocquencourt:~$ cd openlab/ && mkdir build.a8
<login>@rocquencourt:~$ cd build.a8/ && cmake .. -DPLATFORM=iotlab-a8-m3
<login>@rocquencourt:~$ make tutorial_a8_m3 gps_synced_sniffer

Check that both nodes have booted
---------------------------------
<login>@rocquencourt:~$ ping node-a8-2
<login>@rocquencourt:~$ ping node-a8-3

Copy firmwares and scripts on A8 nodes
--------------------------------------
<login>@rocquencourt:~/openlab/build.a8$ cp bin/gps_synced_sniffer.elf ~/A8/
<login>@rocquencourt:~/openlab/build.a8$ cp bin/tutorial_a8_m3.elf ~/A8/
<login>@rocquencourt:~/openlab/build.a8$ cp ../appli/iotlab_examples/gps_synced_sniffer/serial2loopback.py ~/A8/

Setup sniffer node
------------------
ssh root@node-a8-2
root@node-a8-2:~# flash_a8_m3 ~/A8/gps_synced_sniffer.elf
root@node-a8-2:~# ~/A8/serial2loopback.py & 
root@node-a8-2:~# tcpdump -vvv -i lo

Send a packet from emitter:
---------------------------
ssh rocquencourt.iot-lab.info
ssh root@node-a8-3
root@node-a8-3:~# flash_a8_m3 ~/A8/tutorial_a8_m3.elf
root@node-a8-3:~# miniterm.py --echo /dev/ttyA8_M3 500000
<type return to stop help screen>
<type 's' to send radio packet>
<type crtl-] to exit>

Check the raw tcpdump output
----------------------------

root@node-a8-2:~# tcpdump -vvv -i lo
tcpdump: listening on lo, link-type EN10MB (Ethernet), capture size 65535 bytes
.+13:39:19.520046 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto UDP (17), length 82)
    localhost.localdomain.33421 > localhost.localdomain.17754: [bad udp cksum 0xfe51 -> 0xe6c3!] UDP, length 54
.+13:39:20.653285 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto UDP (17), length 82)
    localhost.localdomain.33421 > localhost.localdomain.17754: [bad udp cksum 0xfe51 -> 0x91e0!] UDP, length 54
.+13:39:23.631435 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto UDP (17), length 82)

Inspect sniffer packets using wireshark from your PC
----------------------------------------------------

make sure you have wireshark installed on your PC and stop tcpdump command on A8 node 
make sure you have ~/.ssh/config configured as follows:

# IoT-LAB ssh frontends
Host rocquencourt
  Hostname %h.iot-lab.info
  User <login>

# IoT-LAB A8 nodes ssh access 
Host node-a8-*.rocquencourt.iot-lab.info
  User root
  ProxyCommand ssh rocquencourt -W %h:%p
  StrictHostKeyChecking no

ssh node-a8-2.rocquencourt.iot-lab.info tcpdump -vvv -i lo -w - | wireshark -k -i -

Send packets from emitter
-------------------------

Send enough packets for wireshark to kick in (approx 40 small packets)

See timestamp, sequence number (UDP packets)
```

Note : If you have wireshark GTK error with ubuntu 14.04 you can type before wireshark command 
```$ export LIBOVERLAY_SCROLLBAR=0``` 
