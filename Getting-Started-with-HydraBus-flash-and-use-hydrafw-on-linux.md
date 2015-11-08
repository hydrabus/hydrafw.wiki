##Flash and use hydrafw on Linux

###Prerequisites for Linux:

####Download, build & install dfu-util:
```
cd ~
rm -rf ~/dfu-util
git clone git clone git://git.code.sf.net/p/dfu-util/dfu-util dfu-util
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
> Note: If your board firmware is HydraFW v0.5 or more, you can just keep pressing UBTN button at PowerON/Reset in order to enter USB DFU and you do not need any jumper wire.

> If you have some problems to enter USB DFU remove all wires/extension connected (on J1/J2/J3) and connect BOOT0 & BOOT1 like described hereafter.

* **Connect HydraBus pins BOOT0 to 3V3 and BOOT1 to GND (using two dual female splittable jumper wire) to enter USB DFU, then execute command:**
```
cd ~/hydrafw
sudo dfu-util -a 0 -d 0483:df11 -D ./build/hydrafw.dfu
```
* **Disconnect MicroUsb cable from HydraBus and Disconnect 'BOOT0 to 3V3', 'BOOT1 to GND' and Reconnect microUSB to PC, then execute command:**
```
sudo cp 09-hydrabus.rules /etc/udev/rules.d/09-hydrabus.rules
sudo udevadm trigger
```
_Note: If you have error to update the firmware with `dfu-util`, change USB port or try with an USB 2.0 Hub as there is sometimes problems with some USB2.0/USB3.0 ports, then retry `dfu-util` line._

###Using HydraBus with Putty Terminal on Ubuntu/Xubuntu...
```
sudo apt-get install putty
putty /dev/ttyACM0
```
###Using HydraBus, alternative method using screen for Debian...
```
sudo apt-get install screen
screen /dev/ttyACM0
```
HydraFW commands are described in wiki https://github.com/bvernoux/hydrafw/wiki/HydraFW-commands

