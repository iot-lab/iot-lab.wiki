Some iot-lab nodes are equipped with a A8 open node with
the GPS option : 200 nodes on Rocquencourt site and 16 on Grenoble
site. Both sites are equipped with an internal repeater GPS
antenna. The GPS signal reception on each node allows the GPS clock
use for a precise time synchronization.

The M3 control node and the M3 associated to the A8 open node can read
by interruption the GPS PPS (Pulse Per Second) signal. This PPS
acquisition can be used to counterbalance the clock M3 drift very accurately each
second.   This local precise M3 timercan be also synchronizated with the NTP 
(Network Time Protocol) on the A8 through the uart link. 

An example is provided allowing a [GPS Synced Sniffer on A8 open-nodes](https://github.com/iot-lab/openlab/blob/master/appli/iotlab_examples/gps_synced_sniffer/README.md). It assumes that all radio packet sniffed
on all open-nodes equipped with GPS are precily time synchronized.

The architecture diagram illustrates the library :

[[/Images/libtimesynchro.png |Time synchro. architecture]]