I recommend Putty for terminal to be used with HydraBus hydrafw connected with USB1 or 2
When connected type h for help and use TAB key for completion,
you can also use arrow up or down for history.
mount, umount, ls, cat & erase work only when a micro SD card is inserted in HydraBus.

For microSD read performance test results (command sd_rperfo) see:
https://github.com/bvernoux/hydrafw/wiki/HydraBus-microSD-read-perfomance

##HydraFW v0.1-beta-21-gf7f60f8 supported commands:
###HydraBus only:

    ? or h         - Help
    clear          - clear screen
    info           - info on FW & HW

    ch_mem         - memory info
    ch_threads     - threads

    mount          - mount sd
    umount         - unmount sd
    cd <dir>       - change directory in sd
    pwd            - show current directory path in sd
    ls [opt dir]   - list files in sd
    cat <filename> - display sd file (ASCII)
    hd <filename>  - display sd file (HEX)
    sd_rperfo      - sd read performance test
    erase          - erase sd

Those commands are very basic and more will come later to read/write on I2C, SPI, UART...

###Additional commands for HydraBus+HydraNFC:

    nfc_mifare     - NFC read Mifare/ISO14443A UID
    nfc_vicinity   - NFC read Vicinity UID
    nfc_dump       - NFC dump registers
    nfc_sniff      - NFC start sniffer ISO14443A
    nfc_sniff can be started by K3 and stopped by K4 buttons
