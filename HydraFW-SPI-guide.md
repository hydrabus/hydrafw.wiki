#HydraFW Bus SPI (Serial Peripheral Interface)

```
Connections: four pins (MOSI/MISO/CLOCK/CS) and ground.
Output type: 3.3volt normal, or open drain
(pull-up/pull-down resistors integrated in MCU or external).
Pull-up resistors: required for open drain output mode (2K – 10K).
Maximum voltage: 5.5volts (5volt safe).

Output type - open drain/open collector (high=Hi-Z, low=ground),
 normal (high=3.3volts, low=ground).
Use open drain/open collector output types with pull-up resistors
for multi-voltage interfacing.
```

This guide is updated towards firmware [release HydraFW v0.3 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.3-beta): **HydraFW (HydraBus/HydraNFC) v0.3-beta a1c311e 2014-10-31** 

##Protocol Interaction, syntax description:

`[` Chip select (CS) active (low).

`]` CS disable (high).

`{` CS active (low), show the SPI read byte after every write.

`}` CS disable (high).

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

SPI1: CS=PA15, SCK=PB3, MISO=PB4, MOSI=PB5

SPI2: CS=PC1(SW), SCK=PB10, MISO=PC2, MOSI=PC3

**Device number:**

    1=SPI1, 2=SPI2

**Mode:**

    1=Slave, 2=Master

**Frequency depending on device number:**

    SPI1 Freq:
        1=0.32MHz, 2=0.65MHz, 3=1.31MHz, 4=2.62MHz,
        5=5.25MHz, 6=10.5MHz, 7=21MHz, 8=42MHz
    SPI2 Freq:
        1=0.16MHz, 2=0.32MHz, 3=0.65MHz, 4=1.31MHz
        5=2.62MHz, 6=5.25MHz, 7=10.5MHz, 8=21MHz

**Clock Polarity(POL)/Phase(PHA):**

    1=POL0/PHA0, 2=POL0/PHA1, 3=POL1/PHA0, 4=POL1/PHA1

**LSB/MSB Transmitted First:**

    1=MSB Tx first, 2=LSB Tx first

**Example for SPI1:**

`m` **2 1 2 8 4 1**

1. SPI mode: **2**

1. SPI device number: **1**=SPI1,

1. SPI Mode: **2**=Master,

1. SPI1 Freq: **8**=42MHz,

1. SPI Clock Polarity(POL)/Phase(PHA): **4**=POL1/PHA1,

1. SPI LSB/MSB Transmitted First: **1**=MSB Tx first

##Configuration Example:

**Configuration of SPI1 650KHz:**
```
> m 2 1 2 2 1 1
SPI1
Mode:2=Master, Speed:2=0.65MHz
Clock Polarity(POL)/Phase(PHA):1=POL0/PHA0, Bit LSB/MSB:1=MSB Tx first
```
**Detailed configuration informations:**
```
spi1> i
Mode Info: m 2 1 2 2 1 1
Name=SPI
Settings=SPI1
Mode:2=Master, Speed:2=0.65MHz
Clock Polarity(POL)/Phase(PHA):1=POL0/PHA0, Bit LSB/MSB:1=MSB Tx first
Pins=SPI1 CS=PA15, SCK=PB3, MISO=PB4, MOSI=PB5
```

**Example usage SPI1 write/read:**
```
spi1> [0xFFr][0r][1r][0x80r][0x55r0xAAr0xFFr0x11:4r:4]
/CS ENABLED
WRITE: 0xFF
READ: 0x00
/CS DISABLED
/CS ENABLED
WRITE: 0x00
READ: 0x00
/CS DISABLED
/CS ENABLED
WRITE: 0x01
READ: 0x00
/CS DISABLED
/CS ENABLED
WRITE: 0x80
READ: 0x00
/CS DISABLED
/CS ENABLED
WRITE: 0x55
READ: 0x00
WRITE: 0xAA
READ: 0x00
WRITE: 0xFF
READ: 0x00
WRITE: 0x11 0x11 0x11 0x11
READ: 0x00 0x00 0x00 0x00
/CS DISABLED
```

##Additional informations about SPI

For more details on SPI protocol see:
http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus
