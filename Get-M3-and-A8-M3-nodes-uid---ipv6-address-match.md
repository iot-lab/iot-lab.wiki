By default, the contiki configuration for `iotlab-m3` and `iotlab-a8-m3` platforms uses the `iotlab-uid` as a the two last bytes of the IPv6 address, all remaining bytes are 0.

You can get the `iotlab-uid` for your **current experiment nodes** with the `iotlab-experiment get -r` command.

See the **`"uid"`** field. For example `m3-3.grenoble.iot-lab.info` node has `uid == b868`.
And the the IPv6 address would be `aaaa::b868`, for a `aaaa::/64` prefix.

```
<login>@grenoble:~$ iotlab-experiment get -r
{
    "items": [
        {
            "archi": "m3:at86rf231", 
            "mobile": "0", 
            "mobility_type": " ", 
            "network_address": "m3-3.grenoble.iot-lab.info", 
            "site": "grenoble", 
            "state": "Alive", 
            "uid": "b868", 
            "x": "21.30", 
            "y": "26.76", 
            "z": "-0.04"
        }, 
        {
            "archi": "m3:at86rf231", 
            "mobile": "0", 
            "mobility_type": " ", 
            "network_address": "m3-1.grenoble.iot-lab.info", 
            "site": "grenoble", 
            "state": "Alive", 
            "uid": "2354", 
            "x": "20.10", 
            "y": "26.76", 
            "z": "-0.04"
        }, 
        {
            "archi": "m3:at86rf231", 
            "mobile": "0", 
            "mobility_type": " ", 
            "network_address": "m3-13.grenoble.iot-lab.info", 
            "site": "grenoble", 
            "state": "Alive", 
            "uid": "a569",
            "x": "28.15", 

```
You can also query the information for the whole platform, or one site with the `iotlab-experiment info -l [--site SITE]` command


Theory
------


The address is 8 byte long with the 6 first bytes as 0 and the 2 last with the `iotlab-uid`.

The code that sets the address is the following.

    memset(&rimeaddr_node_addr, 0, sizeof(rimeaddr_node_addr));
    uint16_t short_uid = platform_uid();
    rimeaddr_node_addr.u8[0] = 0x02;
    rimeaddr_node_addr.u8[6] = 0xff & (short_uid >> 8);
    rimeaddr_node_addr.u8[7] = 0xff & (short_uid);

https://github.com/iot-lab/contiki/blob/master/platform/iotlab/platform-addr.c