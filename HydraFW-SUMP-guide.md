# HydraFW SUMP support

```
Logic Analyzer
SUMP protocol
Up to 16 channels (PC0 -> PC15)
Sampling rate up to 2MHz
Maximum Voltage: 5.5volts (5volt safe).
One trigger stage on any channel
```

This guide is updated towards firmware [release HydraFW v0.6 Beta](https://github.com/bvernoux/hydrafw/releases/tag/v0.6-beta): **HydraFW (HydraBus) v0.6-beta-0-g897f173 2015-11-29**

## Protocol configuration syntax description:

Since this is a binary-only mode, no configuration can be made in the console.

## Usage example OLS client
- Download [OLS client](https://lxtreme.nl/projects/ols/) and copy [ols.profile-hydrabus.cfg](https://github.com/bvernoux/hydrafw/blob/master/ols.profile-hydrabus.cfg) in the `plugins/` directory.
- Using `screen`, connect to HydraFW console and enter SUMP mode : 
    ```
    > sump 
    Interrupt by pressing user button.
    
    ```
- Leave screen (ctrl+a, K) and run OLS
- Open the `Capture` menu, and select `Begin capture`
- Enter the Hydrabus serial port, and click `Show device metadata`. Device type should be automatically set to _Hydrabus_
- Click `Capture`

To return to the command line (exit SUMP), just press UBTN

## Usage example sigrok / Pulseview
- Download [sigrok-cli or PulseView](http://sigrok.org/wiki/Downloads)
- Using `screen`, connect to HydraFW console and enter SUMP mode : 
    ```
    > sump 
    Interrupt by pressing user button.
    
    ```
- Leave screen (ctrl+a, K) and run PulseView
- Choose Driver O`penbench Logic Sniffer (ols)` and select the `Serial Port` COM of HydraBus
- Click on `Scan for Device`
  - `HydraBus with 16 channels` shall appear click on OK
- Click `Run`

To return to the command line (exit SUMP), just press UBTN

## Additional information

For information about the SUMP protocol : 
http://www.sump.org/projects/analyzer/protocol/

HydraFW supports extended SUMP from DP : 
http://dangerousprototypes.com/docs/The_Logic_Sniffer's_extended_SUMP_protocol

Sampling speed has been increased to 2MHz [see here](https://github.com/bvernoux/hydrafw/commit/9f92fa0a8ead972b43819732969f1f4909efaad0)