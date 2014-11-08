#HydraFW Bus I2C (Inter-Integrated Circuit)

```
Bus: I2C (Inter-Integrated Circuit)
Connections: two pins (SDA/SCL) and ground
Output types: open drain/open collector
Pull-up resistors: pull-ups always required (2K - 10K ohms)
(pull-up/pull-down resistors integrated in MCU or external).

Maximum voltage: 5.5volts (5volt safe)

I2C is a common 2-wire bus for low speed interfaces.
```

This guide is updated towards firmware [release HydraFW v0.3 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.3-beta): **HydraFW (HydraBus/HydraNFC) v0.3-beta a1c311e 2014-10-31** 

##Protocol Interaction, syntax description:

`[` or `{` Send I2C Start or Re-Start condition.

`]` or `}` Send I2C Stop condition.

`r` Read one byte, send ACK. (r:1…255 for bulk reads)

`0b` Write this binary value, check ACK. Format is 0b00000000 for a byte, but partial bytes are also fine: 0b1001. 

`0x` Write this HEX value, check ACK. Format is 0x01. Partial bytes are fine: 0xA. A-F can be lower-case or capital letters. 

`0-255` Write this decimal value, check ACK. Any number not preceded by 0x or 0b is interpreted as a decimal value. 

Write support optional repeat `:` (eg.: 10:1…255 for repeated write of same value 10 in this example)

`space` Value delimiter. Use a space to separate numbers.

Any combination is fine, no delimiter is required between non-number values: {0x1 0xff 0 10 0b11}

`&` Delay 1uS. (&:1…10000 for multiple delays)

`%` Delay 1mS. (%:1…10000 for multiple delays)

##Configuration options:

**Hardware Info:**

I2C1(Software Bit-Banging): SCL=PB6, SDA=PB7


**Frequency:**

    I2C1 Freq: 1=50KHz, 2=100KHz, 3=400KHz

**Example for I2C1 400KHz:**

`m` **4 3**

1. I2C mode: **4**

1. I2C1 Freq: **3**=400KHz,

##Configuration Example:

**Configuration of I2C1 400KHz:**
```
> m 4 3
I2C1 Speed:3=400KHz
```
**Detailed configuration informations:**
```
i2c1> i
Mode Info: m 4 3
Name=I2C
Settings=I2C1 Speed:3=400KHz
Pins=I2C1 SCL=PB6, SDA=PB7
```

**Example usage I2C1 write/read:**
```
i2c1> [0x01 0xFF 0 1 0x80 0x55 0xAA 0xFF 0x11:4[0x00 r:4]
I2C START
WRITE: 0x01 NACK
WRITE: 0xFF NACK
WRITE: 0x00 NACK
WRITE: 0x01 NACK
WRITE: 0x80 NACK
WRITE: 0x55 NACK
WRITE: 0xAA NACK
WRITE: 0xFF NACK
WRITE: 0x11 NACK 0x11 NACK 0x11 NACK 0x11 NACK
I2C START
WRITE: 0x00 NACK
READ: 0xFF ACK
READ: 0xFF ACK
READ: 0xFF ACK
READ: 0xFF NACK
I2C STOP
```

##Additional informations about I2C

ACK/NACK management is same as BusPirate I2C see chapter ACK/NACK management:
http://dangerousprototypes.com/docs/I2C

For more details on I2Cprotocol see:
http://en.wikipedia.org/wiki/I%C2%B2C

