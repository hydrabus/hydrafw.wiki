I recommend Putty for terminal to be used with HydraBus hydrafw connected with USB1 or 2
When connected type h for help and use TAB key for completion,
you can also use arrow up or down for history.
mount, umount, ls, cat & erase work only when a micro SD card is inserted in HydraBus.

For microSD read performance test results (command sd_rperfo) see:
https://github.com/bvernoux/hydrafw/wiki/HydraBus-microSD-read-perfomance

Those commands are updated towards firmware [release HydraFW v0.4 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.4-beta): **HydraFW (HydraBus) v0.4-beta 86abbd5 2014-12-19** 

##HydraFW (HydraBus/HydraNFC) supported commands:
###1) Commands:
    > help
    help           Available commands
    history        Command history
    clear          Clear screen
    show           Show information
    sd             SD card management
    adc            Read analog values
    gpio           Get or set GPIO pins
    spi            SPI mode
    i2c            I2C mode
    uart           UART mode
    nfc            NFC mode
    debug          Debug mode

###1-1) SD Card commands:
    > help sd
    SD card management
    mount          Mount SD card
    umount         Unmount SD card
    erase          Erase and reformat SD card
    cd             Change SD card directory
    pwd            Show current SD card directory
    ls             List files on SD card
    test-perf      Test SD card performance
    cat            Display (ASCII) file on SD card
    hd             Hexdump file on SD card
    rm             Remove file or directory
    mkdir          Create new directory

###2) Additional commands for HydraBus+HydraNFC:
    > help nfc
    NFC mode
    mifare         MIFARE (ISO14443A)
    vicinity       Vicinity (ISO/IEC 15693)

###3) HydraBus only main commands:
    > help
    adc            Read analog values
    gpio           Get or set GPIO pins
    spi            SPI mode
    i2c            I2C mode
    uart           UART mode
    nfc            NFC mode
    debug          Debug mode

####3-1) ADC commands:
    > help adc
    Read analog values
    adc1           ADC1 (PA1)
    tempsensor     Temperature sensor
    vrefint        Internal reference voltage
    vbat           VBAT voltage
    samples        Number of samples
    period         Delay between samples (msec)
    continuous     Read continuously

####3-2) GPIO commands:
    > help gpio
    Get or set GPIO pins
    <string>       One or more GPIO pins (PA0-15, PB0-11, PC0-15, PA* ...)
    mode           Configure as input, output or open drain
    pull           GPIO pull up, down or floating
    period         Delay between reads, in milliseconds
    continuous     Read continuously
    on             Set GPIO pin
    off            Clear GPIO pin
    read           Read GPIO values

####3-3) Protocol SPI commands:
    > help spi
    SPI mode
    device         SPI device (1 or 2)
    pull           GPIO pull
    mode           Master or slave mode
    frequency      Read/write frequency
    polarity       Clock polarity (0 or 1)
    phase          Clock phase (0 or 1)
    msb-first      Send/receive MSB first
    lsb-first      Send/receive LSB first

####3-3-1) Mode SPI options supported:
See Wiki: https://github.com/bvernoux/hydrafw/wiki/HydraFW-SPI-guide

####3-4) Protocol I2C commands:
    > help i2c
    I2C mode
    pull           GPIO pull
    frequency      Read/write frequency

####3-4-1) Mode I2C options supported:

See Wiki: https://github.com/bvernoux/hydrafw/wiki/HydraFW-I2C-guide

####3-5) Protocol UART commands:
    > help uart
    UART mode
    device         UART device (1 or 2)
    speed          Bitrate
    parity         Parity (none/even/odd)
    stop-bits      Stop bits (1 or 2)

####3-5-1) Mode UART options supported:

See Wiki: https://github.com/bvernoux/hydrafw/wiki/HydraFW-UART-guide

####3-6) Protocol Interaction (SPI/I2C/UART)
`[` Start (for I2C/SPI)

`]` Stop (for I2C/SPI)

`:` Repeat (e.g. `r:10`)

`&` DELAY us (support optional repeat `:`)

`%` DELAY ms (support optional repeat `:`)

`123` `0x12` `0b110`  Send 8bits val (support optional repeat `:`)

`r` Read (support optional repeat `:`)

```
Note:
1) All commands shall be separated by a space.
2) During a blocking read or write which wait for data(for example Slave mode),
   you can abort the wait by pressing HydraBus UBTN, 
   else you can also wait timeout which is about 10s.
```