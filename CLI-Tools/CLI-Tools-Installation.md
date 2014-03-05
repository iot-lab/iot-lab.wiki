[[CLI Tools]] > Installation

The CLI tools come as an installable python package and require module ``python-setuptools``.  Install the required python dependency, download and unpack the CLI Tools package, then proceed to the python package install.

The following commands show the complete install procedure for Ubuntu and Fedora.  Tools are installed in `/usr/local/bin/`.

Ubuntu:
```
 sudo apt-get install python-setuptools
 wget -qO - https://github.com/iot-lab/cli-tools/archive/v1.2.tar.gz | tar xz
 cd cli-tools-1.2 && sudo python setup.py install
```

Fedora:
```
 yum install python-setuptools
 wget -qO - https://github.com/iot-lab/cli-tools/archive/v1.2.tar.gz | tar xz
 cd cli-tools-1.2 && python setup.py install
```