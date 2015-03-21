If you have just received your HydraBus, you have a test firmware and the first things to do is to update the firmware (using USB DFU) with latest firmware from https://github.com/bvernoux/hydrafw/releases with following steps:

**Important: If you have bought an HydraNFC Shield board you shall only connect it on TOP of HydraBus.**

1. Follow the step [**Flash and use hydrafw on Windows**](https://github.com/bvernoux/hydrafw/wiki/Getting-Started-with-HydraBus#flash-and-use-hydrafw-on-windows) or [**Flash and use hydrafw on Linux**](https://github.com/bvernoux/hydrafw/wiki/Getting-Started-with-HydraBus#flash-and-use-hydrafw-on-linux) depending on your system.
2. When a Host is connected to HydraBus USB1 or USB2 (with a PC or any device supporting USB Host(also OTG) communications device class also called Virtual Serial Port) with the help of a VT100 Terminal you can use HydraFW commands described in wiki https://github.com/bvernoux/hydrafw/wiki/HydraFW-commands

***

For more information see:
- http://hydrabus.com
- HydraFW Wiki: https://github.com/bvernoux/hydrafw/wiki

For Issue/Question see HydraFW Issue: https://github.com/bvernoux/hydrafw/issues

##Flash and use hydrafw on Windows

###Prerequisites for Windows:

* [Putty Terminal](http://www.putty.org) or other terminal to communicate with HydraBus board through USB called USB communications device class (or USB CDC).
* Download the latest release (.zip archive example build_HydraFW.xxx.zip): https://github.com/bvernoux/hydrafw/releases
* Optionally you can also build the firmware from source code see https://github.com/bvernoux/hydrafw/blob/master/README.md

###Flash hydrafw on Windows:
![HydraBus board USB DFU mode](https://raw.githubusercontent.com/bvernoux/hydrafw/master/HydraBus_board.jpg)

######1) PowerOff HydraBus board (disconnect all USB)
######2) Connect HydraBus pins "BOOT0 to 3V3" & "BOOT1 to GND" (using two dual female splittable jumper wire) to enter USB DFU
> Note: If your board firmware is HydraFW v0.5 or more, you can just keep pressing UBTN button at PowerON/Reset in order to enter USB DFU and you do not need any jumper wire.

######3) Connect MicroUsb cable from PC to HydraBus USB1 board, now windows shall detect a new device
If windows have problem to detect the device use an USB1.1 or 2.0 Hub as there is problem with USB3.0 port on some computer and windows version.
######4) Install the USB DFU driver
1. Download and Extract archive STSW-STM32080 from URL: [http://www.st.com/web/catalog/tools/FM147/CL1794/SC961/SS1533/PF257916](http://www.st.com/web/catalog/tools/FM147/CL1794/SC961/SS1533/PF257916)
* When archive STSW-STM32080 is extracted follow readme.txt (in root dir) to install USB DFU driver and other tools.

* Also depending on Windows system especially windows 8 or 8.1 it is required to disable signed driver else install of USB DFU Driver is impossible.
  * Step by step tutorial to disable signed driver on Win8.x:
[https://learn.sparkfun.com/tutorials/disabling-driver-signature-on-windows-8/disabling-signed-driver-enforcement-on-windows-8](https://learn.sparkfun.com/tutorials/disabling-driver-signature-on-windows-8/disabling-signed-driver-enforcement-on-windows-8)
  * Then repeat previous step to install USB DFU driver and other tools.

######5) Launch from current directory update_fw_usb_dfu_hydrafw.bat (will flash latest firmware during about 10s)
Before this step you shall build the firmware or extract a prebuilt firmware from https://github.com/bvernoux/hydrafw/releases example `build_HydraFW.xxx.zip` and extract it in root of `hydrafw` in order to have `build` directory with all prebuilt files in it.
Steps to build the firmware are available in https://github.com/bvernoux/hydrafw

_Note: If you have error to update the firmware, change USB port or try with an USB 2.0 Hub as there is sometimes problems with some USB2.0/USB3.0 ports, then retry this step._

######6) Disconnect MicroUsb cable from HydraBus and Disconnect "BOOT0 to 3V3" and "BOOT1 to GND"
######7) Reconnect MicroUsb cable on USB1 or USB2(both port are supported), Now hydrafw is started.
 When hydrafw is running and connected on a Windows XP, Vista, 7 & 8, 
 you need to install HydraBus Virtual COM Port Driver (only the first time) from: 
 [https://github.com/bvernoux/hydrafw/tree/master/driver_usb_cdc](https://github.com/bvernoux/hydrafw/tree/master/driver_usb_cdc)
* Also depending on Windows system especially windows 8 or 8.1 it is required to disable signed driver else install of USB CDC driver is impossible.
 * Step by step tutorial to disable signed driver on Win8.x:
[https://learn.sparkfun.com/tutorials/disabling-driver-signature-on-windows-8/disabling-signed-driver-enforcement-on-windows-8](https://learn.sparkfun.com/tutorials/disabling-driver-signature-on-windows-8/disabling-signed-driver-enforcement-on-windows-8)
 * Retry to install USB CDC driver (from https://github.com/bvernoux/hydrafw/tree/master/driver_usb_cdc)

###Using HydraBus with Putty Terminal on Windows:
1. In order to communicate with HydraBus (Through USB Virtual COM Port), I recommend the use of [Putty Terminal](http://www.putty.org)
1. HydraFW commands are described in wiki https://github.com/bvernoux/hydrafw/wiki/HydraFW-commands

***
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

 