To get attributes nodes on a site, use [[CLI-Tools]] command 

``experiment-cli info --site <site> -l``.  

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

To output the same data as plain text, one node per line, space separated, use the following command:
```
$ experiment-cli info --site grenoble -l | ~/iot-lab/tools_and_scripts/parse_json.py '
	"\n".join([
		" ".join([
			node["network_address"].split(".")[0],
			node["x"],
			node["y"],
			node["z"]
		])
	for node in x["items"]
	])'
```