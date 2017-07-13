# HydraFW Bus CAN (Controller Area Network)

```
Bus: CAN
Connections: two pins (RX/TX) and ground.
Output types: 3.3volt normal output, or open drain
(pull-up/pull-down resistors integrated in MCU or external).
Pull-up resistors: required for open collector output mode (2K – 10K).
Maximum Voltage: 5.5volts (5volt safe).
```

This guide is updated towards firmware [release HydraFW v0.7 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.7-beta): **HydraFW (HydraBus) v0.7-beta-0-gc5567bd 2016-04-16**

For hardware shield supported see https://github.com/smillier/HydraLINCAN

## Protocol configuration syntax description:

- `show` Show CAN parameters or `show pins` Show pins used in this mode

- `device` with parameter `1` or `2` to choose CAN device (1 or 2)

- `speed` with integer bitrate value (support `k`, `m` suffix or no suffix)
    - speed up to 2Mb/s

- `id` with value specifies the frame identifier to be set

- `exit` to exit CAN mode

```
Note default value for device 1 or 2: 
For device 1 (CAN1):
> can device 1
Device: CAN1
Speed: 500000 bps


For device 2 (CAN2):
> can device 2
Device: CAN2
Speed: 500000 bps
```

## Configuration options:

**Hardware Informations:**
```
can1> show pins 
TX: PB9
RX: PB8

can2> show pins 
TX: PB13
RX: PB12
```

## Protocol interaction syntax description:
For writing, all data is split by 8 bytes (max frame data size). 
for example, writing ten bytes will resuilt in sending a frame with the first eight bytes and a second with the last two bytes.

`r` or `read` Read one packet. (r:1…255 for bulk reads)

`w` or `write` Followed by values to write byte(s). (w:1…255 for bulk writes)

`0` Write this Octal value. Format is prefixed by a 0 (values from 000 to 077)

`0b` Write this binary value. Format is 0b00000000 for a byte, but partial bytes are also fine: 0b1001.

`0x` Write this HEX value. Format is 0x01. Partial bytes are fine: 0xA. A-F can be lower-case or capital letters.

`0-255` Write this decimal value. Any number not preceded by 0x, or 0b is interpreted as a decimal value.

`"` Write an ASCII-encoded string

Write support optional repeat `:` (eg.: 10:1…255 for repeated write of same value 10 in this example)

`space` Value delimiter.
Use a space to separate numbers/commands.
Any combination is fine, delimiter is required between each number/command, Example: `0x1 0xff 0 10 0b11 077`

`&` Delay 1uS. (&:1…1000000 for multiple delays)

`%` Delay 1mS. (%:1…1000000 for multiple delays)

`~` Write a random byte. (~:10 repeats the same random byte 10 times) 

### **Protocol interaction example usage CAN1 write:**
```
TBD
```

## Additional informations about CAN bus

To be used with a real CAN bus, a CAN transceiver mus be used. See HydraOBD shield : 
https://github.com/smillier/HydraOBD

For more details on CAN bus see:
https://en.wikipedia.org/wiki/CAN_bus