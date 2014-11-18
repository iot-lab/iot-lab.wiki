[Foren6](http://cetic.github.io/foren6) is non-intrusive 6LowPan network analysis tool provided by the Belgian research center CETIC. This HOWTO explains how to use it on the FIT-IOTLab Platform.

## The graphical user interface
Foren6 is open source and can be downloaded from [github](https://github.com/cetic/foren6). Compile it on your desktop, no modification is required, an example screen-shot can be found at the end of this page.

## The sniffer
Foren6 performs its analysis either on pcap files or 'snif' real-time streams. IOTLab provides a mote firmware whose purpose is to capture radio traffic around an IOTLab node and stream it on its serial line.
This firmware can be found [in the openlab github project.](https://github.com/iot-lab/openlab/tree/master/appli/iotlab_tests/foren6_sniffer). It must be compiled and flashed on one or several nodes near your experiment. If you experience some difficulties compiling the firmware, a compiled version can be found [here](http://github.com/iot-lab/iot-lab/wiki/_Contributions/Firmwares/foren6_sniffer.elf). This firmware listen to one 802.15.4 radio channel which must be the same than the one used in your experiment. It can be configured in [this part of the code](https://github.com/iot-lab/openlab/blob/master/appli/iotlab_tests/foren6_sniffer/main.c#L10), the default channel being 11 in the iot-lab contiki files (except when specified otherwise in a project-conf.h file)

## Linking the sniffer and the gui
Once the above sniffer is running on one or more nodes, their serial line will output a binary stream with some 'SNIF' text headers. This serial line output can be read on an ethernet socket (port 20000) on the Gateway of the corresponding node. You can tunnel this stream from the iot-lab front-end to your desktop by running :  

```
ssh -i /home/nturro/.ssh/id_rsa_iotlab turro@grenoble.iot-lab.info -L 2001:m3-140:20000
```

(in this example m3-140 is the node on which the sniffer firmware has been flashed). Then the local port 2000 of your machine can be used to read the data captured by the sniffer.
```
> nturro@adlerVB:~/FIT$ nc 127.0.0.1 2001
SNIFA�~ͫ��Cy(E#A(:���#E(yC��Cp#E(yC���SNIFfa��ͫCvE#CbE
...
```
The next step consists in linking this stream to a pseudo tty, thanks to this socat command : 

```
nturro@adlerVB:~/FIT$ socat TCP4:127.0.0.1:2001 pty,link=/tmp/mytty1,raw
```

Then, the file /tmp/mytty1 can be used by foren6 as a capture interface :

![Sniffer config](_Contributions/Images/ManageSniffers.png)



## Typical setup and results
In the following example, we will monitor a 6lowpan RPL experiment involving about 40 physical nodes located in one of the Grenoble corridor.  The basics of this experiment are described in this [tutorial](https://www.iot-lab.info/tutorials/contiki-ipv6-stack-and-tools/) . Be sure you have the [sniffer](https://github.com/iot-lab/iot-lab/wiki/_Contributions/Firmwares/foren6_sniffer.elf), [border router](https://www.iot-lab.info/wp-content/uploads/2014/05/border-router.iotlab-m3) and [node http-server firmware](https://www.iot-lab.info/wp-content/uploads/2014/05/http-server.iotlab-m3) on hand.

```
> experiment-cli submit -d 200 -l grenoble,m3,102+105-106+109+114-118+122-125+129-136+139-142+146-147+151-152+155+157-162+167+169+171+174-175+178
```
Since the physical layout of those nodes is a line, it's wise to flash the sniffer firmware at one third (m3-129) and two third (m3-152) of the layout, and we will setup the border router in the middle (m3-140) :

**RPL experiment setup**

* flash the http-client firmware on all nodes 
````
> node-cli --update http-server.iotlab-m3
````
* start serial port redirection to the selected border router :
````
> ssh -i ~/.ssh/id_rsa_iotlab turro@grenoble.iot-lab.info  -L 2000:m3-140:20000
````
* flash the border router firmware to this node : 
````
> node-cli --update border-router.iotlab-m3 -l grenoble,m3,140
````
* setup tunslip interface : 
````
sudo ./tunslip6 aaaa::1/64 -L -a localhost -p 2000
````

**sniffers setup** 

* flash the two sniffer nodes with their firmware :
````
node-cli --update GIT/iot-lab/parts/openlab/build.m3/bin/foren6_sniffer.elf -l grenoble,m3,129+152
````

* open two port forwarding from sniffer nodes to your desktop : 
````
> ssh -N  -i /home/nturro/.ssh/id_rsa_iotlab turro@grenoble.iot-lab.info -L 2001:m3-129:20000 &
> ssh -N  -i /home/nturro/.ssh/id_rsa_iotlab turro@grenoble.iot-lab.info -L 2002:m3-152:20000 &
````
* connect them to two pseudo tty files :
````
> socat TCP4:127.0.0.1:2001 pty,link=/tmp/mytty1,raw &
> socat TCP4:127.0.0.1:2002 pty,link=/tmp/mytty2,raw &
````
* start foren6 ( make run ) and configure two source sniffer like this :

![Sniffer config](_Contributions/Images/Manage2Sniffers.png)


In order to reset and visualize the RPL DODAG construction, you can reset all the nodes at once : 
````
> node-cli --reset 
````

You might end up with a graph like this one : 

![Foren6 screen-shot](_Contributions/Images/foren6.png)

You can observe that 'edge' nodes never seem to have joined the DODAG. Nodes 129 and 152 are grayed-out since they are configured as sniffer and don't participate in the RPL process, and the two sniffer nodes may not be sufficient to capture the whole traffic : in this case, some node might be actually reachable (in the ping6 sense), despite not being graphically part of the tree in the foren6 gui.









