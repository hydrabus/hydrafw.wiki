The first place to look for open tasks that you can help with is the [Issues List](https://github.com/hydrabus/hydrafw/issues).

The following list will be removed once everything is moved to the Issues List, completed, or obsolete. If you are interested in helping with any of these tasks, coordinate with the person in parentheses.

Try IRC first (libera.chat channel [#hydrabus at libera.chat](https://web.libera.chat/#hydrabus)), then email.

### HydraFW v0.11 Work In Progress:
- [X] [nlfx](https://github.com/nlfx) Implemented serprog protocol SPI speed for flashrom ([PR#124](https://github.com/hydrabus/hydrafw/pull/124)) (before it was hard coded to max speed)
- [X] UART Baud rate detector
- [X] Memory pool allocator for temporary buffers
- [X] Replace the CAN ID filter to a mask filter
- [X] [jbglaw](https://github.com/jbglaw) Implemented onewire scan for multiple devices (https://github.com/hydrabus/hydrafw/pull/139)](onewire: Implement `scan` for multiple devices)
- [X] [r12f](https://github.com/r12f) Implemented I2C clock stretching
  - [X] Console https://github.com/hydrabus/hydrafw/issues/141
  - [X] BBIO mode https://github.com/hydrabus/hydrafw/issues/143
- [X] Raw SDIO mode
- [ ] TBD

### HydraFW TODO/IDEA:

##### Generic:

- Add new utilities:

  - [ ] Multimeter up to 3.3V/7.2MSPS(12bits) with logging in µSD file in real-time.

- Bootloader idea [using official HydraBus (bootloader) OpenMoko USB ID](https://github.com/hydrabus/hydrafw/wiki#hydrabus-usb-vidpid):
  - [ ] USB DFU boot like implemented in actual firmware by keeping UBTN pressed during power ON.
  - [ ] Read a configuration file from SDcard(if present) and boot a custom firmware from SDcard(execution in SRAM).
  - [ ] other idea TBD.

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
- [ ] Waveform generator
- [ ] Measure time between two pin states using hardware timer
- [ ] New modes:
  - [ ] Parallel Bus (2 to 32bits) with mode sniffer, read and write (with option to log data in realtime to MicroSD) (depending on feedback)
  - [ ] 1 or 3 Wire with mode sniffer
  - [ ] Basic Scope up to 3.3V and up to 7.2MSPS/12bits
  - [ ] ~~Nand Flash x16 support~~ (WILL NOT BE SUPPORTED, see [Nand support #12](https://github.com/hydrabus/hydrafw/issues/12)) 
- [ ] USB 1.x/2.0 LS/FS sniffer mode (using special passthrough mode with logging directly to MicroSD) (see [USB sniffer capability #21](https://github.com/hydrabus/hydrafw/issues/21))

##### HydraNFC specific:
HydraNFC Shield v1.0 is now superseded by HydraNFC Shield v2 in an other fork see https://github.com/hydrabus/hydrafw_hydranfc_shield_v2 for more details

### Hardware Extension/Shield
- [ ] Extension using EEPROM:
  - [ ] Implement support of EEPROM extension detection with same hw & content as Beagle bone defined [here](https://github.com/jbdatko/eeprom_tutorial/blob/master/eeprom.md)

### Development Environment:
- [x] [Getting-Started-with-HydraBus-and-STM32CubeIDE](https://github.com/hydrabus/hydrafw/wiki/Getting-Started-with-HydraBus-and-STM32CubeIDE)

### DONE (please test with [HydraFW v0.10](https://github.com/hydrabus/hydrafw/releases/tag/v0.10-beta)):
- [x] NAND flash mode. To test with more flash memories
- [x] Wiegand mode
- [x] LIN mode with [HydraLINCAN shield](https://github.com/smillier/HydraLINCAN)
- [X] CAN1 and CAN2 with [HydraLINCAN Shield](https://github.com/smillier/HydraLINCAN)
- [X] 1-Wire scan command with multiple devices
- [X] AVR flash / dump (do more tests)
- [X] [Binary mode](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Binary-mode-guide) (to do more tests)
- [X] JTAG (with different MCU/CPU and report what work what do not work ...)
