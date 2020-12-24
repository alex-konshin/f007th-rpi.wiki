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
