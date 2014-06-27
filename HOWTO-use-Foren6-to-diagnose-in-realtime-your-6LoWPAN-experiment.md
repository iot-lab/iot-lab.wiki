[Foren6](http://cetic.github.io/foren6) is non-intrusive 6LowPan network analysis tool provided by the Belgian research center CETIC. This HOWTO explains how to use it on the FIT-IOTLab Platform.

### The graphical user interface
Foren6 is open source and can be downloaded from [github](https://github.com/cetic/foren6). Compile it on your desktop, no modification is required

### The sniffer
Foren6 performs its analysis either on pcap files or 'snif' realtime streams. IOTLab provides a mote firmware whose purpose is to capture radio traffic around an IOTLab node and stream it on its serial line.
This firmware can be found [in the openlab github project.](https://github.com/iot-lab/openlab/tree/master/appli/iotlab_tests/foren6_sniffer). It must be compiled and flashed on one or several nodes near your experiment. 

### Linking the sniffer and the gui
Once the above sniffer is running on one or more nodes, their serial line will output a binary Stream with some 'SNIF' text headers : 
`nturro@adlerVB:~/FIT$ nc 127.0.0.1 2001
SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`A�~ͫ��Cy(E#A`(:���#E(yC��Cp#E(yC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`AȚͫ��CrE#A`(:���#ErC��e~#ErC���SNIF`A��ͫ��C�'E#A`(:���#E'�C��E`#E'�C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���SNIF`AȚͫ��C`#E#A`(:���#E#`C��O�#E#`C���
`

### Typical setup and results


