**HydraNFC must be plugged on the front side of HydraBus! (PowerOff the HydraBus before to plug HydraNFC)**

This guide is updated towards firmware [release HydraFW v0.6 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.6-beta): **HydraFW (HydraBus) v0.6-beta-0-g897f173 2015-11-29**

#Read UID of an [ISO/IEC_14443](http://en.wikipedia.org/wiki/ISO/IEC_14443) Tag (Only Type A, 4 or 7Bytes UID)
* Using console type `nfc` + **Enter** to enter NFC mode dedicated to HydraNFC.
* Example to read Mifare UID type following commands:
```
NFC> typea
NFC> scan
ATQA: 04 00
UID:  CD 81 5F 76 (BCC 65 ok)
SAK:  08
```
You can also define options for `scan` like `continuous` mode and its `period` (in millisecond) (default period is 1000ms).

To stop a `scan continuous` just press `UBTN`.

#Read UID of an [ISO/IEC 15693](http://en.wikipedia.org/wiki/ISO/IEC_15693) Tag
* Using console type `nfc` + **Enter** to enter NFC mode dedicated to HydraNFC.
* Example to read Vicinity UID type following commands:
```
NFC> vicinity
NFC> scan
UID: 0x00 0x00 0x6A 0x15 0x3A 0x18 0x00 0x00 0x07 0xE0
```
You can also define options for `scan` like `continuous` mode and its `period` (in millisecond) (default period is 1000ms).

To stop a `scan continuous` just press `UBTN`.

