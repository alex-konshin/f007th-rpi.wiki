If you want to enable [MQTT support](Support-of-MQTT) (this is not usual) then please read this [special instruction](Support-of-MQTT#building-the-utility-with-mqtt-support).  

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
- Clone sources from GitHub. The following command will create new sub-directory f007th-rpi in the current directory and download sources
```
git clone https://github.com/alex-konshin/f007th-rpi.git
```
- Build
```
/bin/sh f007th-rpi/build.sh
```
- Executables are created in directory `f007th-rpi/bin`.

Note that `f007th-rpi_send` must be run with root privileges (for example, with `sudo`).\
Executable `f007th-send` should be run as ordinal user. See chapter [Choose running mode](Getting-Started#choose-running-mode) for more information.
   
Use Ctrl-C or system command `kill` to terminate the utility.
