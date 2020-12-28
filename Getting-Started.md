This is step-by-step instruction to get a simple initial setup on Raspberry Pi (with notes about other supported platforms). 
In this instruction it is assumed that you already have ssh access to your Raspberry Pi and have some knowledge about installing/updating software on this platform.
This article also provides useful recommendations.

## Prerequisites
### Platform
* The recommended platform is Raspberry Pi 4B but 3B also works fine. The utility is tested on both 3B and 4B.
* Metal case is better for 2 reasons:
  * CPU may be hot and requires cooling. Metals better conduct heat than plastics.
  * The board itself makes a lot of RF noise. Metal case screens this noise.
Note that RPi 4B is more powerful but it is also hotter that RPi 3B. You may consider to get a case with fan.  
For example I am running the utility with RPi 4B inside [EleDuino Raspberry PI 4 Aluminum Case with Dual Intelligent Temperature Control Fan](https://www.amazon.com/gp/product/B07VPQP15T).

![EleDuino Raspberry PI 4 Aluminum Case with Dual Intelligent Temperature Control Fan](images/EleDuino_RPi4_Case.png)
* Obviously more RAM is better.
* The utility is tested on Raspbian OS. It is possible to build it on Ubuntu or other Linux distributions but it is not tested and you may have some difficulties.

### Receiver
* Currently the utility supports 433.92MHz RF receivers and sensors with [ASK/OOK modulation](https://en.wikipedia.org/wiki/On%E2%80%93off_keying) only. 
Theoretically it may work with other receiver-sensor pairs that use a different frequency if their protocol is compatible with one of supported sensor type. 
While it is known that some sensors have 315MHz/868MHz/915Mhz clones in different countries but they are not tested.
* Receiver RX-RM-5V (it has many clones) is **not** recommended. It is unreliable. Probably it can be turned but it always has worse reception than other tested receivers. 
* The utility can work with many receivers but it is carefully tested with RXB6 and SeeedStudio RF-R-ASK only.
  * You can buy RXB6 clones from many manufacturers.
  * Both these receivers have good reception.
  * Both these receivers can be powered with 3V. It means that you can connect them directly to you Raspberry Pi without additional resistors. See an [example of wiring RXB6 to Raspberry Pi](Example-of-wiring-RXB6-to-Raspberry-Pi).
* Antenna can be pretty simple. Obviously reception depends on the quality of the antenna but the difference is not dramatic. Actually RXB6 works even without antenna. 
There is no need to buy it. You can easily make it by yourself. The following antennas are tested: 
  * [433 MHz Coil Loaded Antenna](https://www.instructables.com/433-MHz-Coil-loaded-antenna/)
  * Just simple jumper wire with right length (17.28 cm / 6.80 inch) can also work fine.

### Sensors
There are several things that you should take into account.
* The utility supports only sensor types that are listed [here](Home#supported-sensors).
Sensors uses different modulations and different ways to encode data. Currently the utility supports receivers with [ASK/OOK modulation](https://en.wikipedia.org/wiki/On%E2%80%93off_keying) only. 
Almost every sensor type uses its unique protocol that is not compatible with other types. 
At the same time there are sensor types with many clones that can be bought under different brands with or without minor changes.
For example, Fine Offset Electronics WH2 and Telldus FT007TH (and many others FT007TH clones) are almost the same and their signal modulation and encoding are the same but their packages are different in one bit.
 
* Some sensors have notion of channels. Actually this is just some field in their RF packages. But it simplifies distinguishing of sensors of the same type. Note that your neighbor may also have sensors of the same type.
The utility can also distinguish sensors by "rolling code" which is usually 7 or 8 bits but its value is changed every time you replace their batteries. Then you need to update rolling codes in the utility configuration. 
The channel number is set by dip switches on the sensor itself. In any case the number of supported channels is very limited.

Sensor type                   | Number of channels
----------------------------- | -------------
AcuRite 00592TXR              | 3 (A,B,C)
Ambient Weather F007TH/F007TP | 8 (1..8)
Auriol HG02832                | 3 (1..3)
LaCrosse TX3/TX6/TX7          | No channels
Fine Offset Electronics WH2   | No channels
Telldus FT007TH               | No channels

* Of course reliability and distance of reception is very important. There is my personal opinion about supported sensors:
  * AcuRite 00592TXR sends data very frequently (probably every 15 seconds) and it can be received from longer distance. For example, I receive data from outside sensor of my neighbor and I don't even know where it is located.
  * Ambient Weather F007TH sends data about once per minute and has good signal quality. The range is probably worse than AcuRite 00592TXR but it is still good. Sometimes I receive data from sensor F007TP which is probably in a pool of one of my neighbor. I currently have 9 F007TH sensors at my house.
  * For unknown reason sensor LaCrosse TX7U works worse than others. It sends temperature and humidity in separate packages and repeat them several times but still I observe undecoded data from this sensor. Maybe I need to look at it closely.         
  * I have never owned Fine Offset Electronics WH2 and Telldus FT007TH. Their support was implemented and tested with help of a user who owns them. It works for the user but I have never even seen them.

## Installation
### Choose running mode
You can run one of 2 executables on Raspberry Pi:
- **f007th-rpi_send** uses [pigpio library](http://abyz.me.uk/rpi/pigpio/)
  * This executable requires [pigpio library](http://abyz.me.uk/rpi/pigpio/) to be installed.
  * **Security concern** This executable **must be run as root** (via sudo).
  * **Performance concern** The accuracy of timestamping of level changes is extremely important for correct decoding of RF data. In this mode timestamps are taken in exception handlers in this utility. 
  As result the precision highly depends on system load and CPU performance. In general decoding is worse in this mode.
  * **Performance concern** This executable creates more load on the system than f007th-send.        
  * **Security concern** The utility may execute commands specified in its configuration (action rules and MQTT rules). Note that these commands currently are executed under the same account as the utility itself. It means that they are executed as root.
  * **Security concern** It is always not a good idea run as root an application that serves HTTP requests. The utility uses open-source library microhttpd that potentially may have security issues.        

- **f007th-send** is the same as above but uses [gpio-ts driver](https://github.com/alex-konshin/gpio-ts).
  * This executable does not require root privileges but **gpio-ts module must be already loaded**. It can be loaded during system boot or by a command at any time.
  * **Maintenance concern** The driver has to be re-built every time you upgrade Linux kernel. Otherwise it may fail to load. Unfortunately it cannot be fixed because this is how Linux kernel works with drivers.
  * The driver processes exceptions in kernel mode and takes timestamps with better precision. It also does noise filtering and that significantly reduces amount of data to be processed by the utility. As result the created total load on the system is lower in this mode.
  * This mode is used on my "production" setup at home. As result it is better tested.    

This is your choice but it is recommended to use the second executable (f007th-send with gpio-ts driver).    


