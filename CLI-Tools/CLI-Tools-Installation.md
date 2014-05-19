[[CLI Tools]] > Installation

The CLI tools come as an installable python package and require module ``python-setuptools``.  Install the required python dependency, download and unpack the CLI Tools package, then proceed to the python package install.  Tools are installed in `/usr/local/bin/`.

The following commands show the complete install procedure for Ubuntu and Fedora.

Ubuntu:
```
 sudo apt-get install python-setuptools
 wget -qO - https://github.com/iot-lab/cli-tools/archive/v1.3.1.tar.gz | tar xz
 cd cli-tools-1.3.1 && sudo python setup.py install
```

Fedora:
```
 yum install python-setuptools
 wget -qO - https://github.com/iot-lab/cli-tools/archive/v1.3.1.tar.gz | tar xz
 cd cli-tools-1.3.1 && python setup.py install
```

Note: CLI tools currently require python2 and will fail to install with python3.
For systems with default python = python3, please explicitly specify python2 and
install using e.g. ``sudo python2.7 setup.py install``.