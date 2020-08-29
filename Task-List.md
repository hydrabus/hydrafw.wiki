The first place to look for open tasks that you can help with is the [Issues List](https://github.com/hydrabus/hydrafw/issues).

The following list will be removed once everything is moved to the Issues List, completed, or obsolete. If you are interested in helping with any of these tasks, coordinate with the person in parentheses.
Try IRC first (freenode channel [#hydrabus](http://webchat.freenode.net/?channels=hydrabus)), then email.

### HydraFW v0.10 Work In Progress:
- [X] Smart Card support (Big thanks to the contributors [Baldanos](https://github.com/Baldanos)/[sylvainpelissier](https://github.com/sylvainpelissier)/[Azox](https://github.com/0x8008135))
  - From commit [97ab4b4](https://github.com/hydrabus/hydrafw/commit/97ab4b4d11d7f1809a86373cdf3cd80cabac75f1) up to [e93be6c](https://github.com/hydrabus/hydrafw/commit/e93be6ced16bcbc0faacd2ac24fa5fa1bedf6d0e)
  - Wiki documentation [Smart Card guide(Console)](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SMARTCARD-guide) and [Binary Smart Card guide(Binary mode)](https://github.com/hydrabus/hydrafw/wiki/HydraFW-binary-SMARTCARD-mode-guide)
- [X] pyHydrabus Python bindings (Thanks to [Gheko](https://github.com/ghecko) for helping on this)
- [X] Auxiliary pin support in binary mode
- [X] ADC trigger mode
- [X] SWD bruteforce
- [X] CLI syntax improvements (Thanks to [Azox](https://github.com/0x8008135))
- [X] Auxiliary pin support in CLI mode
- [X] I2C for non intrusive sniffer for SDA line
- [X] Binary NFC mode (Thanks to [gvinet](https://github.com/gvinet/))
- [X] Serprog mode (see https://github.com/hydrabus/hydrafw/wiki/HydraFW-SPI-guide#flashrom-usage for more details)
- [X] Build/Debug with STM32CubeIDE using SWD and SWO traces (see [Getting-Started-with-HydraBus-and-STM32CubeIDE](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus-and-STM32CubeIDE))
- [ ] TBD

### HydraFW TODO/IDEA:

##### Generic:

- Add new utilities:

  - [ ] Multimeter up to 3.3V/7.2MSPS(12bits) with logging in µSD file in real-time.

- Bootloader idea [using official HydraBus (bootloader) OpenMoko USB ID](https://github.com/hydrabus/hydrafw/wiki#hydrabus-usb-vidpid):
  - [ ] USB DFU boot like implemented in actual firmware by keeping UBTN pressed during power ON.
  - [ ] Read a configuration file from SDcard(if present) and boot a custom firmware from SDcard(execution in SRAM).
  - [ ] other idea TBD.

- Protection/Debug features(for developer):
  - [ ] Implement basic stack overflow/underflow check with canaries between each stack (probably need chibios patch)
  - [ ] Implement advanced stack overflow/underflow protection using M4F MPU

##### HydraBus specific:
- [ ] Generate DAC output advanced mode using waveform and DMA to generate Sin, Square ...
  - [ ] Add Offset and Frequency parameter for waveforms.
- [ ] 1-Wire:
  - [ ] Add overdrive mode
- [ ] i2c:
  - [ ] Slave mode
  - [ ] Number of bits (7, 8, 10)
- [ ] spi:
  - [ ] Number of bits (any number)
- [ ] can:
  - [ ] Replace the ID filter to a mask filter
- [ ] Waveform generator
- [ ] Measure time between two pin states using hardware timer
- [ ] New modes:
  - [ ] Parallel Bus (2 to 32bits) with mode sniffer, read and write (with option to log data in realtime to MicroSD) (depending on feedback)
  - [ ] 1 or 3 Wire with mode sniffer
  - [ ] Basic Scope up to 3.3V and up to 7.2MSPS/12bits
  - [-] Nand Flash x16 support (WILL NOT BE SUPPORTED, see [Nand support #12](https://github.com/hydrabus/hydrafw/issues/12)) 
- [ ] USB 1.x/2.0 LS/FS sniffer mode (using special passthrough mode with logging directly to MicroSD) (see [USB sniffer capability #21](https://github.com/hydrabus/hydrafw/issues/21))

##### HydraNFC specific:
HydraNFC Shield v1 is not supported anymore, see HydraNFC Shield v2 https://github.com/hydrabus/hydrafw_hydranfc_shield_v2

### Hardware Extension/Shield
- [ ] Extension using EEPROM:
  - [ ] Implement support of EEPROM extension detection with same hw & content as Beagle bone defined [here](https://github.com/jbdatko/eeprom_tutorial/blob/master/eeprom.md)

### Development Environment:
- [x] [Getting-Started-with-HydraBus-and-STM32CubeIDE](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus-and-STM32CubeIDE)

### DONE (please test with [HydraFW v0.9](https://github.com/hydrabus/hydrafw/releases/tag/v0.9-beta)):
- [ ] NAND flash mode. To test with more flash memories
- [ ] Wiegand mode
- [ ] LIN mode with [HydraLINCAN shield](https://github.com/smillier/HydraLINCAN)
- [X] CAN1 and CAN2 with [HydraLINCAN Shield](https://github.com/smillier/HydraLINCAN)
- [X] 1-Wire scan command with multiple devices
- [X] AVR flash / dump (do more tests)
- [X] [Binary mode](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Binary-mode-guide) (to do more tests)
- [X] JTAG (with different MCU/CPU and report what work what do not work ...)
