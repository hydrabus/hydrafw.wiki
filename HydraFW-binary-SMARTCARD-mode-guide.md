# HydraFW binary SMARTCARD mode guide

This guide is updated towards firmware [release HydraFW master commit [e93be6c](https://github.com/hydrabus/hydrafw/commit/e93be6ced16bcbc0faacd2ac24fa5fa1bedf6d0e) or more]

## Commands
Once the SMARTCARD mode has been selected, the following commands are available : 
- `0b00000000` Return to main mode. Returns `BBIO1`
- `0b00000001` Mode identification. Returns `CRD1`
- `0b00000010` RST low. Returns `0x01`
- `0b00000011` RST high. Returns `0x01`
- `0b00000100` Write-then-read (see below)
- `0b00000110` Set CLK prescaler (see below)
- `0b00000111` Set Guard Time (see below)
- `0b0110xxxx` Set SMARTCARD speed
- `0b1000wxyz` Configure SMARTCARD port

## Command details
### Set SMARTCARD speed (`0b0110xxxx`)
This command sets the SMARTCARD device bitrate.
The four last bits will select the speed (int bits/sec) within the following list : 
- `0b0000` => 640
- `0b0001` => 1200
- `0b0010` => 2400
- `0b0011` => 4800
- `0b0100` => 9600
- `0b0101` => 19200
- `0b0110` => 31250
- `0b0111` => 38400
- `0b1010` => 115200

This commands returns `0x01` if successful, `0x00` in case of error.

### Write-then-read operation (`0b00000100`)
This command is used to send at most 4096 bytes and will read at most 4096 bytes of data.
Format : 
```
Byte 1           2          3          4          5         6        ...
|----------|----------|----------|----------|----------|----------|------...
 [command]    [Bytes to write]      [Bytes to read]       [Data to write
```
The bytes to read/write are in big-endian format.
All data will be buffered before being sent to the SMARTCARD. 
Read data will also be buffered on the Hydrabus. A `0x01` is sent before sending values back to the user.

### Set CLK prescaler (`0b00000110`)
This commands reads one byte, and sets the prescaler accordingly.
The following formula allows to calculate the final CLK frequency :
```
fclk = 42000000/<prescaler_value>
```

This commands returns `0x01` if successful, `0x00` in case of error.

### Set Guard Time (`0b00000111`)
This commands reads one byte, and sets the guard time value accordingly.

This commands returns `0x01` if successful, `0x00` in case of error.


### Configure SMARTCARD port (`0b1000wxyz`)
This allows to set the following parameters : 
- `w` sets the clock polarity value (`0` or `1`)
- `x` sets the stop bits (`0` or `1`)
- `y` sets the parity bit (`0` = even, `1` = odd)
- `z` sets the communication convention (`0`= inverse, `1` = normal)

This commands returns `0x01` if successful, `0x00` in case of error.

See https://github.com/hydrabus/hydrafw/wiki/HydraFW-SMARTCARD-guide for more explanation.
