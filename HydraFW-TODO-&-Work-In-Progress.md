Done to push in git repo(bvernoux):
- Refactoring of command "engine" with following compatible BusPirate commands:
MODE_INFO=i, MODE_START=[, MODE_STOP=], MODE_STARTR={, MODE_STOPTR=}, MODE_READ=r, MODE_CLK_HI=/, MODE_CLK_LO=\, MODE_CLK_TK=^, MODE_DAT_HI=-, MODE_DAT_LO=_, MODE_DAT_RD=., MODE_BIT_RD=!
- Rewrite of SD command "ls" adding files & dir attribute and working like a real ls command.
- New SD commands: "cd", "pwd", "sd_rperfo"(to test sd performance)
- New Bus mode configuration and management: Hiz
- Removed command ch_test to free lot of memory.

Work In Progress(bvernoux):
- Refactoring of command "engine" with following compatible BusPirate commands:
MODE_INFO=i, MODE_START=[, MODE_STOP=], MODE_STARTR={, MODE_STOPTR=}, MODE_READ=r, MODE_CLK_HI=/, MODE_CLK_LO=\, MODE_CLK_TK=^, MODE_DAT_HI=-, MODE_DAT_LO=_, MODE_DAT_RD=., MODE_BIT_RD=!
- New Bus mode configuration and management:
SPI
I2C
UART
- "Smart" completion depending on command when TAB is pressed to simplify/speedup commands

TODO:
- Add Bus mode= 1-Wire, 2-Wire ... other TBD.
