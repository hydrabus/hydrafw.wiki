# HydraFW Bus LIN (Local Interconnect Network)

This guide is updated towards firmware [release HydraFW v0.9 Beta and later](https://github.com/hydrabus/hydrafw/releases/tag/v0.9-beta)

```
Bus: LIN
Connections: two pins (RX/TX) and ground.
Output types: 3.3volt normal output, or open drain
(pull-up/pull-down resistors integrated in MCU or external).
Pull-up resistors: required for open collector output mode (2K – 10K).
Maximum Voltage: 5.5volts (5volt safe).

```

For hardware shield supported see https://github.com/smillier/HydraLINCAN

## Protocol configuration syntax description:

- `show` Show LIN parameters or `show pins` Show pins used in this mode

- `device` with parameter `1` or `2` to choose LIN device (1 or 2)

- `timeout` sets a global timeout on read operations. Once timed out, an operation will only return bytes read along with an error message.

- `exit` to exit LIN mode

```
Note default value for device 1 or 2: 
For device 1 (LIN1):
> lin device 1
Note: LIN parameters have been reset to default values.
Device: LIN1

For device 2 (LIN2):
> lin device 2
Note: LIN parameters have been reset to default values.
Device: LIN2
```

## Configuration options:

**Hardware Informations:**
```
lin1> show pins
TX: PA9
RX: PA10

lin2> show pins
TX: PA2
RX: PA3
```

### Protocol configuration example:

## Protocol interaction syntax description:

[Bus interaction commands](https://github.com/hydrabus/hydrafw/wiki/Bus-interaction-commands)

`trigger` configures the [trigger mode](https://github.com/hydrabus/hydrafw/wiki/HydraFW-Trigger-guide)

`[` Write a LIN break

### **Protocol interaction example usage LIN1 write:**
```
lin1> 0x01 0x02 ~ r 0x00:4
WRITE: 0x01 0x02 0x53 
READ: 0x80
WRITE: 0x00 0x00 0x00 0x00
```

## Additional informations about LIN

For more details on LIN see
https://en.wikipedia.org/wiki/Local_Interconnect_Network
