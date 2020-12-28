There are 2 executables in this project:
- **f007th-rpi_send** 
This executable requires [pigpio library](http://abyz.me.uk/rpi/pigpio/)  to be installed and **must be run as root** (via sudo).
- **f007th-send** is the same as above but uses [gpio-ts driver](https://github.com/alex-konshin/gpio-ts).
This executable does not require root privileges but **gpio-ts module must be already loaded** (it can be loaded during system boot).
See chapter [Choose running mode](Getting-Started#choose-running-mode) for more information.

The utility has multiple command line parameters. But any of them can specified in a [configuration file](Configuration-file).\
Note that many features can be set in configuration file only because the corresponded command line options do not exist.

## Stopping the utility
Use Ctrl-C or system command kill to terminate utilities.

## Examples:
Print received data on console:
```
sudo f007th-rpi_send -A
```  
Print received data on console with temperature in degrees Celsius:
```
sudo f007th-rpi_send -C -A
```  
Run the command in background with configuration file:
```
f007th-send --config /home/pi/f007th-rpi/bin/f007th-send.cfg &
disown
```

Run the command in background and send data to InfluxDB database `smarthome` on server `server.dom`:
```
f007th-send -t InfluxDB http://server.dom:8086/write?db=smarthome &
disown
```
or
```
f007th-send --type=InfluxDB -s http://server.dom:8086/write?db=smarthome &
disown
```
or
```
f007th-send --type=InfluxDB --send-to http://server.dom:8086/write?db=smarthome &
disown
```
  
Send data to Loopback (REST server) on server `qnap.dom`:
```
f007th-send http://qnap.dom:3000/api/roomtemps
``` 
or
```
f007th-send -t REST -s http://qnap.dom:3000/api/roomtemps
```

