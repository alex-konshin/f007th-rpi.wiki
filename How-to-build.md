There are several ways to do it. I actually cross-build this project in Eclipse on my Windows machine. 
You can look at [this good instruction about setting up Eclipse for cross-compilation](http://www.cososo.co.uk/2015/12/cross-development-using-eclipse-and-gcc-for-the-rpi/).  

* [Building on Raspberry Pi](Building-on-Raspberry-Pi)
* [Building on MinnowBoard](Building-on-MinnowBoard)
##### Building on Raspberry Pi
- You need to install [libcurl](https://curl.haxx.se/libcurl/) and [microhttpd](https://www.gnu.org/software/libmicrohttpd/) libraries.
```
sudo apt-get update
sudo apt-get install libcurl4-openssl-dev libmicrohttpd-dev
```
- If you want to use [pigpio library](http://abyz.co.uk/rpi/pigpio/index.html) then you need to install it.
Note: It is recommended do not use pigpio but use [gpio-ts driver](https://github.com/alex-konshin/gpio-ts). The driver works better and creates less load to Raspberry Pi CPU.   
```
sudo apt-get install pigpio
```
- If you want to use [MQTT](http://mqtt.org/) (this is not usual) then you need to install [Mosquitto](https://github.com/eclipse/mosquitto) libraries:
```
sudo apt-get install libmosquitto-dev libmosquittopp-dev libssl-dev
```  
- Clone sources from GitHub. The following command will create new sub-directory f007th-rpi in the current directory and download sources
```
git clone https://github.com/alex-konshin/f007th-rpi.git
```
- Build
```
/bin/sh f007th-rpi/build.sh
```
- Executables are created in directory `f007th-rpi/bin`. Note that some of them must be run with root privileges (for example with `sudo`). Use Ctrl-C or command kill to terminate utilities.

##### Building on MinnowBoard
- Build [gpio-ts module](https://github.com/alex-konshin/gpio-ts) first.
- Install [libcurl](https://curl.haxx.se/libcurl/) and [microhttpd](https://www.gnu.org/software/libmicrohttpd/) libraries.
```
sudo apt-get install libcurl4-openssl-dev libmicrohttpd-dev
```
- Clone sources from GitHub. The following command will create new sub-directory f007th-rpi in the current directory and download sources
```

git clone https://github.com/alex-konshin/f007th-rpi.git
```
- Build
```
/bin/bash f007th-rpi/f007th-ts-x86_64/build.sh
```
- Executable file `f007th-send` is created in directory `~/bin`.
