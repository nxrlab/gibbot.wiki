The Gibbot Board v3 will attempt to fix the issues in the v2 board and add additional functionality. The board will be created with separate modular components so that if a design fails the rest of the board can still be used. 
* Use the layout from the [HIP4086 3-phase BLDC Motor Drive Demonstration 
Board](http://www.intersil.com/content/dam/Intersil/documents/an18/an1829.pdf) for the MOSFET H-bridge circuit. 
* Use only one current sensor to measure the overall current consumption instead of a sensor to measure the current on each of the three legs of the BLDC motor circuit.
* Use the dsPIC33EP512MC806 for more pins and functionality. 
* Include a 0.1uF decoupling capacitor between each of the 3.3V and GND pins on the dsPIC as well as a 10uF ceramic through hole decoupling capacitor on at least one pair of pins.
* Use the 
* Connect the XBee to the dsPIC with CTS and RTS hardware flow control pins. 
* Include holes for 4-40 stand of screws.

