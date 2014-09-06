This tutorial shows how to bridge two IoT-LAB RPL ipv6 networks
through your PC, using two tunslip processes, and checking it works.

The gist of it: ``echo 1 > /proc/sys/net/ipv6/conf/all/forwarding``


Setup:
------

- 2x2 nodes (avoid radio overlap, use e.g. nodes: 4+5 and 301+303)
- 2 tunslip on PC (tun0, tun1)
- 2 border-router (nodes 4 and 301)
- 2 red-button-modified (nodes 5 and 303)


Warmup:
-------

- modify contiki/examples/openlab/big-red-button/  (see patch below)
- set request destination port to 80 in web-service.c
- add support for POST (print trace & exit) in httpd-simple.c
- make TARGET=iotlab-m3 && cp red-button.iotlab-m3 ~
- cd ../border-router
- make TARGET=iotlab-m3 && cp border-router.iotlab-m3 ~
- cd ../../../tools/
- make tunslip6 && cp tunslip6 ~


Recipe:
-------

```
$ experiment-cli submit -d 10 -l grenoble,m3,4+5+301+303
$ node-cli --up ~/border-router.iotlab-m3 -l grenoble,m3,4+301
$ node-cli --up ~/red-button.iotlab-m3 -l grenoble,m3,5+303
$ ssh grenoble.iot-lab.info -N -L 2000:m3-4:20000 &
$ ssh grenoble.iot-lab.info -N -L 2001:m3-301:20000 &
$ sudo ~/tunslip6 babe::1/64 -t tun0 -a localhost -p 2000 &
$ sudo ~/tunslip6 beef::1/64 -t tun1 -a localhost -p 2001 &
$ sudo sh -c 'echo 1 > /proc/sys/net/ipv6/conf/all/forwarding'
```

open 2 terminals

in terminal 1:

```
$ ssh grenoble.iot-lab.info nc m3-5 20000
```

type 'l' to get node addresses

in terminal 2:

```
$ ssh grenoble.iot-lab.info nc m3-303 20000
```

type 'e' to disable echo

type 'd BABE::323:4501:2176:343' to set destination to m3-5
 (check that address is set correctly)

type 's' to send message

You should see "got POST request" in terminal 1.

Notes:
- you may need to enter destination address manually or several times,
  instead of doing copy/paste, esp. if you did not turn echo off;
  serial link used with echo occasionally drops chars.
- kill %1 %2 to cleanup ssh port-forwarders


Patch for big-red-button:
-------------------------

```patch
diff --git a/examples/openlab/big-red-button/httpd-simple.c b/examples/openlab/b
index 9addd41..447fa0d 100644
--- a/examples/openlab/big-red-button/httpd-simple.c
+++ b/examples/openlab/big-red-button/httpd-simple.c
@@ -153,6 +153,10 @@ PT_THREAD(handle_input(struct httpd_state *s))

   PSOCK_READTO(&s->sin, ISO_space);

+  if(strncmp(s->inputbuf, "POST ", 5) == 0) {
+    printf("got POST request\n");
+    PSOCK_CLOSE_EXIT(&s->sin);
+  }
   if(strncmp(s->inputbuf, http_get, 4) != 0) {
     PSOCK_CLOSE_EXIT(&s->sin);
   }
diff --git a/examples/openlab/big-red-button/web_service.c b/examples/openlab/bi
index eb3dd16..a697900 100644
--- a/examples/openlab/big-red-button/web_service.c
+++ b/examples/openlab/big-red-button/web_service.c
@@ -18,7 +18,7 @@ PROCESS(psock_client_process, "protosocket client");
 void web_service_send_data(uip_ipaddr_t *dest_addr, const char *message)
 {
   glob.dest_addr = *dest_addr;
-  glob.port = 8000;
+  glob.port = 80;
   strncpy(glob.buffer, message, sizeof(glob.buffer));
   glob.buffer[sizeof(glob.buffer)-1] = 0;
   process_start(&psock_client_process, NULL);
```
