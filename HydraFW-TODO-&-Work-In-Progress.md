# Done to push in git repo(bvernoux):
- Refactoring of command "engine"
- HydraBus only:
  - Add compatible BusPirate commands:
  MODE_INFO=i, MODE_START=[, MODE_STOP=], MODE_STARTR={, MODE_STOPTR=}, MODE_READ=r, MODE_CLK_HI=/, MODE_CLK_LO=\, MODE_CLK_TK=^, MODE_DAT_HI=-, MODE_DAT_LO=_, MODE_DAT_RD=., MODE_BIT_RD=!
  - New Bus mode configuration and management: Hiz
- Removed command ch_test to free lot of memory
- SD commands:
  - Rewrite of command "ls" adding files & dir attribute and working like a real ls command.
  - New commands: "cd", "pwd", "sd_rperfo"(to test sd performance)

# Work In Progress(bvernoux):
- HydraBus only
  - Add compatible BusPirate commands:
  MODE_INFO=i, MODE_START=[, MODE_STOP=], MODE_STARTR={, MODE_STOPTR=}, MODE_READ=r, MODE_CLK_HI=/, MODE_CLK_LO=\, MODE_CLK_TK=^, MODE_DAT_HI=-, MODE_DAT_LO=_, MODE_DAT_RD=., MODE_BIT_RD=!
- New Bus mode configuration and management:
  - SPI Parameters: SPI DevNum, Mode=Slave/Master, Baudrate, Polarity/Phase, NbBits, FirstBit=LSB/MSB
  - I2C Parameters: I2C DevNum, Mode=Slave/Master, Baudrate, Address
  - UART Parameters: UART DevNum, Baudrate ...
- "Smart" completion depending on command when TAB is pressed to simplify/speedup commands usage

# Work In Progress(Bert):
- hd command, hexdump files from SD.

# TODO:
- Cleanup whole source code using linux coding style.
- SD commands:
  - New commands: "rm", "mkdir"
- Add Bus mode= 1-Wire, 2-Wire ... other TBD.
