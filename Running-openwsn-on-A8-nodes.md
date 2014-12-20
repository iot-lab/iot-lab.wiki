openwsn comes in two parts:
- firmware side (openwsn-fw)
- client side (openwsn-sw)

the firmware side supports iot-lab M3 and iot-lab A8-M3 nodes architectures
([a8-m3-pull-req](https://github.com/openwsn-berkeley/openwsn-fw/pull/135))

to run the client side (openwsn-sw) on A8:

- patch openwsn-sw to declare the /dev/ttyA8_M3 serial link [1]

then, as per the doc, on the A8 node:

- install scons [2]
- pip install bottle
- pip install PyDispatcher
- scons runweb   [3]

then, on your PC:
- ssh -NT grenoble.iot-lab.info -L 8080:node-a8-1:8080
- firefox http://localhost:8080

then, flash the firmware on the A8's M3 (or other M3 in range),


NB: no support (yet) for ipv6 on A8 nodes => reduced functionnality, no ping6



***

[1] patch

```diff
<user>@grenoble:openwsn-sw$ git diff
diff --git
a/software/openvisualizer/openvisualizer/moteProbe/moteProbe.py b/sof
index aac10b2..c395738 100644
--- a/software/openvisualizer/openvisualizer/moteProbe/moteProbe.py
+++ b/software/openvisualizer/openvisualizer/moteProbe/moteProbe.py
@@ -58,6 +58,7 @@ def findSerialPorts():
                      serialports.append( (str(val[1]),BAUDRATE_WSN430) )
      elif os.name=='posix':
          serialports = [(s,BAUDRATE_GINA) for s in
glob.glob('/dev/ttyUSB*')]
+        serialports = [("/dev/ttyA8_M3", 500000)]

      # log
      log.info("discovered following COM port:
{0}".format(['{0}@{1}'.format(s[0]
```





[2] install scons

```
# opkg install python-scons_2.3.0-r0_armv7a-vfp-neon.ipk
```
(build python-scons_2.3.0-r0_armv7a-vfp-neon.ipk or get it from Gaëtan)

NB: scons should be integrated in the next A8 image, possibly along with bottle & PyDispatcher



[3] run web interface

```
root@node-a8-1:~/A8/openwsn-sw/software/openvisualizer# scons runweb
scons: Reading SConscript files ...

  ___                 _ _ _  ___  _ _
| . | ___  ___ ._ _ | | | |/ __>| \ |
| | || . \/ ._>| ' || | | |\__ \|   |
`___'|  _/\___.|_|_||__/_/ <___/|_\_|
      |_|                  openwsn.org

...
```

