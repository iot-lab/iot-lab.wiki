[[CLI Tools]] > Installation

The CLI tools come as an installable python package and require module ``python-setuptools``.  Install the required python dependency, download and unpack the CLI Tools package, then proceed to the python package install.  Tools are installed in `/usr/local/bin/`.

The following commands show the complete install procedure for Ubuntu and Fedora.

Find the last release of CLI tools : https://github.com/iot-lab/cli-tools/releases

Ubuntu:
```
 sudo apt-get install python-setuptools
 wget -qO - https://github.com/iot-lab/cli-tools/archive/[release_version].tar.gz | tar xz
 cd cli-tools-[release_version] && sudo python setup.py install
```

Fedora:
```
 yum install python-setuptools
 wget -qO - https://github.com/iot-lab/cli-tools/archive/[release_version].tar.gz | tar xz
 cd cli-tools-[release_version] && sudo python setup.py install
```

Note: CLI tools is compatible with python2 and python3.