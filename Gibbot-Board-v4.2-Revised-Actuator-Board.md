The v4.2 Board is designed to fix the issues with the v3 Board. The primary issue this board addresses is the presence of voltage spikes in the ground plane. A detailed description of these spikes and attempts to fix them are outlined on the [Voltage Spikes Page](https://github.com/nxrlab/gibbot/wiki/Voltage-Issue). The board also addresses smaller errors that were present in the v3 board detailed in the [Schematic/Library Changes Section of the v4 page](https://github.com/nxrlab/gibbot/wiki/Gibbot-Board-v4#wiki-schematiclibrary-changes).

Each aspect of the design is documented below. Descriptions of design features that are adapted from previous versions are included in their entirety. In many cases these descriptions are included in the page documenting the previous versions. Links to these descriptions are included. 

##Connectors##
A major issue with the v3 board was the amount of time it took to assemble the [1.0mm pitch JST SH crimp housings](http://www.jst-mfg.com/product/detail_e.php?series=231). To fix that problem the 1.0mm pitch SH was replaced with the larger [2.0mm pitch PH crimp connector](http://www.jst-mfg.com/product/detail_e.php?series=199) in areas where space was not an issue. For the plug connecting the hall effect sensor from the motor to the board we still used the 1.0mm pitch SH shrouded header because the ribbon cable has a 1.0mm pitch. The [1.0mm pitch SR insulation displacement connector](http://www.jst-mfg.com/product/detail_e.php?series=244) will be used to reduce the assembly time.

##IR LEDs##
The vision system is able to track the robot using [850 nm IR LEDs](http://www.naturalpoint.com/optitrack/static/documents/850%20nm%20IR%20LED%20Data%20Sheet.pdf) purchased from Optitrack, the maker of the vision system camera. There are three clusters of LEDs mounted on the cover plate of the Gibbot: a cluster of 3 LEDs at the top magnet, 1 LED at the motor and a cluster of 2 LEDS at the bottom magnet. In order to reduce wiring the LEDs are wired in series. The resistors needed for each LED connection are calculated below.

 | Typical | Maximum
---|---|---
Vf | 1.6V | 1.45V
If | 100mA | 50mA

{| border="1" cellpadding="20" cellspacing="0"
|+ align="bottom" style="color:#e76700;" |''Food complements''
|-
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream 
|}

XBee LEDs were added based on the [UARTSBee from SeeedStudios](http://www.seeedstudio.com/wiki/UartSBee_V4)

