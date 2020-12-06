# HydraFW MMC/eMMC

```
Bus: 1-bit data width
Connections: 14 pins
Output types: 3.3volt pullup
```

This guide is updated towards Development firmware

## Protocol configuration syntax description:

- `show` Show mmc parameters or `show pins` Show pins used in this mode

- `exit` to exit flash mode

### Configuration options:

**Hardware Informations:**

```
mmc1> show pins 
CLK: PC12
CMD: PD2
D0: PC8
```

## Protocol interaction syntax description:

`id` Displays the CID and CSD registers.

### **Protocol interaction example**
```
mmc1> id
CID : 0x1501004d 0x42473846 0x410aee0e 0xc42d2ea8
CSD : 0xd0270132 0x0f5903ff 0xf6dbffef 0x8a404066
Number of blocks: 2097152
Number of logical blocks: 2097152
```
