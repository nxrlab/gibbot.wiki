## PCB Design Rules
We will be using [KiCad](http://www.kicad-pcb.org/display/KICAD/KiCad+EDA+Software+Suite) for laying out PCBs.

Rules:
* Include all pins of each IC in the schematic
* If there are a large amount of pins, make multiple parts of the component. This is done by changing the "Number of Units" property in the Component Library Editor
* Group pins together by functionality in the schematic
* Do not use only labels for connecting pins together. Labels should be used to clarify the connection, or to provide a connection to a hierarchical page.
* When using hierarchical pages, group components by functionality
* Decouple all power pins of each component, and each connector, with a 0.1uF capacitor
* BSC is short for "Basic Spacing between Centers" and indicates that there are no tolerances. If the units are in mm and a dimension is given as 7.00 BSC it just simply means it is 7 mm, with no tolerances.


## Project Specs
A battery charger capable of charging 16-cell battery pack.  More info. to come later.

Sensors should detect
* maximum angular velocity of 9.3 rad/s
* 25 Amps max through the motor (the chip we currently have has a pin-compatible 25 A version.)
* 1/4 degree resolution of rotary sensors
* speeds of 200 rpm coming out of/going into encoders/decoders
* 4g max accelerations

For encoders we will be using the 1800 CPR [E3 encoder](http://www.usdigital.com/products/e3) from US Digital for the magnets and [EC60 flat](http://www.maxonmotorusa.com/medias/sys_master/8800989970462/12_198_EN.pdf) from Maxon Motor.

The batteries are the [Tenergy LiFePO4 18650 3.2V 1100mAh Power Cell (Max: 25A)](http://www.all-battery.com/datasheet/30072-0_datasheet.pdf) cell batteries, but our design should accommodate a variety of 18650 cells with different capacities and discharge/charge rates.  The ideal cell battery is the [A123](http://www.batteryspace.com/A123-System-Nanophosphate-LiFePO4-18650-Rechargeable-Cell-3.2V-1100mAh.aspx) 18650 cell, but they are not easy to come by.

## BLDC Motor
* The first 3 pages of this [app note](http://ww1.microchip.com/downloads/en/AppNotes/00857B.pdf) is helpful.  
* More useful information can be found at the Microchip [BLDC page](http://www.microchip.com/pagehandler/en-us/technology/motorcontrol/motortypes/bldc.html).
* BLDC sample code is in the [repo](https://github.com/nxrlab/gibbot/tree/master/PCB/BLDC).  It's called bldc.c.
* Motor modeling and control can be found on the [NU Mechatronics wiki](http://hades.mech.northwestern.edu/index.php/Setup,_Use,_and_Modeling_of_Harmonic_Drive_Motors_with_Junus_Amps).  The motor might be different, but the concepts are the same.

## Main PCB
### Chips (1 A budget, values are taken from datasheet; a few are typical values.)
* Accel x2 (450 uA x2)
* Gyro x2 (7 mA x2)
* Magnets x2 (230 mA x2)
* H-bridge x3
* Current sensor x3 (11 mA x3)
* BM (15 mA x3)
* BC (450 uA x1)
* Xbee (50 mA x1)
* Encoders x3 (450 uA x3)
* Status LEDs x4

### Pin count:
* SPI - 3 pins + 8 CS (DIO)
* DIO - 16
* AI - 3
* UART - 2 pins
* PWM - 4 pins

**36 total pins + 10 additional = 46**

### Miscellaneous
* Replace PIC32 with dsPIC30F4011 
* Want to use the BM thermistors for the motor, make sure that the battery's wont shut down if it gets too hot.

## Battery Pack
### Charging
The [input power supply](http://www.digikey.com/product-detail/en/SWS600L-60/285-1792-ND/1918803) from the wall is capable of outputting 600 W.  This simplifies  the design of the [LTC4000](http://cds.linear.com/docs/en/datasheet/4000fa.pdf) battery charger.
* Connect VM to BIAS and /RST pin to GND, **do not use** RVM1 or RVM2 or list as DNI  => Disables voltage monitoring; we can't shutoff the power supply so the functionality is useless.
* Allow for cap between IIMON and GND, IBMON and GND (values TBD)
* IL and CL leave open, **do not use** RIL, RCL or list as DNI => max input and charge currents limited by RCS and RIS
* ENC connect to PIC DIO pin
* At CX pin, in parallel to GND, connect RCX = 1 kOhm, CCX = 1 uF => stop charging when charge current < 20 mA
* Connect TMR to BIAS => disable dead battery and termination charge timers, use current termination as determined by CX pin
* Add cap between BIAS and GND, CBIAS = 1 uF (low ESR) => recommended by datasheet
* At NTC, place output of resistor divider with R3 = 10 kOhm and RNTC = 10 kOhm @ 25 degress Celcius
* At BFB pin, RBFB1/RBFB2 = 46.5352 => VFLOAT = 54 V
* IGAIT and BGAIT pmosfet is [Vishay's SUD50P08](http://www.vishay.com/docs/73443/sud50p08.pdf)
* RIS = 10 mOhms (btw IN and CLN ), RCS = 40 mOhms (btw CSP and CSN) => ILIM(MAX) = 5 A, ICLIM(MAX) = 1.25 A, ICLIM(TRKL) = 1.25/10 A
* At OFB pin, ROFB1/ROFB2 = 48.2875 => VOUT = 58.8 / VOUT(INST_ON) = 48 V
* Pins not listed can be wired as desired


## IGNORE CALCULATIONS BELOW!!!!!!!!!!!!!!!!!!!! DO NOT USE IN DESIGN.  DC/DC converter will not work.
#### Why can't we use the DC/DC + LTC4000 design?
Using the recommended voltage limits from the LTC4000 datasheet to keep the DC/DC converter from using its own voltage regulation control loop (which would interfere with the LTC4000 control loop), we would need
* Vfloat = 3.6*15, r = 0.86
* Voutinst = r*Vfloat = 46.44 V
* Vout = 1.225*Voutinst = 56.889 V
* Vdcdc = 1.1*Vout = 62.5779 V

The maximum rated voltage at SW for the LTC3873 is 60 V.  This limits the maximum output voltage to 60 V as well.  The situation is only slightly better when using r = rmin = 0.816 but not worth the risk of voltage spikes exceeding 60 V.

#### Summary
* IGAIT and BGAIT pmosfet is [Vishay's SUD50P08](http://www.vishay.com/docs/73443/sud50p08.pdf)
* RIL = infinity, RIS = 10 mOhms, RCL = infinity, RCS = 12.5 mOhms => ILIM(MAX) = 5 A, ICLIM(MAX) = 4 A, ICLIM(TRKL) = 4/10 A
* VFLOAT = 54 V => RBFB1/RBFB2 = 46.5352
* VTMR = VBIAS, CBIAS = 1 uF (low ESR) => disable dead battery and termination charge timers
* RCX = 1 kOhm, CCX = 1 uF => stop charging when charge current < 20 mA
* VOUT = 58.8 / VOUT(INST_ON) = 48 V => ROFB1/ROFB2 = 48.2875
* RNTC = 10 kOhm @ 25 degress Celcius, R3 = 10 kOhm
* RVM1/RVM2 = 21.6320 => VM_RST = 27 V

#### Detailed Design
The [LTC4000](http://cds.linear.com/docs/en/datasheet/4000fa.pdf) battery charger has 4 regulation loops for
* input current control
* battery current control when the battery is charging and trickle charging
* battery voltage control
* output voltage control.

These feedback loops require the selection of a resistor voltage divider circuit so that the relevant values above are not exceeded.  Unfortunately, we will need to fix these values depending on the specific batteries being charged.  The following example is based on the a 48 V battery pack composed of 15 [Tenergy LiFePO4 18650 3.2V 1100mAh Power Cell (Max: 25A)](http://www.all-battery.com/datasheet/30072-0_datasheet.pdf) cell batteries.  These batteries have the following features
* Standard charging method: CC/CV = 0.55 A/3.6 V
* Max charge current = 1.5 A
* Charge termination when current = 20 mA +/- 5 mA
* Charging temperature of a cell is between -10 Celsius and 70 Celsius.

The LTC4000 references 3 voltages---VFLOAT, VOUT, and VOUT(INST_ON).  The minimum values are VOUT >= 1.05*VFLOAT and VOUT(INST_ON) >= 0.86*VFLOAT.  VOUT and VOUT(INST_ON) are not independent, VOUT = 1.225*VOUT(INST_ON).  For a battery pack that is 48 V under load and 54 V when fully charged, we will use 
* VFLOAT = 54 V (15 cells * 3.6 V)
* VOUT(INST_ON) = 0.889 * VFLOAT = 48 V
* VOUT = 1.225 * VOUT(INST_ON) = 58.8 V (DC/DC converter can only output VOUT <= 60 V).

The resistor network for regulating VFLOAT and VOUT/VOUT(INST_ON) satisfy
* VFLOAT: R1/R2 = 46.5352
* VOUT/VOUT(INST_ON): R1/R2 = 48.2875,

where R1 is the "top" resistor connected to the CSP pin and R2 is the "bottom" resistor connected to the FBG pin.

For the IGAIT p-mosfet, we need
* Ids > 5 A (Ids based on 1 A budget for Main PCB + 4 A charge current for [A123 batteries](http://www.buya123batteries.com/ANR26650_Lithium_Ion_Cylindrical_Cell_p/apr18650m1a.htm))
* BVds > -VOUT  = -58.8 V
* Vgs > 15 V
* [Power dissipation](http://www.mcmanis.com/chuck/Robotics/projects/esc2/FET-power.html) > max(Rds(on) * Ids^2, Vsd * Ids); We select a mosfet based on Ta = 40 degrees Celcius, Tj(max) = 175 degrees Celcius, and Pd = Vsd*Ids = 7.5 W (Vsd <= 1.5 V and Rds(on) <= 0.3 Ohms).  This implies that Rja < 18 Celcius/W.

For the BGAIT p-mosfet, we need
* Ids > 25 A (max battery discharge current)
* BVds > -(VOUT - 15 cells * 2 V) = 28.8 V (assuming battery pack doesn't fall below max discharge voltage)
* Vds > VOUT = 54 V (assuming fully charged battery pack)
* Vgs > 15 V
* [Power dissipation](http://www.mcmanis.com/chuck/Robotics/projects/esc2/FET-power.html) > max(Rds(on) * Ids^2, Vsd * Ids, VOUT(INST_ON) * Ids / 10, (VOUT(INST_ON) - VLOBAT) * Ids)

A [reasonable assumption](http://powerelectronics.com/discrete-power-semis/power-management-101-power-mosfet-charactertics) for the forward voltage drop of the body diode Vsd  of a mosfet is about 1.6 V for power mosfets.  We set the value at 1.5 V for the mosfet at IGAIT based on digikey mosfet searches.  A good option for the BGAIT mosfet is [Vishay's SUD50P08](http://www.vishay.com/docs/73443/sud50p08.pdf) (Vsd*Ids = 6 W, Rds(on) should not exceed (Tj(max) - Tc)/Rjc/Ids(max)^2 = 0.055 Ohms for Tc = 25 and Tc = 70).  We'll use this for the IGAIT mosfet too, although when Ta = 40 degrees Celcius, the maximum current is 11.7 A.

The input current is based on the power supply, which has to supply > 270 W (54 V * 5 A) of power into the system.  We'll limit the current to 5 A.  For current regulation RIS and RIL are used.  We will not use RIL to simplify the circuit.  The same logic holds for the charge current, which uses RCS and RCL in the same capacity.  The maximum current we want for charging is 4 A.
* RIL = RCL = infinity
* RIS = 50 mV / 5 A = 10 mOhms
* RCS = 50 mV / 4 A = 12.5 mOhms

For now assume that a cap is not needed on IBMON, CSP, IIMON or CLN.  This is to avoid messing with the input current control loop and simplifying design.  The end result being that the programmed limits are inclusive of the range of current values possible.

We will not use the timer feature of the charger and instead monitor a dead battery condition from the microcontroller using the battery measurement unit.  We will use automatic charge termination and set the threshold at when the charge falls below 20 mA.
* TMR = BIAS (connect these pins directly)
* RCX = ICX * RCS/ (0.25 uA) + 0.5 mV =  1000.0005 Ohms (/FLT and /CHRG pins go high at termination)
* CCX = 100*CBGATE > 470 nF (safely resume termination charge after charging is suspended)

The only capacitance on BGATE is due to the mosfet, which only reports a typical value of 4.7 nF.  We'll use 1 uF cap at the CX pin.

For temperature qualified charging, we will use the suggested values from the datasheet
* RNTC = Vishay Curve 2 NTC thermistor (NTHS0603 or N02N1002J) = 10 kOhm @ 25 degress Celcius
* R3 = RNTC

The battery will stop charging if its temperature falls outside the range of 0.1 and 41.5 degrees Celsius.

If the input power supply voltage (voltage coming from the wall) falls below half of VOUT, shut off the DC/DC converter.
* R1/R2 = VOUT/2/1.193 - 1 = 21.632

### Discharging
While discharging the microcontroller must make sure that
* The voltage does not fall below 2 V per cell or 30 V (15 cells * 2 V) for the pack
* Discharge current does not exceed 25 A
* Temperature of the cells are between -20 degrees Celsius and 70 degrees Celsius.

We should have enough of a safety factor built-in to make sure the robot shuts off when nearing these absolute ratings; the system should be designed so that the magnets can always be safely turned on.

## Wishlist
* Data logger