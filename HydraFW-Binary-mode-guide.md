#HydraFW Binary mode guide

**This guide is updated towards development firmware**

##Binary mode description:

Like the bus pirate, HydraBus can be used inwith a more compact protocol which allows scripting its usage
- Syntax is similar to bus pirate (where applicable)
- Currently supported modes : 
  - SPI (Since https://github.com/bvernoux/hydrafw/commit/a6c9697a7f69feabd5f0452d7940fcfad4630b5e)
  - JTAG/OpenOCD (Since https://github.com/bvernoux/hydrafw/commit/f5350d1e25358f6e86d496d035a172ea5c7baa81)
  - CAN (Since https://github.com/bvernoux/hydrafw/commit/da87a52f0078185c5a3df9d2279181216ec442a1)

##Usage
###Open binary mode
Send 20 `0x00` (null bytes) to Hydrabus. It should then respond with the string `BBIO1`

###Main mode commands
- `0b00000000` Reset binary mode. Returns `BBIO1`
- `0b00000001` SPI mode. Returns `SPI1`
- `0b00000010` I2C mode. Returns `I2C1` TO BE DONE
- `0b00000011` UART mode. Returns `ART1` TO BE DONE
- `0b00000100` 1-Wire mode. Returns `1W01` TO BE DONE
- `0b00000101` Raw-wire mode. returns `RAW1` TO BE DONE
- `0b00000110` JTAG mode. Returns `OCD1`
- `0b00001000` CAN mode. Returns `CAN1`
- `0b00001111` Returns to console mode.

###SPI mode
Once the SPI mode has been selected, the following commands are available : 
- `0b00000000` Return to main mode. Returns `BBIO1`
- `0b00000010` Puts the CS pin low
- `0b00000011` Puts the CS pin high
- `0b00000100` Write-then-read (see below)
- `0b00000101` Write-then-read with no chip select (see below)
- `0b00001101` Sniff all SPI trafic (see below)
- `0b00001110` Sniff SPI data when CS is low
- `0b00001111` Sniff SPI data when CS is high
- `0b0001xxxx` Bulk SPI transfer
- `0b01000000` configure peripherals
- `0b01100xxx` Set SPI speed
- `0b10000000` Configure SPI port

####Write-then-read operation
This command is used to send at most 4096 bytes and will read at most 4096 bytes of data.
Format : 
```
Byte 1           2          3          4          5         6        ...
|----------|----------|----------|----------|----------|----------|------...
 [command]    [Bytes to write]      [Bytes to read]       [Data to write
```