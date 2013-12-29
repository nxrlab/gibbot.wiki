The v4 iteration of the circuit board corrects the mistakes that were made on the v3 iteration, reduces redundancies and changes some connections. The board also includes the battery charging and management circuitry as well as lights and switches that will sit externally on the robot. 

### Changes from v3 ###
## Schematic/Library Changes ##
* R1 of resistor divider network for 48V to 24V converter should be 21.7V instead of 9.79V
* Polarized capacitors on 48V to 24V converter are backwards
* GND connection on plug from Power Board to Secondary Board is not connected to ground plane
* Holes for MiniFit Jr plugs are too big
* There is no 24V input plug on the main board - REMOVED
* Inductor values need to be changed:
   * For 24V circuit a 56uH inductor preforms much better
   * For 12V circuit the datasheet recommends 15uH
   * For 5V circuit the datasheet recommends 6.8uH
   * For 3.3V circuit the datasheet recommends 4.7uH
* Use decoupling capacitors with a larger footprint (1206)
* Mosfet circuits for magnets should be modified so that Mosfet source is connected to ground. 
* Use JST PA connectors instead of JST SH
* Use caps with a higher voltage rating on the 48V buck converter circuit (at least 60V on the input voltage line).
* Mount switches and LEDs directly from the side of the board to the shell of the robot
* Reduce the number of IR LED plugs based on using IR LEDs in series, connect to higher voltages, change resistor values
* Motor power should be connected directly to 24V power supply with a switch or jumper wire that can connect it to the unregulated power supply.
* Adjust 48V to 24V buck converter circuit to accomodate battery input voltage around 28V-34V.
* Rearrange Encoder output order to match input order on encoder
* Add pull up resistors to the gates of the magnet control MOSFETS
* Add pull up resistors to SDA and SCL, I2C communication lines for both main and secondary board

## Layout Changes ##
* IR LED plugs on main board are backwards
* Power and Ground Planes should be labeled
* Test points should be labeled
* Multiple test points are isolated from the planes they should test
* More space should be included between boards for cutting the boards apart
* Condense power board based on smaller inductor size
* For buck converters, make sure the lower feedback resistor is connected directly to the ground on the switcher (see page 16 of LT1375 datasheet). 
* Label switch positions
* Fix GND plane underneath main dsPIC to reduce ground path distance
* Order 10 uF **Tantalum** capacitors
* Move plugs for magnet control and encoder to top edge of main board
* Remove redundant lower magnet control and encoder plugs on main board
* Move IR LED plug to top and bottom edges of board
* Move 24V and GND output for secondary board to bottom of primary board
* Move SCL and SDA for secondary board to bottom of primary board
* Move magnet power plug to opposite side of the board on secondary board
* Move motor encoder plug to opposite side of the board on secondary board
* Label motor inputs correctly in agreement with Maxon EC 60 Flat datasheet

# Battery System
Consists of 8 [Tenergy LiFePO4 18650 3.2V 1100mAh Power Cell (Max: 25A)](http://www.all-battery.com/datasheet/30072-0_datasheet.pdf) cell batteries.  These batteries have the following features
* Standard charging method: CC/CV = 0.55 A/3.6 V
* Max charge current = 1.5 A
* Charge termination when current = 20 mA +/- 5 mA
* Charging temperature of a cell is between -10 Celsius and 70 Celsius.

The batteries will be divided into two 4-cell packs in series with one pack in each link. Each pack will have an [ISL94203 Cell Balancing Pack Monitor](http://www.intersil.com/content/dam/Intersil/documents/fn76/fn7626.pdf). The entire 8 cell pack will be charged using an [LTC4000 Battery Charge Controller](http://cds.linear.com/docs/en/datasheet/4000fa.pdf).

##Charge Controller
The [LTC4000](http://cds.linear.com/docs/en/datasheet/4000fa.pdf) is a charge controller that interfaces with a DC/DC Buck Converter to regulate the voltage input to the main board  and the charging circuit. The controller regulates the input voltage to ensure three things when the Gibbot is connected to wall power:
 * The main board and the magnets have a high enough input voltage and current
 * The batteries have appropriate current and voltage during the charge cycle
 * The batteries do not charge if temperature is not in a safe range

###Operation
The [LTC4000](http://cds.linear.com/docs/en/datasheet/4000fa.pdf) battery charger has 4 regulation loops for
* input current control
* battery current control when the battery is charging and trickle charging
* battery voltage control
* output voltage control.

Threshold values for each of these regulation loops are set by a resistor divider network. 
####Input Current
The input current limit is set by a sense resistor between the IN and CLN pins. The sense resistor is a 5mOhm 

### DC/DC Converter
* [400 uF cap](http://www.digikey.com/product-detail/en/KHD101E107M99C0B00/565-3287-ND/2095901)

### Charging
#### Summary
* 27 V < VWALL < 48 V, IWALL > 5 A
* IGAIT and BGAIT pmosfet is [Vishay's SUD50P08](http://www.vishay.com/docs/73443/sud50p08.pdf)
* RIL = infinity, [RIS](http://www.digikey.com/product-detail/en/MCS1632R010FER/MCS1632R010FERCT-ND/2003872) = 10 mOhms (1%, > 250 mW), RCL = infinity, RCS = 12.5 mOhms => ILIM(MAX) = 5 A, ICLIM(MAX) = 4 A, ICLIM(TRKL) = 4/10 A
* VFLOAT = 54 V => RBFB1/RBFB2 = 46.5352
* VTMR = VBIAS, CBIAS = 1 uF (low ESR) => disable dead battery and termination charge timers
* RCX = 1 kOhm, CCX = 1 uF => stop charging when charge current < 20 mA
* VOUT = 58.8 / VOUT(INST_ON) = 48 V => ROFB1/ROFB2 = 48.2875
* RNTC = 10 kOhm @ 25 degress Celcius, R3 = 10 kOhm
* RVM1/RVM2 = 21.6320 => VM_RST = 27 V



The LTC4000 references 3 voltages---VFLOAT, VOUT, and VOUT(INST_ON).  The minimum values are VOUT >= 1.05*VFLOAT and VOUT(INST_ON) >= 0.86*VFLOAT.  VOUT and VOUT(INST_ON) are not independent, VOUT = 1.225*VOUT(INST_ON).  For a battery pack that is 48 V under load and 54 V when fully charged, we will use 
* VFLOAT = 54 V (15 cells * 3.6 V)
* VOUT(INST_ON) = 0.889 * VFLOAT = 48 V
* VOUT = 1.225 * VOUT(INST_ON) = 58.8 V (DC/DC converter can only output VOUT <= 60 V).

Using the recommended voltage limits from the LTC4000 datasheet to keep the DC/DC converter from using its own voltage regulation control loop (which would interfere with the LTC4000 control loop), we would need
* Vfloat = 3.6*15, r = 0.86
* Voutinst = r*Vfloat = 46.44 V
* Vout = 1.225*Voutinst = 56.889 V
* Vdcdc = 1.1*Vout = 62.5779 V

The maximum rated voltage at SW for the LTC3873 is 60 V.  This limits the maximum output voltage to 60 V as well.  The situation is only slightly better when using r = rmin = 0.816 but not worth the risk of voltage spikes exceeding 60 V.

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