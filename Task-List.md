The first place to look for open tasks that you can help with is the [Issues List](https://github.com/bvernoux/hydrafw/issues).

The following list will be removed once everything is moved to the Issues List, completed, or obsolete. If you are interested in helping with any of these tasks, coordinate with the person in parentheses.
Try IRC first (freenode channel [#hydrabus](http://webchat.freenode.net/?channels=hydrabus)), then email.

###HydraFW v0.6 (Work In Progress to be released soon):

##### Generic:
- [X] Update of [tokenline](https://github.com/biot/tokenline), now both T_ARG_INT and T_ARG_FLOAT take **k**, **m** and **g** suffixes and apply a decimal factor on both argument types.
It is always compatible with old syntax **khz**, **mhz**, **ghz** (only first character is checked).

##### HydraBus specific:
- [X] Added mode **2-wire** (support frequency up to 1MHz) (thanks to [Baldanos](https://github.com/Baldanos))
- [X] Added new token **~** (T_TILDE) to write random byte (thanks to [Baldanos](https://github.com/Baldanos))
- [X] Random number generator (using STM32 hardware RNG) see command **random** which returns a 32bit random number in hex (thanks to [Baldanos](https://github.com/Baldanos))
- [x] JTAG scanner/debugger mode like [JTAGulator](http://www.grandideastudio.com/portfolio/jtagulator/) (thanks to [Baldanos](https://github.com/Baldanos))
	###### Features:
	 - Classic JTAG (TDI/TDO/TMS/TCK)
	 - Can be used with command line
	 - BusPirate-compatible OpenOCD binary mode (**openocd** command)
	 - Can scan a JTAG bus with IDCODE and BYPASS methods (**idcode** and **bypass** commands)
	 - Can try to find JTAG bus on all GPIOB pins (like JTAGulator) (**brute** command)

	###### TODO:
	 - Enhance port speed
	 - Enhance binary mode
	 - Add support for TRST
	 - Add support for MSB/LSB when reading

	For more details see Pull request: software JTAG mode #20 https://github.com/bvernoux/hydrafw/pull/20 
- [x] Logic Analyzer mode new command **sump** up to 1MHz 16chan with SUMP support (thanks to [Baldanos](https://github.com/Baldanos))
 - Compatible with ols-0.9.7.2 see http://ols.lxtreme.nl see also ols profile for hydrabus
https://github.com/bvernoux/hydrafw/blob/master/ols.profile-hydrabus.cfg
 - Compatible with sigrok: sigrok-cli & PulseView see http://sigrok.org

- [x] CAN mode (thanks to [Baldanos](https://github.com/Baldanos) & [smillier](https://github.com/smillier))

	Needs a dedicated shield to communicate with a real CAN bus (see https://github.com/smillier/HydraOBD)

	###### Hardware HydraOBD Shield:
	 - Work in progress see https://github.com/smillier/HydraOBD

	###### Features:
	 - Support CAN bus 1 or 2 (speed up to 2M)
	 - Support **read**, read **continuous**, write, **id** and **filter** commands

- [x] UART: Raw mode sniffer added see command **bridge** in uart mode (thanks to [Baldanos](https://github.com/Baldanos))
- [x] UART: fix bug in baudrate->BRR (thanks to [doegox](https://github.com/doegox))

##### HydraNFC specific:
- [x] HydraNFC Tag Emulation UID Mifare 1K & ISO14443A
 - Mifare Emulation (Anticol+UID+HALT) see new command **emul-mifare**
 - ISO14443A Emulation (TRF7970A hardware Anticol/UID) see new command **emul-3a**

	###### TODO:
	More accurate emulation (it is too fast today and not compliant with ISO14443A ...)

- [x] Rename command **mifare** to **typea** (ISO14443A) as it was not specific to MIFARE
- [x] **scan** command now support 4 and 7bytes UID (thanks to [NicoHub](https://github.com/NicoHub))
- [x] Sniffer new command **sniff-dbg** with following new features:
 - Add after each 8bits/byte the parity (ASCII char "0" or "1" + space)
 - End Of Frame Timestamp + RSSI

###HydraFW v0.7 TODO:

##### Generic:
- [ ] Implement new USB stack(replace the one from chibios) based on [STM32Cube USB Host/Device](http://www.st.com/web/en/catalog/tools/PF259243)
  - [ ] Implement for USB1, USB Composite with:
    - [ ] USB CDC(for terminal)
    - [ ] Raw Bulk IN/OUT(used for binary mode)
  - [ ] Implement for USB2, USB Composite with:
    - [ ] USB CDC(for terminal)
    - [ ] Raw Bulk IN/OUT(used for binary mode)
    - [ ] Mass Storage (using microSD card)
  - [ ] Implement Ctrl-C Abort which work like UBTN press to stop waiting.
- [ ] Implement new SD card driver(replace the one from chibios) based on [STM32Cube HAL](http://www.st.com/web/en/catalog/tools/PF259243)
  - [ ] Implement detection & setting of high-speed microSD, in order to set frequency to 48MHz (instead of default 24MHz).
  - [ ] Check possibility to avoid IRQ and use DMA for microSD access in order to use microSD to read/write during real-time task (SPI/UART/I2C sniffer, read ADC, read GPIO, NFC sniffer/log...)
- [ ] Add binary mode:
  - [ ] In Firmware for USB1 and USB2(using Raw Bulk IN/OUT dedicated to binary mode) supporting SPI, I2C, UART.
  - [ ] In Host tools(Windows/Linux... using libusb) to communicate with binary mode SPI, I2C, UART.

##### HydraNFC specific:
- [ ] NFC Sniffer (ISO14443A/MIFARE) command for Wireshark with specific dissector (thanks to [NicoHub](https://github.com/NicoHub))
 - To be released see https://github.com/NicoHub/Wireshark-RFID-dissector for more details

###HydraFW TODO/IDEA:
- [ ] Use "SPI1", "UART2" etc instead of 1/2 when specifying device to use the same for "DAC1" & "DAC2"...
- [ ] Generate DAC output advanced mode using waveform and DMA to generate Sin, Square ...
  - [ ] Add Offset and Frequency parameter for waveforms.
- [ ] SD commands:
  - [ ] New feature: Replay some terminal commands from a specified sd file, command name TBD
- [ ] All modes:
  - [ ] Use freeform string as byte sequence, instead of freeform integers
- [ ] i2c:
  - [ ] Slave mode
  - [ ] Number of bits (7, 8, 10)
- [ ] spi:
  - [ ] Number of bits (any number)
- [ ] Measure frequency (from 1282Hz to 84MHz, 128Hz to 8.4Mhz too, autorange ...)
- [ ] Waveform generator
- [ ] New modes:
  - [ ] Parallel Bus (2 to 32bits) with mode sniffer, read and write (with option to log data in realtime to MicroSD) (depending on feedback)
  - [ ] 1/2/3 Wire with mode sniffer, read and write (depending on feedback)
  - [ ] Basic Scope up to 3.3V and up to 7.2MSPS/12bits
  - [ ] Nand Flash x8 and x16 support (see https://github.com/bvernoux/hydrafw/issues/12)
- [ ] USB 1.x/2.0 LS/FS sniffer mode (using special passthrough mode with logging directly to MicroSD) (depending on feedback)
- [ ] Cleanup files trf7970a/src/trf797x.c & trf7970a/src/trf_spi.c and change license to Apache 2.0
- [ ] NFC:
  - [ ] Scan:
    - [ ] support 10-byte UIDs (If someone find Tags with 10 bytes UID)
    - [ ] implement real anti-collision (be able to detect 2 tags)
  - [ ] Sniffer:
    - [ ] real-time write in SD card to sniff during ultra long session (limited by SD card file size and not by the internal 64KB buffer)
    - [ ] add optional timestamp global and relative(between data) with at least 73.75ns resolution(for 13.56MHz)
    - [ ] Mode for ISO14443B and ISO15693 or lot of other mode TBD (raw specific mode)
  - [ ] Emulator mode (Card Emulation) is planned and lot of other modes TBD (like raw mode to modulate even proprietary protocol on 13.56MHz)
    - [ ] Emulation Tag Mifare One UID in Alpha (timings are not compliant, need more test...) is available https://github.com/bvernoux/hydrafw/blob/master/hydranfc/hydranfc_emul_mifare.c
    - [ ] Emulation Tag ISO14443A Tag UID in Alpha (need more test...) is available https://github.com/bvernoux/hydrafw/blob/master/hydranfc/hydranfc_emul_14443a_sdd.c
- [ ] Add new utilities:
  - [ ] SPI for non intrusive sniffer for MISO/MOSI line (with support of /CS)
  - [ ] I2C for non intrusive sniffer for SDA line (with support of /CS)
  - [ ] Multimeter up to 3.3V/7.2MSPS(12bits) with logging in µSD file in real-time.

- [ ] Bootloader idea [using official HydraBus (bootloader) OpenMoko USB ID](https://github.com/bvernoux/hydrafw/wiki#hydrabus-usb-vidpid):
  - [ ] USB DFU boot like implemented in actual firmware by keeping UBTN pressed during power ON.
  - [ ] Read a configuration file from SDcard(if present) and boot a custom firmware from SDcard(execution in SRAM).
  - [ ] other idea TBD.

- [ ] Protection/Debug features(for developer):
  - [ ] Implement basic stack overflow/underflow check with canaries between each stack (probably need chibios patch)
  - [ ] Implement advanced stack overflow/underflow protection using M4F MPU

###Hardware Extension/Shield
- [ ] Extension using EEPROM:
  - [ ] Implement support of EEPROM extension detection with same hw & content as Beagle bone defined [here](https://github.com/jbdatko/eeprom_tutorial/blob/master/eeprom.md)

###Development Environment:
- [ ] Tutorial for [EmBitz](http://www.emblocks.org/web/downloads-main) to load project and debug it (Windows only)
- [ ] Tutorial for Eclipse/ChibiStudio to load project and debug it (Windows only)
- [ ] Tutorial for Eclipse to load project and debug it (Linux)

###DONE (please test with HydraFW v0.6):
- [ ] CAN with HydraOBD Shield
- [ ] JTAG (with different MCU/CPU and report what work what do not work ...)
- [ ] 2-wire (I have tested mainly the write with different speed need to check the read ...)
- [ ] Logic Analyzer mode (to do more tests)
