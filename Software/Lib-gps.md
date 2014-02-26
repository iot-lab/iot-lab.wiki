LIBRARY TO BE IMPLEMENTED

This library concerns iot-lab node equipped with a A8 open node with
the GPS option : 200 nodes on Rocquencourt site and 16 on Grenoble
site. Both sites are equipped with an internal repeater GPS
antenna. The GPS signal reception on each node allows the GPS clock
use for a precise time synchronization.

The M3 control node and the M3 associated to the A8 open node can read
by interruption the GPS PPS (Pulse Per Second) signal. This PPS
acquisition compensates for the clock M3 drift very accurately each
second.  timer counter. This local precise M3 timer is also
synchronizated with the NTP (Network Time Protocol) on the A8 through
the uart link. 

The control node uses this library for time data acquisition. It also
can be used on open node by user. It assumes that all data acquisition
on all nodes equipped with GPS are precily time synchronized.

The architecture diagram illustrates the library :

[[/Images/libtimesynchro.png |Time synchro. architecture]]