The v2 board was designed in eagle and was intended as a proof of concept of the BLDC Driver circuit based around the [HIP4086 Gate Driver chip](http://www.intersil.com/content/dam/Intersil/documents/fn42/fn4220.pdf). The board scaled back significantly in functionality from the [Gibbot v1 board](https://github.com/nxrlab/gibbot/wiki/Gibbot-Board-v1).   

* A dsPIC33FJ12MC202 was used as the microprocessor. This chip was used because a breadboard version of the HIP4086 driven MOSFET H-bridge had been constructed using a [breakout board for the dsPIC33FJ12MC201](http://hades.mech.northwestern.edu/index.php/NU32:_Using_the_dsPIC33FJ12MC201_QEI_to_SPI_board) that was stocked in the mechatronics lab. 
* The board used the [HIP4086 Gate Driver chip](http://www.intersil.com/content/dam/Intersil/documents/fn42/fn4220.pdf) to drive a 3 phase h-bridge of [IRLR024 MOSFETs](http://www.vishay.com/docs/91322/91322.pdf). The HIP4086 was set up with 0.02 uF boot strap capacitors (because there were no 0.02 uF capacitors stocked two 0.01 uF were stacked in parallel), [1N4148  0.3A fast switching diodes] (http://www.vishay.com/docs/81857/1n4148.pdf) and 0 ohm bootstrap resistors. Two [1N4148  0.3A fast switching diodes] (http://www.vishay.com/docs/81857/1n4148.pdf) were also used in series as a clamping diodes on each of the high side source legs. A 10k resistor was used between RDEL and VDD for 1us of deadtime. 
+ [ACS716 Current Sensors](http://www.allegromicro.com/~/media/Files/Datasheets/ACS716-Datasheet.ashx) on each of the 3 BLDC output legs  
* An xbee was connected to the dsPIC for wireless UART communication.
* Zener diode circuits were used to step down from 48V to 12V and from 12V to 5V. A [TLV1117 Linear Rectifier](http://www.ti.com/lit/ds/slvs561k/slvs561k.pdf) was used to step down from 5V to 3.3V. 48V, 12V and 5V power supplies were also supplied externally through screw terminal inputs.

## Issues ##

* Zener Diode voltage stepdown - The stepdown circuits produced too much heat even with no current. As the diodes heated up the output voltage increased beyond the values required by the various components. The zener diode circuits were removed and power was instead supplied externally through the screw terminals.

* XBee communication issues - The XBees would not communicate consistently without dropping bytes occasionally. This issue was fixed by directly wiring the FTDI cable to the RX and TX pins of the dsPIC. 

* ADC Signal noise - The signal on the ADC pin oscillated by about 0.2V which made the readings from the current sensing chips useless. Adding a 10uF capacitor between the 3.3V and GND pins of the dsPIC eliminated this noise. 

* Incorrect current sense chips - The version of the [ACS716 Current Sensors](http://www.allegromicro.com/~/media/Files/Datasheets/ACS716-Datasheet.ashx) purchased for the board was the X12CB which has a sensitivity of 37mV/A and a maximum range of +/- 37.5 A. A better version for the range we expect to be testing is the X6BB which has a sensitivity of 100mV/a and a maximum range of +/-14 amps.

* Negative values on high side MOSFET source pin - The back EMF of the BLDC motor drove the signal on the high side MOSFET source pin in spite of the clamping diodes. This might be because of the low current handling ability of the clamping diodes. 

## Next Steps ##
The Gibbot v3 board