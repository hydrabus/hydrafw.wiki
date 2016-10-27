#HydraFW Binary mode guide

This guide is updated towards firmware [release HydraFW v0.7 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.7-beta): **HydraFW (HydraBus) v0.7-beta-10 (May 12, 2016)**

##Binary mode description:

Like the bus pirate, HydraBus can be used inwith a more compact protocol which allows scripting its usage
- Syntax is similar to bus pirate (where applicable)
- Currently supported modes : 
  - Raw-wire
     - 2-WIRE (Since [3679dc0601220ee4ac897d7e3af4cb59b545e984](https://github.com/bvernoux/hydrafw/commit
/3679dc0601220ee4ac897d7e3af4cb59b545e984))
     - 3-WIRE (Since [a9681c5e39155f7ae1b6e1b2668950ef70b1223b](https://github.com/bvernoux/hydrafw/commit/a9681c5e39155f7ae1b6e1b2668950ef70b1223b))
  - I2C (Since [53ab788fa02beac41ae7e1d3e392f5bc38fd8b83](https://github.com/bvernoux/hydrafw/commit/53ab788fa02beac41ae7e1d3e392f5bc38fd8b83))
  - SPI (Since [a6c9697a7f69feabd5f0452d7940fcfad4630b5e](https://github.com/bvernoux/hydrafw/commit/a6c9697a7f69feabd5f0452d7940fcfad4630b5e))
  - JTAG/[OpenOCD same as BusPirate](https://cybermashup.com/2014/05/01/jtag-debugging-made-easy-with-bus-pirate-and-openocd/) (Since [f5350d1e25358f6e86d496d035a172ea5c7baa81](https://github.com/bvernoux/hydrafw/commit/f5350d1e25358f6e86d496d035a172ea5c7baa81))
  - CAN (Since [da87a52f0078185c5a3df9d2279181216ec442a1](https://github.com/bvernoux/hydrafw/commit/da87a52f0078185c5a3df9d2279181216ec442a1))
  - PIN (Since [e9451c71dfbe44fe5623be493c0cfa1c307aae29](https://github.com/bvernoux/hydrafw/commit/e9451c71dfbe44fe5623be493c0cfa1c307aae29))
  - CAN (Since [2a776ba08dec93240f3ef9504aa0fddfe307270a](https://github.com/bvernoux/hydrafw/commit/2a776ba08dec93240f3ef9504aa0fddfe307270a))

**Note** All hex (`0x00`)  or binary (`0b00000000`) values below represent a raw byte, not an ASCII string.

##Usage
###Enter binary mode
Send 20 `0x00` (null bytes) to Hydrabus. It should then respond with the string `BBIO1`

###Main mode commands
- `0b00000000` Reset binary mode. Returns `BBIO1`
- `0b00000001` [SPI mode](https://github.com/bvernoux/hydrafw/wiki/HydraFW-Binary-SPI-mode-guide) Returns `SPI1`
- `0b00000010` [I2C mode](https://github.com/bvernoux/hydrafw/wiki/HydraFW-Binary-I2C-mode-guide) Returns `I2C1`
- `0b00000011` [UART mode](https://github.com/bvernoux/hydrafw/wiki/HydraFW-binary-UART-mode-guide) Returns `ART1`
- `0b00000100` 1-Wire mode. Returns `1W01` TO BE DONE
- `0b00000101` [Raw-wire mode](https://github.com/bvernoux/hydrafw/wiki/HydraFW-binary-raw-wire-mode-guide) Returns `RAW1`
- `0b00000110` JTAG mode. Returns `OCD1`
- `0b00001000` [CAN mode](https://github.com/bvernoux/hydrafw/wiki/HydraFW-Binary-CAN-mode-guide) Returns `CAN1`
- `0b00001001` [PIN mode](https://github.com/bvernoux/hydrafw/wiki/HydraFW-binary-PIN-mode-guide) Returns `PIN1`
- `0b00001111` Returns to console mode.

##Related information
Information about the bus pirate binary mode is available here : 
http://dangerousprototypes.com/2009/10/09/bus-pirate-raw-bitbang-mode/