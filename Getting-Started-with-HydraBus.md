The [HydraBus (hardware)](https://hydrabus.com/hydrabus-1-0-specifications) with [HydraFW (firmware)](https://github.com/hydrabus/hydrafw) are used as an open source multi-tool for anyone interested in learning/developping/debugging/hacking/Penetration Testing for basic or advanced embedded hardware.

The MCU is one of the fastest Cortex M4F on the market and is more than 40X faster than an Arduino (STM32F405, 32bits@168MHz=210DMIPS vs Arduino Uno, 8bits@16MHz=5.2DMIPS).

HydraBus can be also used as Test Bench for hardware validation/test with help of embedded python script or native C/C++ firmware and it is a perfect tool for hardware pentesting.

HydraBus is evolutive with the help of “Shield” hardware extensions:
* NFC 13.56MHz Shield (Reader/Programmer/Emulation...) see [HydraNFC Shield v2](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2)
* LIN / Dual CAN Bus Shield see [HydraLINCAN](https://github.com/smillier/HydraLINCAN)
* 8bit Nand Flash (Reader/Programmer) Shield see [HydraFlash](https://github.com/Baldanos/HydraFlash) (see also https://github.com/hydrabus/DumpFlash-Hydrabus)
* SPI/I2C SOIC8 EEPROM (Reader/Programmer) Shield see [HydraEEPROM](https://github.com/Baldanos/HydraEEPROM)
* HydraBus v1.0 Shield / Breakout board for ESP-WROOM-32 (ESP32) [HydraESP32](https://github.com/bvernoux/hydraESP32)

HydraBus use cases:
* Communicate with multiple protocols/hardware: 
  *  [1-wire](https://github.com/hydrabus/hydrafw/wiki/HydraFW-1-wire-guide), [2-wire](https://github.com/hydrabus/hydrafw/wiki/HydraFW-2wire-guide), [3-wire](https://github.com/hydrabus/hydrafw/wiki/HydraFW-3wire-guide), [UART](https://github.com/hydrabus/hydrafw/wiki/HydraFW-UART-guide), [SPI](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SPI-guide), [I²C](https://github.com/hydrabus/hydrafw/wiki/HydraFW-I2C-guide), [JTAG/SWD](https://github.com/hydrabus/hydrafw/wiki/HydraFW-JTAG-guide), [CAN](https://github.com/hydrabus/hydrafw/wiki/HydraFW-CAN-guide), [SMARTCARD](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SMARTCARD-guide) …
* Debugging/Programming with [JTAG/SWD with OpenOCD](https://github.com/hydrabus/hydrafw/wiki/HydraFW-OpenOCD-guide)
* Identifying, reading, writing, verifying and erasing SPI flash chips with native [flashrom support (serprog)](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SPI-guide#flashrom-usage)
* Programming [Arduino/AVR MCU with avrdude](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Binary-SPI-mode-guide#example-scripts)
* 1-3wire / I²C / UART / SPI ... sniffing with [sigrok](https://sigrok.org)/[PulseView](https://sigrok.org/wiki/PulseView) in logic analyzer mode (using [SUMP protocol](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SUMP-guide)) 
* Python scripting using the [Binary mode](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Binary-mode-guide)
* Save/Read data to/from [micro SD card](https://github.com/hydrabus/hydrafw/wiki/HydraFW-console-commands)
* USB OTG port
...

Video related to HydraBus / HydraNFC:
* [9 Sept 2022 Flashback Team Extracting Firmware from Embedded Devices (SPI NOR Flash)](https://www.youtube.com/watch?v=nruUuDalNR0)
* [HydraBus Assembly Video](https://www.youtube.com/watch?v=nruUuDalNR0)
  * See also https://lab401.com/development/15-hydrabus.html
* [HydraNFC Getting Started Video](https://www.youtube.com/watch?v=-bYXXqPaB4s)
* [HydraBus / HydraNFC unboxing & Assembly Video](https://www.youtube.com/watch?v=D-alGCsmqPU)
  * See also https://lab401.com/development/16-hydrabus.html

Press/Blogs related to HydraBus
* [HydraBus in Francophone Magazine HACKABLE N°53 MARS/AVRIL 2024](https://hydrabus.com/2024/02/17/hydrabus-in-francophone-magazine-hackable-n53-mars-avril-2024/)
* [Nov 2023 Ph0wn eZine Issue #01 (PDF)](https://ph0wn.org/assets/pdf/ph0wnmag-01.pdf)
* [17 Apr 2023 I hack, U-Boot (Synacktiv/Théo Gordyjan)](https://www.synacktiv.com/publications/i-hack-u-boot.html)
* [03 Mar 2023 Hardware investigation of wireless keyloggers (Synacktiv/Antoine Cervoise)](https://www.synacktiv.com/en/publications/hardware-investigation-of-wireless-keyloggers.html)
* [9 Dec 2021 Hacking the My Arcade Contra Pocket Player - Part I (TrustedSec/Rob Simon)](https://trustedsec.com/blog/hacking-the-my-arcade-contra-pocket-player-part-i)
* [31 Mar 2021 TrendMicro articles about LoRaWAN security in 3 parts (TrendMicro/Sebastien Dudek)](https://hydrabus.com/2021/03/31/trendmicro-articles-about-lorawan-security-in-3-parts-spoiler-use-of-hydrabus-is-in-part3)
* [29 Aug 2020 Read & Fuzz contactless smart cards with HydraNFC v2 (Part 2) (Guillaume Vinet)](https://hydrabus.com/2020/08/30/read-fuzz-contactless-smart-cards-with-hydranfc-v2-part-2)
* [29 Aug 2020 Read & Fuzz contactless smart cards with HydraNFC v2 (Part 1) (Guillaume Vinet)](https://hydrabus.com/2020/08/29/read-fuzz-contactless-smart-cards-with-hydranfc-v2)
* [15 June 2020 SWD Bonus – MEM-AP security (Kudelski Security/Nicolas Oberli)](https://research.kudelskisecurity.com/2020/06/15/swd-bonus-mem-ap-security)
* [13 Oct 2019 PC to GBA interface -- Part 1 (entropyqueen)](https://entropyqueen.github.io/posts/PC_to_GBA_interface_-_Part_1)
* [31 Jul 2019 SWD part 2 : the MEM-AP (Kudelski Security/Nicolas Oberli)](https://research.kudelskisecurity.com/2019/07/31/swd-part-2-the-mem-ap)
* [16 May 2019 SWD – ARM’s alternative to JTAG (Kudelski Security/Nicolas Oberli)](https://research.kudelskisecurity.com/2019/05/16/swd-arms-alternative-to-jtag)
* [19 Dec 2018 Ph0wn, my first IoT CTF - Part 3 using HydraBus (Sebastien Andrivet)](http://sebastien.andrivet.com/en/posts/ph0wn-my-first-iot-ctf-part-3/)
* [24 Oct 2018 - Hackaday building-a-proof-of-concept-hardware-implant](https://hackaday.com/2018/10/24/building-a-proof-of-concept-hardware-implant)
  * [14 Nov 2018 Video BlackAlps 2018: Build Your Own Hardware Implant (Nicolas Oberli)](https://www.youtube.com/watch?v=28iSZRN30rw)
* [23 Oct 2018 - kudelskisecurity build-your-own-hardware-implant](https://research.kudelskisecurity.com/2018/10/23/build-your-own-hardware-implant)
* [8 Oct 2018 - HydraBus RTL-SDR tuner R820T2 (Russian)](https://eax.me/r820t2-module/)
* [3 Oct 2018 - HydraBus/HydraNFC "How to steal money from a contactless card and Apple Pay" zhovner/HABR (Russian)](https://habr.com/post/422551/)
* [16 Jul 2018 - HydraBus Presentation (Russian)](https://eax.me/hydrabus/)
* [2 Oct 2017 - HydraBus Presentation (entropyqueen)](https://entropyqueen.github.io/posts/HydraBus_presentation)
* [1 Oct 2014 - cnx-software HydraBus/HydraNFC](https://www.cnx-software.com/2014/10/01/hydrabus-is-an-open-source-hardware-stm32-devkit-with-support-for-nfc-via-hydranfc-shield/)

Conference Talk related to HydraBus:
* https://www.blackalps.ch/ba-17/files/talks/BlackAlps17-Vernoux.pdf

Tutorial/Workshop/Training related to HydraBus:
* [Dump all the (ARM) things ! (Baldanos/Barbhack 2023)](https://www.barbhack.fr/2023/assets/slides/23-barbhack-Dump_all_the_ARM_things.pdf)
* https://github.com/parallelbeings/Debug_Authentication_LPC55S6x
* https://entropyqueen.github.io/posts/HydraBus_presentation
* https://github.com/rdomanski/hardware_hacking/tree/master/my_talks/Hardware_Hacking_101

Tutorial related to HydraBus & HydraNFC:
* https://github.com/hydrabus/hydrafw/wiki/HydraFW-HydraNFC-TRF7970A-Tutorial

Hack/Challenge using HydraBus:
* [Riscure Rhme-2016](https://github.com/Riscure/Rhme-2016)
  * [GPIO/Timing (WhackTheMole)](https://github.com/hydrabus/rhme-2016/blob/master/Other/WhackTheMole.md)
  * [Fault Injection (Fiasco)](https://github.com/hydrabus/rhme-2016/blob/263ea8ecab2302e6ab194601c67d2fb8902b469d/FaultInjection/Fiasco.md)
  * [Password/Timing Attack (SecretSauce)](https://github.com/hydrabus/rhme-2016/blob/263ea8ecab2302e6ab194601c67d2fb8902b469d/Other/SecretSauce.md)

***

If you have just received your [HydraBus (v1.0 Rev1_5)](https://github.com/hydrabus/hydrabus/tree/master/hardware/HydraBus_1_0_Rev1_5_Kicad) (see https://hydrabus.com/hydrabus-1-0-specifications) the factory flashed firmware is [HydraFW (HydraBus) v0.11-1-g4d74500 2023-05-09](https://github.com/hydrabus/hydrafw/releases/tag/v0.11), if you want the [latest features](https://github.com/hydrabus/hydrafw/blob/master/CHANGELOG.md) you can update it (using USB DFU) with [latest firmware](https://github.com/hydrabus/hydrafw/releases) with following steps:

**Important: If you have an HydraNFC v1 or V2 Shield you shall only connect it on TOP of HydraBus (you shall push it strongly to be fully connected).**

1. Follow the step [**Flash and use hydrafw on Windows**](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus-flash-and-use-hydrafw-on-windows) or [**Flash and use hydrafw on Linux**](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus-flash-and-use-hydrafw-on-linux) depending on your system.
2. When a Host is connected to HydraBus USB1 or USB2 (with a PC or any device supporting USB Host(also OTG) communications device class also called Virtual Serial Port) with the help of a VT100 Terminal you can use HydraFW console commands described in wiki https://github.com/hydrabus/hydrafw/wiki/HydraFW-console-commands

***

For more details on HydraBus/HydraNFC and HydraFW (the official firmware for HydraBus/HydraNFC) see following links:

Official web pages HydraBus
* http://hydrabus.com
* http://hydrabus.com/hydrabus-1-0-specifications
* http://hydrabus.com/hydranfc-1-0-specifications
* https://hydrabus.com/hydranfc-shield-v2-specifications

HydraBus/HydraNFC official firmware HydraFW
* https://github.com/hydrabus/hydrafw

Wiki for HydraFW (Support HydraBus/HydraNFC)
* https://github.com/hydrabus/hydrafw/wiki

Alternative firmware:
* HydraBus microPython
  * https://github.com/hydrabus/hydrabus#official-micro-python-port-for-hydrabus

* HydraBus JTAG/SWD debugger (using Black Magic FW)
  * https://github.com/hydrabus/hydrabus#official-black-magic-jtagswd-debugger-port-for-hydrabus

HydraBus Hardware
* https://github.com/hydrabus/hydrabus

HydraNFC Hardware
* https://github.com/hydrabus/hydranfc

For Issue/Question see HydraFW Issue
* https://github.com/hydrabus/hydrafw/issues
* https://hydrabus.com/contact
