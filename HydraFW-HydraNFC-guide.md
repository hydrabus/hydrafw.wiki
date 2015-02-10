**HydraNFC must be plugged on the front side of HydraBus! (PowerOff the HydraBus before to plug HydraNFC)**

This guide is updated towards firmware release [HydraFW_v0.4-beta-56-g09d47ac](https://github.com/bvernoux/hydrafw/releases/tag/v0.4-beta)

###Launch NFC sniffer from console
* Using console type `nfc sniff` + Enter (or pressing & releasing HydraNFC `K3 button` to start the sniffer, sniff ISO14443A)
* Stop the sniffer by pressing & releasing HydraNFC `K4 button` 
  * All sniffed data are displayed in console
  * If a MicroSD is present, it will automatically save the trace in a txt file when sniffer is stopped (K4 is pressed & released).

###Autonomous/stand-alone sniffer mode
1) The hardware:
- 1 [HydraBus](http://hydrabus.com/hydrabus-1-0-specifications)
- 1 [HydraNFC (with NFC Antenna included)](http://hydrabus.com/hydranfc-1-0-specifications)
- 1 MicroSd (formatted FAT16 or FAT32 up to 32GB)
- 1 Power Bank connected on HydraBus Micro USB1 or 2 to power hydrabus+hydranfc boards.

2) Flash official hydrafw firmware 0.4 Beta 55 or more (see https://github.com/bvernoux/hydrafw/releases)

3) Start/Stop the Sniffer:
   * Power the board
   * Start NFC sniffer by pressing & releasing HydraNFC `K3 button`
   * Place the HydraNFC Antenna between the TAG & the Reader.
   * When you have sniffed enough data stop it by pressing & releasing HydraNFC `K4 button` (it save data in microSD and green LED blink quickly if all is ok).

4) Read/Analyze sniffed data:
   * Power Off the board extract the microSD and read it with your computer/tablet...
   * Files are created in root of the microsd and are text files with similar format as proxmark (except there's no ! for parity) (saved in a txt file with an incremented number each time)
