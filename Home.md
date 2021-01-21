Welcome to the HydraBus/HydraFW wiki !

The [HydraBus (hardware)](http://hydrabus.com) with [HydraFW (firmware)](https://github.com/hydrabus/hydrafw) are used as an open source multi-tool for anyone interested in learning/developping/debugging/hacking/Penetration Testing for basic or advanced embedded hardware.

* For NFC support you can plug on top of HydraBus an optional open source hardware shield [HydraNFC](https://github.com/hydrabus/hydranfc) for more details on HydraNFC see http://hydrabus.com/hydranfc-1-0-specifications/

* For project status and information about HydraBus, visit the main HydraBus page at https://github.com/hydrabus/hydrabus or on official web site http://hydrabus.com

* For HydraFW native HydraBus/HydraNFC firmware changeLog see https://github.com/hydrabus/hydrafw/blob/master/CHANGELOG.md

## Documentation

* [Getting Started with HydraBus/HydraNFC and native firmware HydraFW](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus)
* How to Build/Flash/Use HydraFW:
  * [Windows](https://github.com/hydrabus/hydrafw/wiki/how-to-build-flash-and-use-hydrafw-on-windows)
  * [Linux](https://github.com/hydrabus/hydrafw/wiki/how-to-build-flash-and-use-hydrafw-on-linux)
* Developer Getting-Started with HydraBus and STM32CubeIDE
  * [Windows & Linux](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus-and-STM32CubeIDE)
  * [Coding style](https://github.com/hydrabus/hydrafw/blob/master/CODING_STYLE.md)
* Hardware:
  * [Documentations, schematics...](https://github.com/hydrabus/hydrabus/tree/master/hardware)
* Firmware (hydrafw) Application guides:
  * [JTAG/SWD OpenOCD guide](https://github.com/hydrabus/hydrafw/wiki/HydraFW-OpenOCD-guide)
  * [flashrom guide](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SPI-guide#flashrom-usage)
  * [AVR programming guide](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Binary-SPI-mode-guide#example-scripts)
  * [Logic Analyzer(SUMP) guide](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SUMP-guide)
* Firmware (HydraFW):
  * [HydraFW console commands](https://github.com/hydrabus/hydrafw/wiki/HydraFW-console-commands)
  * [HydraFW binary mode](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Binary-mode-guide)
  * [Tutorial How to ReadWrite SPIFlash with FlashROM and HydraBus](https://github.com/hydrabus/hydrafw/blob/master/contrib/How%20to%20ReadWrite%20SPIFlash%20with%20FlashROM%20and%20HydraBus.pdf)
  * [Tutorial HydraNFC](https://github.com/hydrabus/hydrafw/wiki/HydraFW-HydraNFC-TRF7970A-Tutorial)

## How to Help

* [Task List / TODO](https://github.com/hydrabus/hydrafw/wiki/Task-List)
* [Coding Style of the project](https://github.com/hydrabus/hydrafw/blob/master/CODING_STYLE.md)
* [Firmware Issues/Remarks or ask new features](https://github.com/hydrabus/hydrafw/issues)
* Check you code with static analysis tool like CppCheck http://cppcheck.sourceforge.net
* Update/add guide/tutorial/video... in this wiki

## HydraBus USB VID/PID
| Vendor ID|Product ID|Description|
|---|---|---|
|0x1d50|0x60a6|HydraBus (bootloader)|
|0x1d50|0x60a7|HydraBus (hydrafw)|

Thanks to Harald Welte and OpenMoko USB Products ID http://wiki.openmoko.org/wiki/USB_Product_IDs
VID/PID HydraBus (hydrafw) is implemented since HydraFW v0.5 Beta(bootloader will come later).

