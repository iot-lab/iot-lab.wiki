[[CLI Tools]] > Installation

The CLI tools come as an installable python package and require two external python modules: ``argparse`` and ``requests``.  Install the required python dependencies, download and unpack the CLI Tools package, then proceed to the python package install.

The following commands show the complete install procedure for Ubuntu and Fedora.  Tools are installed in `/usr/local/bin/`.

Ubuntu:
```
 sudo apt-get install python-argparse python-pip curl
 sudo pip install requests
 curl -sL https://github.com/iot-lab/cli-tools/archive/v1.1.tar.gz | tar xz
 cd cli-tools-1.1 && sudo python setup.py install
```

Fedora:
```
 yum install python-argparse python-pip curl
 pip-python install requests
 curl -sL https://github.com/iot-lab/cli-tools/archive/v1.1.tar.gz | tar xz
 cd cli-tools-1.1 && python setup.py install
```