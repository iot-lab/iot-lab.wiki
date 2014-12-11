This page shows how to run the Smart Tiles demo on your PC. It is a demonstration of using tiles equiped with IoT-LAB nodes detecting a mobile node (turtlebot2) or human steps. The detection is done using accelerometers (for human detection) or magnetometers (for robot detection) or radio on IoT-LAB node tiles. See the [video](https://www.youtube.com/watch?v=IPxTfgNBjsI)


Pre-requisites
--------------

- Use [Firefox](https://www.mozilla.org/en-US/firefox/new/)
- CLI Tools up and running on your PC (see [tutorial](https://www.iot-lab.info/tutorials/install-cli-tools/))
- gcc-arm toolchain to compile firmwares (see [tutorial](https://www.iot-lab.info/tutorials/get-compile-a-m3-firmware-code/), you may as well use your iot-lab hosted env)
- install python package simplejson
  ``sudo apt-get install python-simplejson``


Recipe
------

1. checkout web-view ([web gui](https://github.com/iot-lab/iot-lab/tree/master/web-view))
2. checkout openlab (firmwares)
3. compile smart_tiles and radio_pinger firmwares (see [code](https://github.com/iot-lab/openlab/tree/master/appli/iotlab_examples/smart_tiles))
4. add references to compiled firmwares to [web-view/firmwares.json](https://github.com/iot-lab/iot-lab/blob/master/web-view/firmwares.json)
5. run httpd.py (web-view server)
6. browse with firefox to http://localhost:8000/
7. grab some nodes on Grenoble (select nodes and click 'grab')
8. flash nodes with ``smart_tiles.elf`` ('update' button)
9. save node-set to e.g. 'tiles' ('save' button)
10. run ``tiles.sh tiles`` in a separate terminal
11. ask or wait for some-one to walk on the tiles
12. see the blue "splash" on the screen as steps are detected
13. see also the trace in the terminal where ``tiles.sh tiles`` runs
14. check the [webcam](http://webcam-grenoble.iot-lab.info/) (password required, ask admins)
15. de-select nodes ('clear' button)
16. select one of the nodes and flash it with ``radio_pinger.elf``
17. see the yellow "circles" on the screen indicating received radio ping
18. flash the selected node back to ``smart_tiles.elf``
19. see the "circles" disappear
20. fire-off a robot (use experiment-cli, specify circuit, see [tutorial](https://www.iot-lab.info/tutorials/submit-an-experiment-with-a-mobile-m3-nodes-using-the-web-portal/))
21. see the pink "splash" on the screen as the robot is detected (check with webcam)
22. select the robot node and flash it with  ``radio_pinger.elf`` ('update' button)

Movie
-----
[Movie Demonstration](https://www.youtube.com/watch?v=IPxTfgNBjsI) of using tiles equiped with IoT-LAB nodes detecting a mobile node (turtlebot2) or human steps. The detection is done using accelerometers (for human detection) or magnetometers (for robot detection) on IoT-LAB node tiles.

Web-view archi
--------------

[[/Images/web-view_archi.png]]

[diagram src](https://github.com/iot-lab/iot-lab/blob/master/web-view/web-view%20archi.odg)