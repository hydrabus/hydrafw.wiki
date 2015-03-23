If you have just received your HydraBus, you have a test firmware and the first things to do is to update the firmware (using USB DFU) with latest firmware from https://github.com/bvernoux/hydrafw/releases with following steps:

**Important: If you have bought an HydraNFC Shield board you shall only connect it on TOP of HydraBus.**

##Flash and use hydrafw on Linux

###Prerequisites for Linux:
    cd ~
    sudo apt-get install git dfu-util
    git clone https://github.com/bvernoux/hydrafw.git hydrafw
    cd ~/hydrafw

###Flash hydrafw on Linux:
![HydraBus board USB DFU mode](https://raw.githubusercontent.com/bvernoux/hydrafw/master/HydraBus_board.jpg)

Before this step you shall build the firmware or extract a prebuilt firmware from https://github.com/bvernoux/hydrafw/releases example `build_HydraFW.xxx.zip` and extract it in root of hydrafw in order to have build directory with all prebuilt files in it.
Steps to build the firmware are available in https://github.com/bvernoux/hydrafw

    cd ~/hydrafw
    read -p "`echo -e '\nConnect HydraBus pins BOOT0 to 3V3 and BOOT1 to GND (using two dual female splittable jumper wire) to enter USB DFU then\nPress [Enter] key to start flashing HydraBus Firmware...'`"
    sudo dfu-util -a 0 -d 0483:df11 -D ./build/hydrafw.dfu
    read -p "`echo -e '\nDisconnect MicroUsb cable from HydraBus and Disconnect 'BOOT0 to 3V3', 'BOOT1 to GND' and Reconnect microUSB to PC then\nPress [Enter] key to start using HydraBus with Putty or Screen'`"
    sudo cp 09-hydrabus.rules /etc/udev/rules.d/09-hydrabus.rules
    sudo udevadm trigger

_Note: If you have error to update the firmware with `dfu-util`, change USB port or try with an USB 2.0 Hub as there is sometimes problems with some USB2.0/USB3.0 ports, then retry `dfu-util` line._

###Using HydraBus with Putty Terminal on Ubuntu/Xubuntu...

    sudo apt-get install putty
    putty /dev/ttyACM0

###Using HydraBus, alternative method using screen for Debian...

    sudo apt-get install screen
    screen /dev/ttyACM0

HydraFW commands are described in wiki https://github.com/bvernoux/hydrafw/wiki/HydraFW-commands

