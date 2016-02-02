##Flash and use hydrafw on Linux

###Prerequisites for Linux:

####Download, build & install dfu-util:
```
cd ~
rm -rf ~/dfu-util
git clone git://git.code.sf.net/p/dfu-util/dfu-util dfu-util
cd ~/dfu-util
./autogen.sh
./configure
sudo make install
```
####Download and extract hydrafw build release:
```
export hydrafw_build_name=build_HydraFW_v0.5-beta-13-g2509b8e_HydraBus_HydraNFC
export hydrafw_build_name_ext="$hydrafw_build_name".zip
export hydrafw_build_url=https://github.com/bvernoux/hydrafw/releases/download/v0.5-beta/$hydrafw_build_name_ext
rm -rf ~/hydrafw
rm -rf ~/$hydrafw_build_name
rm -rf ~/$hydrafw_build_name_ext

cd ~
wget $hydrafw_build_url
unzip $hydrafw_build_name_ext
mv $hydrafw_build_name hydrafw
wget https://raw.githubusercontent.com/bvernoux/hydrafw/master/09-hydrabus.rules -O ~/hydrafw/09-hydrabus.rules
```

Alternative way is to build yourself hydrafw see https://github.com/bvernoux/hydrafw/wiki/how-to-build-flash-and-use-hydrafw-on-linux

###Flash hydrafw on Linux:
![HydraBus board USB DFU mode](https://raw.githubusercontent.com/bvernoux/hydrafw/master/HydraBus_board.jpg)

Before this step you shall [Build the firmware](https://github.com/bvernoux/hydrafw/wiki/how-to-build-flash-and-use-hydrafw-on-linux) or [Download and extract hydrafw build release](https://github.com/bvernoux/hydrafw/wiki/Getting-Started-with-HydraBus-flash-and-use-hydrafw-on-linux#download-and-extract-hydrafw-build-release).
> Note: If your board is a v1.0 Rev1_2 or if your board is a v1.0 Rev1_1 with firmware HydraFW v0.5 or more, you can just keep pressing UBTN button at PowerON/Reset in order to enter USB DFU and you do not need any jumper wire.

> If you have some problems to enter USB DFU remove all wires/extension connected (on J1/J2/J3) and connect BOOT0 & BOOT1 like described hereafter.

* **Connect HydraBus pins BOOT0 to 3V3 and BOOT1 to GND (using two dual female splittable jumper wire) to enter USB DFU**
* **Connect HydraBus USB1 to your PC USB port (USB1.x or USB2.0 or USB 2.x Hub)**
* **Check Linux detect HydraBus in DFU mode, execute command:**
```
sudo dfu-util -l
```

Note It shall returns something like:
```
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, alt=3, name="@Device Feature/0xFFFF0000/01*004 e", serial="385636783233"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, alt=2, name="@OTP Memory /0x1FFF7800/01*512 e,01*016 e", serial="385636783233"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, alt=1, name="@Option Bytes  /0x1FFFC000/01*016 e", serial="385636783233"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, alt=0, name="@Internal Flash  /0x08000000/04*016Kg,01*064Kg,07*128Kg", serial="385636783233"
```

* **Flash hydrafw, execute command:**
```
cd ~/hydrafw
sudo dfu-util -i 0 -a 0 -d 0483:df11 -D ./build/hydrafw.dfu
```

Note It shall returns something like:
```
~/hydrafw$ sudo dfu-util -i 0 -a 0 -d 0483:df11 -D ./build/hydrafw.dfu
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Opening DFU capable USB device...
ID 0483:df11
Run-time device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Setting #0 ...
Determining device status: state = dfuERROR, status = 10
dfuERROR, clearing status
Determining device status: state = dfuIDLE, status = 0
dfuIDLE, continuing
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
file contains 1 DFU images
parsing DFU image 1
image for alternate setting 0, (1 elements, total size = 95864)
parsing element 1, address = 0x08000000, size = 95856
Download	[=========================] 100%        95856 bytes
Download done.
done parsing DfuSe file
```

* **Disconnect MicroUsb cable from HydraBus and Disconnect 'BOOT0 to 3V3', 'BOOT1 to GND' and Reconnect microUSB to PC, then execute command:**
```
sudo cp 09-hydrabus.rules /etc/udev/rules.d/09-hydrabus.rules
sudo udevadm trigger
```

_Note: If you have error to update the firmware with `dfu-util`, change USB port or try with an USB 2.0 Hub as there is sometimes problems with some USB2.0/USB3.0 ports, then retry `dfu-util` line._

##Using HydraBus hydrafw
Do not forget to add hydrabus rules to your linux distribution (shall be done only one time) in order to use /dev/ttyACM0 without needs to be root
```
sudo cp 09-hydrabus.rules /etc/udev/rules.d/09-hydrabus.rules
sudo udevadm trigger
```

###Using HydraBus with Putty Terminal on Ubuntu/Xubuntu...
```
sudo apt-get install putty
putty /dev/ttyACM0
```
Note: On some systems putty does not work fine so choose screen ...

###Using HydraBus, alternative method using screen for Ubuntu/Debian...
```
sudo apt-get install screen
screen /dev/ttyACM0
```
HydraFW commands are described in wiki https://github.com/bvernoux/hydrafw/wiki/HydraFW-commands


Documentation updated November 8, 2015 using system:
```
Laptop Asus N56VZ Intel Core i7-3630QM CPU 2.40GHz, 8GB DDR3
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 14.04.3 LTS
Release:	14.04
Codename:	trusty
```
