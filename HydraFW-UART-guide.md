#HydraFW Bus UART (Universal Asynchronous Receiver/Transmitter)

```
Bus: UART, MIDI (universal asynchronous receiver transmitter).
Connections: two pins (RX/TX) and ground.
Output types: 3.3volt normal output, or open drain
(pull-up/pull-down resistors integrated in MCU or external).
Pull-up resistors: required for open collector output mode (2K – 10K).
Maximum Voltage: 5.5volts (5volt safe).

UART is also known as the common PC serial port.
The PC serial port operates at full RS232 voltage levels
(-13volts to +13volts) though, which are not compatible with the HydraBus.
```

This guide is updated towards firmware [release HydraFW v0.3 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.3-beta): **HydraFW (HydraBus/HydraNFC) v0.3-beta a1c311e 2014-10-31** 

##Protocol Interaction, syntax description:

`r` Read one byte by sending dummy byte (0xff). (r:1…255 for bulk reads)

`0b` Write this binary value. Format is 0b00000000 for a byte, but partial bytes are also fine: 0b1001.

`0x` Write this HEX value. Format is 0h01 or 0×01. Partial bytes are fine: 0xA. A-F can be lower-case or capital letters.

`0-255` Write this decimal value. Any number not preceded by 0x, or 0b is interpreted as a decimal value.

Write support optional repeat `:` (eg.: 10:1…255 for repeated write of same value 10 in this example)

`space` Value delimiter.
Use a space to separate numbers.
Any combination is fine, no delimiter is required between non-number values: {0x1 0xff 0 10 0b11}

`&` Delay 1uS. (&:1…10000 for multiple delays)

`%` Delay 1mS. (%:1…10000 for multiple delays)

##Configuration options:

**Hardware Info:**

UART1: TX=PA9, RX=PA10

UART2: TX=PA2, RX=PA3

**Device number:**

 1=UART1, 2=UART2

**Speed/Baudrate:**

1=300bps, 2=1200bps, 3=2400bps, 4=4800bps, 5=9600bps,
6=19200bps,7=38400bps,8=57600bps,9=115200bps, 10=31250bps,

manual up to 10.5mbps (just write the baudrate required)

**Parity:**

    1=8/none, 2=8/even, 3=8/odd

**Nb Stop Bit:**

    1=1 stop, 2=2 stop

**Example for UART1:**

`m` **3 1 5 1 1**

1. UART mode: **3**

1. UART device number: **1**

1. UART1 Speed: **5**=9600bps,

1. UART1 Parity: **1**=8/none,

1. UART1 Nb Stop Bit: **1**=1 stop

##Configuration Example:

**Configuration of UART1 9600bauds 8bits data, 1stop, no parity:**
```
> m 3 1 5 1 1
UART1 Speed:5=9600bps Parity:1=8/none Nb Stop Bit:1=1 stop
```
**Detailed configuration informations:**
```
uart1> i
Mode Info: m 3 1 5 1 1
Name=UART
Settings=UART1 Speed:5=9600bps Parity:1=8/none Nb Stop Bit:1=1 stop
Pins=UART1 TX=PA9, RX=PA10
```

**Example usage UART1 write:**
```
uart1> 0xFF 0 1 0x80 0x55 0xAA 0xFF 0x11:4
WRITE: 0xFF
WRITE: 0x00
WRITE: 0x01
WRITE: 0x80
WRITE: 0x55
WRITE: 0xAA
WRITE: 0xFF
WRITE: 0x11 0x11 0x11 0x11
```

##Additional informations about UART

For more details on UARTprotocol see:
http://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter
