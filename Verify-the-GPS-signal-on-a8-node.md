You are connected on a a8 node  and you want to verify the GPS signal. In Rocquencourt all a8 nodes are equiped with a GPS chip and in Grenoble only 32 (see the [list node](https://github.com/iot-lab/iot-lab/wiki/Hardware_GPS_Gre))

* root@node-a8-1:~# stty -F /dev/ttyO1 -echo
* root@node-a8-1:~# cat /dev/ttyO1

$GPGSV,3,3,12,20,56,285,37,23,65,189,36,31,21,052,36,32,30,073,34*75
$GPGLL,4513.11126,N,00548.41396,E,101911.00,A,A*66GPGSA,A,3,01,17,03,31,06,09,32,20,11,23,04,,1.66,0.83,1.44*06


    $GPRMC,101912.00,A,4513.11126,N,00548.41397,E,0.010,,200115,,,A*7B
    $GPVTG,,T,,M,0.010,N,0.019,K,A*2A
    $GPGGA,101912.00,4513.11126,N,00548.41397,E,1,11,0.83,245.0,M,47.4,M,,*5E
    $GPGSA,A,3,01,17,03,31,06,09,32,20,11,23,04,,1.66,0.83,1.44*06
    $GPGSV,3,1,12,01,47,137,36,03,70,047,38,04,17,134,34,06,24,309,32*7E
    $GPGSV,3,2,12,08,26,093,34,09,34,211,36,11,23,154,33,17,41,262,37*73
    $GPGSV,3,3,12,20,56,285,37,23,65,189,36,31,21,052,36,32,30,073,34*75
    $GPGLL,4513.11126,N,00548.41397,E,101912.00,A,A*64
    ....

If the GPS is not valid, the cat result is empty and you will not receive NMEA sentences (see [NMEA doc](http://www.gpsinformation.org/dale/nmea.htm)). 

You can also see if the GPS signal is correct. In our example, we can read that the extern antenna repeated in in-door see 12 sattelites ($GPGSV,3,2,12...)

