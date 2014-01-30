Because of the complexity of the battery charger and management circuitry the design was implemented iteratively. For the first iteration of the design we are designing a battery charger circuit that is flexible to be able to charge 1-8 Li-ion cells in series. To allow for this flexibility a larger 1206 surface mount resistors package is used for ease of replacement. 

##Controller 
The [LTC4000](http://cds.linear.com/docs/en/datasheet/4000fa.pdf) is a charge controller that interfaces with a DC/DC Buck Converter to regulate the voltage input to the main board  and the charging circuit. The controller changes the voltage level coming out of the buck converter based on the following three conditions:
 * The main board and the magnets must have a high enough input voltage and current
 * The batteries have appropriate current and voltage during the charge cycle
 * The batteries do not charge if temperature is not in a safe range

###Operation
The [LTC4000](http://cds.linear.com/docs/en/datasheet/4000fa.pdf) battery charger has 4 regulation loops for
* input current control
* battery current control when the battery is charging and trickle charging
* battery voltage control
* output voltage control.

Threshold values for each of these regulation loops are set using multiple resistor divider networks. 

####Input Current
The input current regulation loop ensures that battery charger current plus the main board load current do not exceed a given value. During normal operation the charge circuit will draw 4A and the load will draw 1A max so the input current limit was set to 5A. This regulation loop serves as an added layer of safety and should not control the voltage level during normal conditions. 

The input current limit is set by a sense resistor between the IN and CLN pins and a resistor between pin IL and GND. For this board the sense resistor used is a [5mOhm, 1% accuracy, 3W, metal element sense resistor](http://www.digikey.com/product-detail/en/PWR4412-2SCR0050F/PWR4412-2SCR0050F-ND/2564433). A maximum input current of 5A is then set using a 10k resistor between pin IL and GND according to the formula below from the "Input Current Limit Setting and Monitoring" section on page 16  of the LTC4000 datasheet

![\mathrm{R_{IL} = \frac{I_{LIM} \cdot R_{IS}}{2.5uA}} = \frac{5A\cdot5mOhm}{2.56uA}=10k](http://latex.codecogs.com/png.latex?%5Cmathrm%7BR_%7BIL%7D%20%3D%20%5Cfrac%7BI_%7BLIM%7D%20%5Ccdot%20R_%7BIS%7D%7D%7B2.5uA%7D%7D%20%3D%20%5Cfrac%7B5A%5Ccdot5mOhm%7D%7B2.56uA%7D%3D10k)

The datasheet recommends a 10nF filter capacitor between IIMON and GND. The voltage drop across the current sensor can also be read as an output on the IIMON pin. This output is connected to a through-hole pad on this iteration of the board and should be connected to an ADC pin of the PIC in future iterations. 

####Charge Current
The charge current loop monitors the current flowing into the batteries. During the constant current phase of charging this regulation loop will control the voltage level on the DC/DC converter. 

The charge current limit is set by a sense resistor between the CSP and CSN pins and a resistor between pin CL and GND. The sense resistor used is a [5mOhm, 1% accuracy, 3W, metal element sense resistor](http://www.digikey.com/product-detail/en/PWR4412-2SBR0050F/PWR4412-2SBR0050F-ND/2564425). A maximum charge current of 4A is then set using a 8k resistor between pin IL and GND according to the formula below from the "Charge Current Limit Setting and Monitoring" section on page 17 of the LTC4000 datasheet. 

![R_{CL} = \frac{I_{CLIM} \cdot R_{CS}}{2.5uA} =\frac{4A\cdot5mOhm}{2.5uA}=8k](http://latex.codecogs.com/gif.latex?%5Cmathrm%7BR_%7BCL%7D%20%3D%20%5Cfrac%7BI_%7BCLIM%7D%20%5Ccdot%20R_%7BCS%7D%7D%7B2.5uA%7D%7D%20%3D%20%5Cfrac%7B4A%5Ccdot5mOhm%7D%7B2.5uA%7D%3D8k)

The datasheet recommends a 10nF filter capacitor between IBMON and GND. The voltage drop across the current sensor can also be read as an output on the IBMON pin. This output is connected to a through-hole pad on this iteration of the board and should be connected to an ADC pin of the PIC in future iterations.  

####Battery Voltage
The battery voltage loop monitors the voltage applied across the batteries. After the constant current phase of charging has charged the batteries up to the float voltage of 3.6V per cell the charging will move into constant voltage mode and the voltage loop will take control of the voltage level on the DC/DC converter. 

For 18650 LiFePO4 batteries the voltage float level is 3.6 times the number of cells in series. The float voltage limit is set by a resistor divider from BAT to FBG with the junction connected to BFB. ![R_BFB2](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BBFB2%7D%7D), the resistor between FBG and BFB, will have the datasheet recommended value of 133k. The value of ![R_BFB1](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BBFB1%7D%7D) is set using the formula 

![R_{BFB1} = \left ( \frac{V_{FLOAT}}{1.135} - 1 \right ) \cdot 133kOhm](http://latex.codecogs.com/gif.latex?R_%7BBFB1%7D%20%3D%20%5Cleft%20%28%20%5Cfrac%7BV_%7BFLOAT%7D%7D%7B1.135%7D%20-%201%20%5Cright%20%29%20%5Ccdot%20133kOhm)

 Cells | ![V_FLOAT](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BV_%7BFLOAT%7D%7D) | ![R_BFB1](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BBFB1%7D%7D)
---|------|----
 1  |  3.6 | 289k
 2  |  7.2 | 711k
 3  | 10.8 | 1.13M
 4  | 14.4 | 1.55M
 5  | 18.0 | 1.98M
 6  | 21.6 | 2.40M
 7  | 25.2 | 2.82M
 8  | 28.8 | 3.24M
 9  | 32.4 | 3.66M
 10 | 36.0 | 4.09M

####Output Voltage

When the battery is not charging the output voltage loop controls the voltage from the DC/DC buck converter. The output voltage needs to be at least 105% of the float voltage. Setting the output voltage also sets the "instant on" output voltage. If the output voltage drops below the instant on voltage (because of a heavily discharged or shorted battery) the controller supplements the battery output voltage using the buck converter to ensure the output voltage remains constant. 

The output voltage limit is set by a resistor divider from CSP to FBG with the junction connected to OFB. ![R_OFB2](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BOFB2%7D%7D), the resistor between FBG and OFB, will have the datasheet recommended value of 127k. The value of ![R_OFB1](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BOFB1%7D%7D) is set using the formula

![R_{OFB1} = \left ( \frac{V_{OUT}}{1.193} - 1 \right)  \cdot 127kOhm](http://latex.codecogs.com/gif.latex?R_%7BOFB1%7D%20%3D%20%5Cleft%20%28%20%5Cfrac%7BV_%7BOUT%7D%7D%7B1.193%7D%20-%201%20%5Cright%29%20%5Ccdot%20127kOhm)

Cells | ![V_OUT](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BV_%7BOUT%7D%7D) | ![R_OFB1](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BOFB1%7D%7D)
---|------|----
 1  |  3.8 | 275k
 2  |  7.6 | 677k
 3  | 11.3 | 1.08M
 4  | 15.1 | 1.48M
 5  | 18.9 | 1.88M
 6  | 22.7 | 2.29M
 7  | 26.5 | 2.69M
 8  | 30.2 | 3.09M
 9  | 34.0 | 3.49M
 10 | 37.8 | 3.90M

####Test Setup
Cells | ![R_BFB1](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BBFB1%7D%7D)|  ![R_OFB1](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfn_jvn%20%5Cmathrm%7BR_%7BOFB1%7D%7D) | ![V_{in}](http://latex.codecogs.com/gif.latex?V_%7Bin%7D) | ![V_{float}](http://latex.codecogs.com/gif.latex?V_%7Bfloat%7D) | ![V_inston](http://latex.codecogs.com/gif.latex?V_%7Binston%7D)
---|---|---|---|---|---
 1  |  3.8 | 275k
 2  |  7.6 | 677k
 3  | 11.3 | 1.08M
 4  | 15.1 | 1.48M
 5  | 18.9 | 1.88M
 6  | 22.7 | 2.29M
 7  | 26.5 | 2.69M
 8  | 30.2 | 3.09M
 9  | 34.0 | 3.49M
 10 | 37.8 | 3.90M

Vin is the minimum Vin required to charge the circuit. It is calculated from the LT1074 datasheet based on the equation for duty cycle and the limitation that the maximum duty cycle is 90%. 
![V_{IN} = \frac{V_O + V_f}{90%} + V_{SW}]

Where:
![V_{SW}] = Switching voltage of LT1074 ~ 2V
![V_{f}] = Diode forward voltage = 0.48 for PDS760

####Input Voltage
The input voltage pin VM measures the input voltage through a voltage divider. If the input voltage level drops below a given threshold the controller will pull the RST pin low. If this pin were connected to the EN of a buck converter it disable the buck converter and consequently cutting power to the batteries and VOUT. An LED was connected to the RST pin so that instead of shutting down the buck converter, the LED provides a visual indicator if the voltage is too low. 
The voltage is set by a voltage divider from the input voltage source to GND with VM connected at the junction. The value of R2, the resistor from VM to GND is set to 100k according to the datasheet.
![R_{VM1} = \frac{R_VM1 \cdot 1.193V}{V_{MIN}-1.193V}](Equation maker not working)

####MOSFETs
Two P-Channel MOSFETs control the flow of current from the input and to the batteries. A MOSFET between IID and CSP controls the flow of power from the input source. A MOSFET between CSN and BAT controls the power flowing in and out of the batteries. 

**Input Power Control**
The parameters defining the MOSFET choice are: 
 * The maximum drain to source voltage is 10*3.6*1.05 = 37.8V
 * The drain to source current is 5A
 * An acceptable temperature rise is 30 C during operation

We chose [Vishay's SUM110P06-07L](http://www.vishay.com/docs/72439/72439.pdf) which can tolerate 60V D-S. If V_GS = 4.5V, R_DS(on) = 8.8mOhm at ambient temperature. When the MOSFET is passing 5A it will be dissipating 0.22W. With an ![\mathrm{R_{\Theta JA} }](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cmathrm%7BR_%7B%5CTheta%20JA%7D%20%7D) of 40 C/W the junction temperature would only rise by about 9 C.

**Battery Power Control**
The BGATE MOSFET has slightly looser restrictions than the IGATE MOSFET: 
 * The maximum drain to source voltage is 10*3.6 = 36V
 * The drain to source current is 4A

However, to simplify the design, the same [SUM110P06-07L](http://www.vishay.com/docs/72439/72439.pdf) MOSFET will be used in both locations. This could be reconsidered in future designs to save space--move from a D2PAK to a DPAK MOSFET--or to reduce the RDS_ON on the BGATE MOSFET.


####Temperature Monitor
The charge operating range for the batteries is from -10C to 70C according to the Tenergy 18650 datasheet. The resistor is connected between pins NTC and GND. Using a [5% 10k NTC thermister from Vishay](http://www.digikey.com/product-detail/en/NTCLE100E3103JT2/BC2396TR-ND/2230724) the resistance value at -10C is 55k and at 70C is 1.75k. A 1% resistor R1 in series with the NTC thermister reduces the effect of the change in resistance and a 1% resistor R2 between BIAS and NTC completes the resistor divider. According to the "Battery Temperature Qualified Charging" section of the LTC4000 datasheet on p22:

![R_3 = \frac{R_{NTC cold}- R_{NTC hot}}{2.461}= \frac{55k - 1.75k}{2.461} = 21.6k](http://latex.codecogs.com/gif.latex?R_3%20%3D%20%5Cfrac%7BR_%7BNTC%20cold%7D-%20R_%7BNTC%20hot%7D%7D%7B2.461%7D%3D%20%5Cfrac%7B55k%20-%201.75k%7D%7B2.461%7D%20%3D%2021.6k)

![R_D = 0.219 \cdot R_{NTC cold} - 1.219 \cdot R_{NTC hot} = 0.219 \cdot 55k - 1.219 \cdot 1.75k = 9.91k](http://latex.codecogs.com/gif.latex?R_D%20%3D%200.219%20%5Ccdot%20R_%7BNTC%20cold%7D%20-%201.219%20%5Ccdot%20R_%7BNTC%20hot%7D%20%3D%200.219%20%5Ccdot%2055k%20-%201.219%20%5Ccdot%201.75k%20%3D%209.91k)


####Charge Termination
The charger is set to finish charging when, in constant voltage mode, the charge current drops below the C/X value. This is setup by tying TMR to BIAS to disable the timer functionality. To set the charge termination value to 0.5A with a resistor between CX and GND. The value of the resistor is calculated using the following formula using ![R_{CS}](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cmathrm%7BR_%7BCS%7D%20%7D) = 5mOhm from above.

![R_{CX} = \frac{I_CX \cdot  R_CS + 0.5mV}{0.25 uA} = \frac{0.5A \cdot  5mOhm + 0.5mV}{0.25uA} = 12k](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20R_%7BCX%7D%20%3D%20%5Cfrac%7BI_CX%20%5Ccdot%20R_CS%20&plus;%200.5mV%7D%7B0.25%20uA%7D%20%3D%20%5Cfrac%7B0.5A%20%5Ccdot%205mOhm%20&plus;%200.5mV%7D%7B0.25uA%7D%20%3D%2012k)

##Input Buck Converter
The input DC/DC buck converter uses the LT1074 from the [Gibbot v3](https://github.com/nxrlab/gibbot/wiki/Gibbot-Board-v3-Actuating-Board) board. The specs for the buck converter circuit are: 
 * Max input voltage: 43V
 * Max throughput current: 5A
 * Output voltage range: 3.8V - 37.8

The minimum input voltage provided to the buck converter to produce a certain voltage for the battery charger is given by the following equation derived from equation 1 in the [LT1074 Design Manual](http://cds.linear.com/docs/en/application-note/an44fa.pdf): 

![\mathrm{V_{IN} =\frac{ V_{OUT} - V_{f}}{DC_{MAX} }+ V_{SW}}](http://latex.codecogs.com/png.latex?%5Cmathrm%7BV_%7BIN%7D%3D%5Cfrac%7BV_%7BOUT%7D%20-%20V_%7Bf%7D%20%7D%7BDC_%7BMAX%7D%7D&plus;V_%7BSW%7D%7D)

where 
 * ![V_f](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20V_%7Bf%7D) = Diode forward voltage, 0.5V for [PDS760](https://github.com/nxrlab/gibbot/wiki/Gibbot-Board-v4.1-Charge-Test-Board#output-catch-diode)
 * ![V_SW](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20V_%7BSW%7D) ~= 2V
 * ![V_OUT](http://latex.codecogs.com/gif.latex?%5Cinline%20V_%7BOUT%7D) is the voltage required by the charger, which is ![V_FLOAT](http://latex.codecogs.com/gif.latex?%5Cinline%20V_%7BFLOAT%7D)
 * ![DC_MAX](http://latex.codecogs.com/gif.latex?%5Cinline%20DC_%7BMAX%7D) is the maximum duty cycle of the buck converter which is 90-93% according to the LT1074 datasheet

for example, in the case where 10 x 18650 cells are used ![V_FLOAT](http://latex.codecogs.com/gif.latex?%5Cinline%20V_%7BFLOAT%7D) = 37.8V from the table above

![\mathrm{V_{IN} =\frac{ 37.8V - 0.5V}{0.9 }+2V} = 43.4V](http://latex.codecogs.com/gif.latex?%5Cmathrm%7BV_%7BIN%7D%20%3D%5Cfrac%7B%2037.8V%20-%200.5V%7D%7B0.9%20%7D&plus;2V%7D%20%3D%2043.4V)

### Component Selection

####Inductor
The minimum inductance required is calculated by the following formula: 

![L_{MIN} = \frac{V_{IN}\cdot ((V_{IN}-V_{SW})-V_{OUT})}{2\cdot f\cdot (V_{IN}-V_{SW})\cdot (I_M - I_{OUT})}](http://latex.codecogs.com/gif.latex?L_%7BMIN%7D%20%3D%20%5Cfrac%7BV_%7BIN%7D%5Ccdot%20%28%28V_%7BIN%7D-V_%7BSW%7D%29-V_%7BOUT%7D%29%7D%7B2%5Ccdot%20f%5Ccdot%20%28V_%7BIN%7D-V_%7BSW%7D%29%5Ccdot%20%28I_M%20-%20I_%7BOUT%7D%29%7D)

where:
 * ![V_SW](http://latex.codecogs.com/png.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20V_%7BSW%7D) ~= 2V
 * f = switching frequency, 100kHz typical
 * ![I_M](http://latex.codecogs.com/gif.latex?%5Cinline%20I_M) = max current, 5.5A for LT1074

![L_{MIN} = \frac{37.8V\cdot ((48V-2V)-37.8V)}{2\cdot 100,000Hz\cdot (48V-2V)\cdot (5.5A - 5A)} = 67 uH](http://latex.codecogs.com/gif.latex?L_%7BMIN%7D%20%3D%20%5Cfrac%7B37.8V%5Ccdot%20%28%2848V-2V%29-37.8V%29%7D%7B2%5Ccdot%20100%2C000Hz%5Ccdot%20%2848V-2V%29%5Ccdot%20%285.5A%20-%205A%29%7D%20%3D%2067%20uH)

The RMS current is equal to the output current, the peak current is equal to 

![I_P = I_O + \frac{V_O (V_I - V_O)}{2\cdot L\cdot f\cdot V_I} = 5A + \frac{37.8V(48V - 37.8V)}{2\cdot 68uH\cdot 100kH\cdot 48V} = 5.59A](http://latex.codecogs.com/gif.latex?I_P%20%3D%20I_O%20&plus;%20%5Cfrac%7BV_O%20%28V_I%20-%20V_O%29%7D%7B2%5Ccdot%20L%5Ccdot%20f%5Ccdot%20V_I%7D%20%3D%205A%20&plus;%20%5Cfrac%7B37.8V%2848V%20-%2037.8V%29%7D%7B2%5Ccdot%2068uH%5Ccdot%20100kH%5Ccdot%2048V%7D%20%3D%205.59A)

An inductor that fits these criteria is the Bourns [2200LL-820-H-RC](http://www.digikey.com/product-detail/en/2200LL-820-H-RC/M1432-ND/725979)

The formula given in the design manual for calculating core loss in an inductor requires information on the inductor core material that is not provided in the inductor's datasheet.

####Capacitors
The capacitors is selected based only on the rated voltage and the maximum ripple current (which depends on ESR). According to the LT1074 Design Manual, the RMS current through the capacitor for a desired output current can be calculated as follows:
![I_{AC,RMS} = I_{OUT}\sqrt{\frac{V_{OUT}(V_{IN}-V_{OUT})}{(V_{IN})^{2}}}](http://latex.codecogs.com/gif.latex?I_%7BAC%2CRMS%7D%20%3D%20I_%7BOUT%7D%5Csqrt%7B%5Cfrac%7BV_%7BOUT%7D%28V_%7BIN%7D-V_%7BOUT%7D%29%7D%7B%28V_%7BIN%7D%29%5E%7B2%7D%7D%7D)

In the worst case scenario where Vin = 2*Vout, ![I_{AC,RMS} = I_{OUT}](http://latex.codecogs.com/gif.latex?%5Cinline%20I_%7BAC%2CRMS%7D%20%3D%20I_%7BOUT%7D) so the RMS current rating of the capacitor must be greater than or equal to the output current (5A). The capacitor maximum rated voltage must also be higher than the maximum input voltage (43V).

For a single capacitor that meets these specs the size increases dramatically and the seated height of any capacitors available is around 1". This is more than the 0.8" we have allotted. Instead, a bank of multiple capacitors in parallel will be used to distribute the ripple current load. 

A bank of 2 x [PCV1H680MCL1GS 50V, 2.6A](http://www.digikey.com/product-detail/en/PCV1H680MCL1GS/493-4396-1-ND/2618824) capacitors will be used for both input and output smoothing. 

**Power Dissipation**
Power dissipation in the capacitor will be ![P = (I_{AC,RMS})^2 \cdot ESR](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20P%20%3D%20%28I_%7BAC%2CRMS%7D%29%5E2%20%5Ccdot%20ESR)
The ESR of the PCV1H680MCL1GS is 29mOhms so the power dissipated in each capacitor will be: 

![P = (2.5)^2 \cdot 0.029 = 0.18W](http://latex.codecogs.com/gif.latex?%5Cinline%20P%20%3D%20%282.5%29%5E2%20%5Ccdot%200.029%20%3D%200.18W)

####Output catch diode 
* Maximum reverse voltage must  be >= Vin Max
* Diode rated current should be 1.5 to 2 times output current according to Output Catch Diode section on page 19 of the LT1074 Design Manual. The output current value used for this calculation is the 5A continuous current needed for charging. 

We will use [PDS760](http://www.diodes.com/datasheets/ds30477.pdf) based on the following specs:
* DC reverse voltage = 60V
* Maximum Rated Current = 7A
* Forward voltage at 5A ~= .5V

**Power Dissipation**
At 5A, assuming a diode forward voltage drop of 0.5V, the continuous power dissipation is 2.5W. Assuming a thermal coefficient from the junction to the case (![\mathrm{R_{\Theta}_{JC}}](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cmathrm%7BR_%7B%5CTheta%7D_%7BJC%7D%7D)) of 2 °C/W 

![\mathrm{T=R_{\Theta}_{JC}\cdot P}](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cmathrm%7BT%3DR_%7B%5CTheta%7D_%7BJC%7D%5Ccdot%20P%7D)

![\mathrm{T=2 \frac{\circ C}{W}\cdot 2.5 W}](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cmathrm%7BT%3D2%20%5Cfrac%7B%5Ccirc%20C%7D%7BW%7D%5Ccdot%202.5%20W%7D)

the temperature difference between the junction and the case will be about 5°C. The thermal coefficient from the junction to ambient air is not given.  However, current will only be applied with a duty cycle of (Vin-Vout)/Vin. Heat sinking will probably be necessary.

####Resistor Divider
R2 in the resistor divider network is set to 2.21k, the value of R1 is determined from the equation below derived from equation 19 in the LT1074 Design Manual

![R_1 = (V_{OUT} - V_{REF}) k\Omega](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20R_1%20%3D%20%28V_%7BOUT%7D%20-%20V_%7BREF%7D%29%20k%5COmega)

![V_{OUT}](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20V_%7BOUT%7D) should be higher than the maximum ![V_{OUT}](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B100%7D%20%5Cfn_phv%20V_%7BOUT%7D) required by the charge controller. 

###Board Issues
* The anode of the LEDs connected to CHRG and FLT should be pulled up to a higher voltage input, they are currently connected to GND.
* The reset pin should be connected to an LED, through a resistor, with the anode of the LED connected to a higher voltage input.


###Last Second Additions
The board has a set of test footprints for a few different varieties of JST board-to-wire connectors. The connectors on the board are:
* JST ACH male header [2 position](http://www.digikey.com/product-detail/en/BM02B-ACHSS-GAN-TF(LF\)(SN\)/455-2202-1-ND/1647794) and [3 position](http://www.digikey.com/product-detail/en/BM03B-ACHSS-GAN-TF(LF\)(SN\)/455-2203-1-ND/1647795)
  * Mates with JST ACH housing [2 position](http://www.digikey.com/product-detail/en/ACHR-02V-S/455-2197-ND/1647783) and [3 position](http://www.digikey.com/product-detail/en/ACHR-03V-S/455-2198-ND/1647784) with [ACH series 1.2mm crimp pins](http://www.digikey.com/product-detail/en/SACH-003G-P0.2/455-2195-1-ND/1647792)
* [JST PA series through-hole, right angle male header 4 position](http://www.digikey.com/product-search/en?pv88=6&FV=ffec4a71%2Cfff40016%2Cfff802f3%2Cfffc01c7%2C1c0002%2C1c0003%2C1c0011%2C114016f&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25)
* [JST PA series surface-mount, right angle male header 4 position](http://www.digikey.com/product-detail/en/SM04B-PASS-TBT(LF\)(SN\)/455-2645-2-ND/2773427) - No longer in stock
   * Mates with [JST PA series crimp housing](http://www.digikey.com/product-detail/en/PAP-04V-S/455-1488-ND/759976) with [PHD 2mm crimp pins](http://www.digikey.com/product-detail/en/SPHD-002T-P0.5/455-1313-1-ND/608809)
   * Also mates with PAF series insulation-displacement connectors - not stocked by digikey
      * Housing mates with [JST PAL series wire-to-wire housing](http://www.digikey.com/product-search/en?pv88=6&FV=fff40016%2Cfff802fc&k=jst+pal&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25) with [2mm male crimp pins](http://www.digikey.com/product-detail/en/SPAL-002T-P0.5/455-1547-1-ND/760126)
* [JST PH series through-hole, right angle male header 4 position](http://www.digikey.com/product-search/en?pv88=6&FV=ffec0e9e%2Cfff40016%2Cfff802f3%2Cfffc01c7%2C1c0002%2C1c0003%2C1c0011%2C114016f&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25)
* [JST PH series surface-mount, right angle male header 4 position](http://www.digikey.com/product-search/en?pv88=6&FV=ffec0e9e%2Cfff40016%2Cfff802f3%2Cfffc01c7%2C1c0002%2C1c0003%2C1c0011%2C1140160&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25)
  * Mates with [JST PH series housing](http://www.digikey.com/product-detail/en/PHR-4/455-1164-ND/608606) with [PH series 2mm crimp pins](http://www.digikey.com/product-detail/en/SPH-002T-P0.5L/455-2148-1-ND/1634657)

The board also has a simple circuit for powering the LEDs on the steel wall.




http://www.codecogs.com/latex/eqneditor.php
