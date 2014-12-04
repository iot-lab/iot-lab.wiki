This page shows how to run the Smart Tiles demo

Pre-requisites
--------------

- CLI Tools up and running on your PC
- gcc-arm toolchain to compile firmwares
  (you may as well use your iot-lab hosted env)


Recipe
------

1. checkout web-view (web gui)
2. checkout openlab (firmwares)
3. compile smart_tiles and radio_pinger firmwares
4. add references to compiled firmwares to web-view/firmwares.json
5. run httpd.py (web-view server)
6. browse to http://localhost:8000/
7. grab some nodes on Grenoble (select nodes and click 'grab')
8. flash nodes with smart_tiles.elf ('update' button)
9. save node-set to e.g. 'tiles' ('save' button)
10. run ``tiles.sh tiles`` in a separate terminal
11. ask or wait for some-one to walk on the tiles
12. check the webcam (password required, ask admins)


Web-view archi
--------------

[[/Images/web-view_archi.png]]

[diagram src](https://github.com/iot-lab/iot-lab/blob/master/web-view/web-view%20archi.odg)