#Emul ISO 14443A Tag UID (Alpha version WIP)
* Using console type `nfc` + **Enter** to enter NFC mode dedicated to HydraNFC.
* Example to emulate ISO 14443A tag UID type following commands:
```
NFC> emul-3a
NFC Tag Emulation UID SDD started
Press user button(UBTN) to stop.
```
Launch an other shell with a NFC dongle reader like SCM Micro / SCL3711-NFC&RW:
* nfc-anticol.exe used in this example is a tool part of [libnfc 1.7.1](https://github.com/nfc-tools/libnfc/releases/tag/libnfc-1.7.1)
* HydraNFC Antenna is on top of SCM Micro / SCL3711-NFC reader

```
nfc-anticol.exe -t
NFC reader: SCM Micro / SCL3711-NFC&RW opened

Sent bits:     26 (7 bits)
Response after 1176 cycles
Received bits: 04  00
Sent bits:     93  20
Response after 1176 cycles
Received bits: cd  81  5f  76  65
Sent bits:     93  70  cd  81  5f  76  65  d1  86
Response after 1176 cycles
Received bits: 20  fc  70
Sent bits:     e0  50  bc  a5
Received bits:
Sent bits:     50  00  57  cd
Received bits:

Found tag with
 UID: cd815f76
ATQA: 0004
 SAK: 20
```

#Emul Mifare Tag UID (Alpha version WIP)
* Using console type `nfc` + **Enter** to enter NFC mode dedicated to HydraNFC.
* Example to emulate Mifare One tag UID type following commands:
```
NFC> emul-mifare
NFC Emulation Mifare One UID started
Press user button(UBTN) to stop.
```
Launch an other shell with a NFC dongle reader like SCM Micro / SCL3711-NFC&RW:
* nfc-anticol.exe used in this example is a tool part of [libnfc 1.7.1](https://github.com/nfc-tools/libnfc/releases/tag/libnfc-1.7.1)
* HydraNFC Antenna is on top of SCM Micro / SCL3711-NFC reader

```
>nfc-anticol.exe -t
NFC reader: SCM Micro / SCL3711-NFC&RW opened

Sent bits:     26 (7 bits)
Response after 1160 cycles
Received bits: 04  00
Sent bits:     93  20
Response after 1156 cycles
Received bits: cd  81  5f  76  65
Sent bits:     93  70  cd  81  5f  76  65  d1  86
Response after 1152 cycles
Received bits: 08  b6  dd
Sent bits:     50  00  57  cd
Received bits:

Found tag with
 UID: cd815f76
ATQA: 0004
 SAK: 08
```
Note: Timing can be adjusted to be compliant as expected **Response after** shall be 1172 cycles.

#Unique NFC sniffer design

HydraNFC firmware called HydraFW (requires HydraBus) can sniff ISO14443A PICC and PCD both sides in real-time without any loss (with an ultra optimized synchronization, LUT and asm optimization and of course with the help of TI TRF7970A special raw mode with data sampled @3.39MHz using SPI slave with DMA circular buffer).

The whole process take less than 1µs with code execution from flash memory (checked with oscilloscope worst case):

1. NFC RX stream synchronization (by counting leading zero or reverse using ASM trick CLZ)
1. Downsampling by 4 + filtering of raw data
 * 32bits IN (@3.39MHz) => 8bits OUT (848KHz)
1. Detection of protocol
 * Miller Modified [PCD](http://en.wikipedia.org/wiki/ISO/IEC_14443#Types) (Card Reader)
 * Manchester [PICC](http://en.wikipedia.org/wiki/ISO/IEC_14443#Types) (Tag)
1. Conversion of final decoded data
 * Choose the corresponding Look-Up Table for PICC or PCD
 * 8bits IN (848KHz) => 1bit OUT (106KHz) in ASCII hex stored in SRAM with same syntax as proxmark.
* The NFC sniffer can be programmed also to decode and reply in real-time.

So there is room to decode/encode any protocol at up to 1MHz (when NFC is limited to 848KHz).

Advantage is also GPIO of STM32F4 can exceed 80MHz, so it is also possible to encode anything at 13.56MHz (limited by NFC) and define/create custom NFC encoder/decoder.

#Launch NFC sniffer from console
* Using console type `nfc sniff` + **Enter** (or pressing & releasing HydraNFC `K3 button` to start the sniffer, sniff ISO14443A)
* Stop the sniffer by pressing & releasing HydraNFC `K4 button` 
  * All sniffed data are displayed in console
  * If a MicroSD is present, it will automatically save the trace in a txt file when sniffer is stopped (K4 is pressed & released).

#Autonomous/stand-alone sniffer mode
1) The hardware:
- 1 [HydraBus](http://hydrabus.com/hydrabus-1-0-specifications)
- 1 [HydraNFC (with NFC Antenna included)](http://hydrabus.com/hydranfc-1-0-specifications)
- 1 MicroSD card (formatted FAT16 or FAT32 up to 32GB)
  - Can be formatted using HydraBus and command `sd erase` or using Linux/Windows..
- 1 Power Bank connected on HydraBus Micro USB1 or 2 to power hydrabus+hydranfc boards.

2) Flash official hydrafw firmware 0.4 Beta 55 or more (see https://github.com/bvernoux/hydrafw/releases)

3) Start/Stop the Sniffer:
   * Power the board
   * Start NFC sniffer by pressing & releasing HydraNFC `K3 button`
   * Place the HydraNFC Antenna between the TAG & the Reader.
     * Depending on Tag/Reader, the HydraNFC Antenna shall be not to close to the Tag/Reader and you can add a [Corrugated fiberboard](https://en.wikipedia.org/wiki/Corrugated_fiberboard) between Tag/Reader & HydraNFC Antenna.
   * When you have sniffed enough data stop it by pressing & releasing HydraNFC `K4 button` (it save data in microSD and green LED blink quickly if all is ok).

4) Read/Analyze sniffed data:
   * With PC microSD reader:
     * Power Off the board extract the microSD and read it with your computer/tablet...
   * With HydraBus:
     * Connect HydraBus to PC and start VT100 Terminal(like putty) using USB Serial COM and use [sd commands](https://github.com/bvernoux/hydrafw/wiki/HydraFW-commands#sd-card-commands) (sd ls, sd cat myfile.txt ...)

   * Files are created in root of the microsd and are text files with similar format as proxmark (except there's no ! for parity) (saved in a txt file with an incremented number each time)
