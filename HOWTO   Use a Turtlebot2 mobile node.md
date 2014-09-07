### Mobile node architecture description

IoT-LAB testbed offers some mobile nodes. They move on the ground in the space that contains the fixed nodes.
The user interaction with the open-node is similar for a fixed or a mobile node. The use of a mobile is explained in the tutorial [Submit an experiment with a mobile M3 nodes using the web portal](https://www.iot-lab.info/tutorials/submit-an-experiment-with-a-mobile-m3-nodes-using-the-web-portal/).

This page gives some usefull informations on the architecture of a mobile node. It provides also some details on the use on each site (Strasbourg, Lille, Grenoble).

It is constituted by a [Turtlebot2](http://www.turtlebot.com/) which is a mobile robot with a notebook and a kinect. The mobile robot embeds a complete IoT-LAB node.

[[/Images/turtlebot2-description.png |IoT-LAB Turtlebot2]]

The notebook communicates with the IoT-LAB infrastructure through a dedicated wifi link and 
it controls the physical robot using [ROS](http://www.ros.org/). The IoT-LAB node embedded is accessible like a fixed node through the API rest.

[[/Images/turtlebot2-archi.png |IoT-LAB Turtlebot2 Architecture]]

### Mobile node behavior

The behavior of the mobile node is predefined. The mobile node can be booked only if it is docked. When it is booked, it moves along a predefined circuit trajectory (chose on the configuration panel). During its motion, the mobile can avoid autonomously obstacle. When the experimentation is terminated, the mobile node goes back to the docking station. The docking station allows the mobile node to charge and run continuously on the platform.

In order to ensure the robot safety, the mobile node can not be booked if its battery is not sufficiently charged (under 70% of the full charge). During the experimentation, the mobile can interrupt its course to join the docking station to reload its battery (under 30% of the full charge).

The mobile node behavior is illustrated below by a state-chart.

[[/Images/turtlebot2-behavior.png |IoT-LAB mobile node behavior]]

### Monitoring

To be implemented

### Predefined trajectories on each site

Currently there is only one mobile node per site, it is planned to add more mobile nodes. Configuration for  mobile nodes in  Grenoble, Lille and Strasbourg are different. Each site gives complementary testbed with different node types, topologies and environments. Each mobile has a docking station dedicated and different predefined circuit trajectories. The 2D information trajectories are detailled below.

#### Grenoble

In Grenoble, the mobile node `m3-381` is located in the corridor J. It can follows three circuits:
  * circuit1: first half of the corridor (point1 - point2 - point1)
  * circuit2: second half of the corridor (point3 - point4 - point3)
  * circuit3: all the corridor (point3 - point4 - point3 - point1 - point2 - point3)

[[/Images/plan-grenoble.png |Grenoble plan]]

This movie illustrates the use of mobile node in the Grenoble corridor.

[[/Images/turtlebot2-corridor.png |The mobile node in Grenoble corridor]]

#### Lille

[[/Images/turtlebot2-lille.jpg |The mobile nodes in Lille]]

#### Strasbourg
