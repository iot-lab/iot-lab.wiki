openwsn comes in two parts:
- firmware side (openwsn-fw)
- client side (openwsn-sw)

the firmware side supports iot-lab M3 and iot-lab A8-M3 nodes architectures
([a8-m3-pull-req](https://github.com/openwsn-berkeley/openwsn-fw/pull/135))

`openwsn-sw` dependencies are already installed on the Open-A8 (scons, bottle, PyDispatcher)

to run the client side (`openwsn-sw`) on A8:

- patch `openwsn-sw` to declare the `/dev/ttyA8_M3` serial link [1]
- `scons runweb`   [2]

then, on your PC:

- `ssh -NT grenoble.iot-lab.info -L 8080:node-a8-1:8080`
- `firefox http://localhost:8080`

then, flash the firmware on the A8's M3 (or other M3 in range),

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


[2] run web interface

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