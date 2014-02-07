[[CLI Tools]] > Examples

```
$ auth-cli -u <login>
Password: 
Retype password: 

$ auth-cli -u <login> -p <password>
```

```
experiment-cli:

 Submit a physical experiment type on Grenoble site
 with name test_cc1101, duration of 30 minutes and five nodes :

$ experiment-cli submit -n test_cc1101 -d 30 -a grenoble,1-4+5


 Submit the same experiment with alias type :

$ experiment-cli submit -n test_cc1101 -d 30 -a 5,archi=wsn430:cc1101+site=grenoble

 Submit a physical experiment type with two sites Grenoble and Rennes :

$ experiment-cli submit -d 30 -a grenoble,1-6+12+20 -a rennes,1-50

 Submit the same experiment with alias type :

$ experiment-cli submit -d 30 -a 8,archi=wsn430:cc1101+site=grenoble -a 50,archi=wsn430:cc2420+site=rennes

 Submit experiment with associated profile ''profile_cc2420'':

$ experiment-cli submit -d 30 -a grenoble,1-3+4,/home/user/tp.hex,profile_cc2420

 Only firmware relative path file

$ experiment-cli submit -d 30 -a grenoble,1-3+4,tp.ihex

 Only profile name profile_cc2420

$ experiment-cli submit -d 30 -a grenoble,1-3+4,,profile_cc2420

 Sumbit your experiment with a scheduled date (e.g. 20 Sep 2012 14:00:00) : 

$ experiment-cli submit -n schedule_experiment -d 20 -a grenoble,1-100 \
    -r $(date +%s -d "20 Sep 2012 14:00:00 UTC")

```

```
node-cli:

 Flash firmware on all sensor nodes, for all experiments,
 that are in state Running:

$ node-cli --update /home/cc1101.hex

 Flash only some of the nodes:

$ node-cli -a grenoble,1-34 --update /home/cc1101.hex

 Flash nodes belonging to a specific experiment:

$ node-cli -i 32 --update cc1101.hex

 Power-off sensor nodes:

$ node-cli --stop

 Power-on sensor nodes (default: dc):

$ node-cli --start

 Power-on sensor nodes using battery:

$ node-cli --start -b

 Reset nodes (stop / start):

$ node-cli --reset

```

```
 Create a profile on server, with
   name = test_consumption,
   power supply method = dc,
   power consumption measure (current, voltage & power),
   frequency 5000 milliseconds

$ profile-cli add -n test_consumption -p dc -current -voltage -power -cfreq 5000

 Create a profile with power supply method = battery and temperature sensor measure

$ profile-cli add -n test_sensor -p battery -temperature

 Save a profile to JSON file: 

$ profile-cli get -n test_consumption > profile.json

 Restore a profile to server from a JSON file:

$ profile-cli load -f profile.json


 Dry-run add (-j): show profile json without actually adding profile on server

$ profile-cli add -n profile -current -voltage -power -cfreq 5000 -j
{
    "consumption": {
        "current": true, 
        "frequency": 5000, 
        "power": true, 
        "voltage": true
    }, 
    "power": "dc", 
    "profilename": "profile", 
    "radio": null, 
    "sensor": null
}

```
