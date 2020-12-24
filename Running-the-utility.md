There are 2 executables in this project:
- **f007th-rpi_send** 
This executable requires [pigpio library](http://abyz.me.uk/rpi/pigpio/)  to be installed and **must be run as root** (via sudo).
sends received and decoded data to a remote InfluxDB or REST server. This executable requires pigpio library to be installed and should be run as root (via sudo).
- **f007th-send** is the same as above but uses [gpio-ts driver](https://github.com/alex-konshin/gpio-ts). This executable does not require root privileges but **gpio-ts module must be already loaded** (it can be loaded during system boot).   

The utility has multiple command line parameters. But any of them can specified in a configuration file.   
Note that many features can be set in configuration file only because corresponded command line options do not exist.   


