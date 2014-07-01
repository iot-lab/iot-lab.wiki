To get the physical coordinates of nodes on a site, use command ``experiment-cli info --site <site> -l``.
Piping command output into utility ``parse_json.py`` helps formatting the information as needed.

The following command provides xyz coordinates for all nodes on the Grenoble site,
together with node's short name, as a python array.

```
$ experiment-cli info --site grenoble -l | ./parse_json.py '
[
	[
		node["network_address"].split(".")[0],
		float(node["x"]),
		float(node["y"]),
		float(node["z"])
	]
	for node in x["items"]
]'
```

The result of this command is copy/pasted into [this python snippet](https://github.com/iot-lab/iot-lab/blob/master/qualif/geo/grenoble.py) as variable ``nodes`` and can then be used and processed further as needed in python.
