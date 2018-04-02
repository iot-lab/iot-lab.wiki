To get attributes nodes on a site, use [[CLI Tools]] command 

``iotlab-experiment info --site <site> -l``.  

The following command provides xyz coordinates or UID unique identifier for all nodes on the Grenoble site (JSON format)

Please note that coordinates x,y,z units are in **meter**.

```
$ iotlab-experiment info --site grenoble -l
{
    "items": [
        ...
        {
            "archi": "m3:at86rf231", 
            "mobile": 0, 
            "mobility_type": " ", 
            "network_address": "m3-2.grenoble.iot-lab.info", 
            "state": "Alive", 
            "uid": "9982", 
            "x": "20.70", 
            "y": "26.76", 
            "z": "-0.04"
        }, 
        {
            "archi": "m3:at86rf231", 
            "mobile": 0, 
            "mobility_type": " ", 
            "network_address": "m3-4.grenoble.iot-lab.info", 
            "state": "Alive", 
            "uid": "9176", 
            "x": "21.90", 
            "y": "26.76", 
            "z": "-0.04"
        }, 
        ...
```