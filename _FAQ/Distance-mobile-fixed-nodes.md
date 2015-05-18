This section explains how to compute the distance between a mobile and a fixed node.

  * see [robot tutorial](https://www.iot-lab.info/tutorials/submit-an-experiment-with-a-mobile-m3-nodes-using-the-web-portal/) and [advanced robot tutorial](https://github.com/iot-lab/iot-lab/wiki/Turtlebot2-mobile-node)

The precise 3D coordinates can be obtain using CLI-Tools command as it is explain in the section [[Getting precise 3D coordinates for IoT LAB nodes]].

The mobile node trajectory after an experiment is recorded in a oml file as explained in [robot tutorial](https://www.iot-lab.info/tutorials/submit-an-experiment-with-a-mobile-m3-nodes-using-the-web-portal/).

The mobile and fixed coordinates are not expressed in the same frame. For example in Grenoble, there is an offset ```x_offset = - 3.11 and y_offset = + 7.80```. You need to take in account this offset to compute distance between fixed and mobile nodes.

A [python snippet](https://github.com/iot-lab/iot-lab/blob/master/tools_and_scripts/ex_oml_traj/plot_distance.py) illustrates how to compute and plot this distance.

**Run the given example**
```
> git clone git@github.com:iot-lab/iot-lab.git
> cd iot-lab/tools_and_scripts/ex_oml_traj
> export PYTHONPATH=$PYTHONPATH:..:../../qualif/ge
> ../plot_oml_traj.py -i m3-382-c2.oml -c circuits/grenoble/Jhall_w.json -m grenoble-map.txt
> ./plot_distance.py
```

[[/Images/grenoble-traj.png |Mobile node trajectory]]
[[/Images/grenoble-distance.png |Distance between mobile and fixed nodes]]