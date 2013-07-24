# PCB Design Rules
We will be using [KiCad](http://www.kicad-pcb.org/display/KICAD/KiCad+EDA+Software+Suite) for laying out PCBs.

Rules:
* Include all pins of each IC in the schematic
* If there are a large amount of pins, make multiple parts of the component. This is done by changing the "Number of Units" property in the Component Library Editor
* Group pins together by functionality in the schematic
* Do not use only labels for connecting pins together. Labels should be used to clarify the connection, or to provide a connection to a hierarchical page.
* When using hierarchical pages, group components by functionality
* Decouple all power pins of each component, and each connector, with a 0.1uF capacitor
* BSC is short for "Basic Spacing between Centers" and indicates that there are no tolerances. If the units are in mm and a dimension is given as 7.00 BSC it just simply means it is 7 mm, with no tolerances.


# KiCad
KiCad is available for download at no cost at this [link] (http://www.kicad-pcb.org/display/KICAD/KiCad+EDA+Software+Suite). The most useful guides and tutorials are: 1) [the KiCad documentation] (http://www.kicad-pcb.org/display/KICAD/KiCad+Documentation) (especially the getting started guide), 2) at [Teho Labs] (http://teholabs.com/knowledge/kicad.html), and 3) [Curious Inventor KiCad tutorial] (http://store.curiousinventor.com/guides/kicad) (Curious inventor explains a previous version of KiCad, so there are some differences to the current one). Advanced Circuits will manufacture a 2-layer PCB for 33$ and a 4-layer PCB for 66$. ([student deal](http://www.4pcb.com/pcb-student-discount.html))

## **Quick Overview of Using KiCad to Design a PCB**
To create a new project, click File -> New -> Blank, and give it a name.

####Creating the Schematic
1. Click on EeSchema (the first of the main 5 buttons on the project window) to start your schematic. (A pop-up window will appear saying that the file was not found, click ok)
2. To save your project, click File -> Save Whole Schematic Project.
3. To add a component to your schematic, click on the third icon on the right hand column of icons, and browse through the pre-existing libraries.
4. To add your own (project-specific) library, click Preferences -> Library -> Add, and choose your library, which has been automatically created when you saved the project in step 3. It starts with the name of your project.
5. It is likely that the pre-existing libraries will not have all the components that you will need, so to create your own component, open the library editor by clicking on the icon at the top of the pen and book.
6. Click on the second icon at the top to select the library you want to work in. You can click File -> Save Current Library As to save it as a new library. It is a good idea to choose the library that KiCad created, which is named after the project, in order to have all the customized components for the project together.
7. Now, you can load a component from another library, and then click the 7th icon above to use it as a starting point to create your new component, making sure you give it a different name/reference.
8. The icons on the right are the editing tools. To add a pin, click on the second icon on the right and then click where you want to add it. Fill out the name and number fields, and select an orientation such that the empty circle, to which any traces must connect, points away from the component.
9. When you are done, click on the first icon above to save the current library.
10. Now you can close the library editor window, and add the component you just made to the schematic.
11. Create and/or add any other components you need to your schematic (Resistors, capacitors, diodes, etc are in the existing devices library). You can move components around, rotate them and edit them by right-clicking on them and selecting the appropriate option.
12. After placing your desired components on the schematic, click on the 5th icon on the right to add a trace. Click on where you want to start the trace, then click again once whenever you want to turn, and double-click on the ending point.
13. To add a ground or power port, click on the 4th icon on the right and select your desired element.
14. Make sure that everything is connected as necessary.

###### Suggestions and Additional Points

* Instead of making all the necessary connections with wires on the schematic, which can get confusing if there are too many of them, you can click on the second to last icon on the right to create a net name, which you can place at whatever points you want to be connected. If you want 3 different pins to be connected together, you can place the same net name on all these pins, making sure that the small square to the bottom left of the name is on the pin.
* You do not need to connect all the power and ground points with traces. Using the ground/power ports from step 13 tells KiCad that they are connected.
* To create a plain text label, create a net name as described in the previous point, and then right click on it and change its type to text.

####Converting your Schematic into a Layout of a PCB
1. In the schematic window, click the ".net" icon above, then click "Netlist" on the window that appears, and save it in your project folder. A window may appear asking you to annotate the schematic, click yes and then "Annotation" and then ok. Now close the annotation window.
2. Click on the third to last icon above that says "Run CvPcb" to associate footprints to the components on your schematic.
3. An error message will pop up the first time you do this in a project. This is normal. Click ok. All your components are listed on the left, and all the available footprints in pre-existing libraries are listed on the right. To add your own library, click Preferences -> Libraries -> Add.
4. Select each component on the left and double-click the corresponding footprint on the right. (Surface mounts start with SM). You can preview the footprint by selecting it and clicking the fourth icon above. 
5. If the footprint for any of the components is not available, select a similar footprint for now. You will get the chance to edit it and make the exact footprint later. In this case, is a good idea to choose a footprint that has more than the number of pads that you need; it is easier to delete pads than to insert them.
6. When you are done, press File -> Save, and close the window.
7. Go back to the schematic file. Click on the second to last icon above to run Pcbnew. The window for the layout of the PCB will appear.
8. Click the ".net" icon above, browse to the netlist file you saved previously, and read it.
9. Now all the footprints of your components have appeared, with grey lines indicating where connections need to be made. (these are suggested connections based on where your components are located, so you do not need to follow them exactly; there are many more possible ways to make the connections as you will see when you move footprints around and the grey-line network changes)
10. Move the components into the working area so that they are not all on top of each other.

####Creating the PCB Layout
1. It is now time to make the footprints for any components that did not have pre-existing footprints.
2. Click on the 5th icon above to start the Module Editor.
3. Click on the 6th icon above to create a new module/footprint.
4. You can choose an active library (first icon above) if you already have one, otherwise click on the third icon above to save the module into a new library.
5. Now start making the module. If there is a similar module available in a pre-existing library, load it into the module editor, and make any necessary adjustments. Using the graphic lines/shapes on the right for any outlines, and add all the necessary pads using the second icon on the right. Use the right-click to access any necessary settings, including pad sizes/shapes.
6. When you are done making the footprint, make sure you have named and labeled it correctly, and save it into the active library. You can now close the module editor.
7. Back in the layout editor window, click on Preferences -> Library -> Add to add the new library that you have created in the module editor.
8. Now, right-click on the footprint that needs updating and click on Footprint -> Edit Parameters -> Change Module(s) -> Browse, and select the footprint you made. Press ok in the exchange module window. You should get a message saying that the change was ok. Now click close. The footprint will have been updated. It is a good idea to read the netlist again to ensure that the pads are still connected the way you want them to be.
9. Once you have all the footprints you need, it is time to make the connections.
10. Place and orient the footprints in the approximate way that you want them.
11. Click on the "Add traces/vias" icon on the right, and connect all the pads that should be connected. You will only be able to draw traces between pads if and only if the pads are connected in your schematic. If you need to update your schematic, go back to the schematic window, make any necessary changes, create the netlist again, and read the netlist from the layout window.
12. When drawing traces, click on the pad that you want to start from, then click once for whenever you want to make a 45 degree angle to turn, and click once at the ending pad. KiCad will neither let you cross traces that are on the same level of the board nor let you cross vias. Try to keep traces as short as possible, and it is good practice to only have 45 degree angles.
13. To create a via in order to continue in another level of the board, start a trace and right-click wherever you want to create the via. This will cause the trace to continue on another layer of the board so that you can cross traces that are on other layers.
14. The number of connections remaining to be made is visible below, under "Unconnected". Also, you can use the second icon on the right to click on something and light up everything that should be connected to it.
15. When you have made all the connections and added all the labels that you want, choose the "Edge Cuts" layer and draw the outline for your PCB.
16. Now, click on the icon above with the ladybug to perform a check based on the design rules, and click on start DRC. Fix any errors that appear.

###### Suggestions and Additional Points

* You can change the size of the tracks and the vias by clicking Design Rules -> Design Rules above. You should not make the trace width any smaller than 0.007 inches.
* All the layers are visible on the right. The layer you are currently working on has a blue arrow to its left. To start a trace from another layer simply click on that layer before starting the trace.
* Try to use as few layers as possible, ideally no more than two copper layers, and, whenever possible, keep all components on a single layer. To change the layer of a component, right-click it and click Edit Parameters.
* You can prevent text from appearing in your final design by right-clicking on it, selecting edit and changing the display setting to invisible. You can also change the orientation in this way.

####Acquiring the Gerber Files
1. Click on File -> Plot, choose your output directory, select all the layers that you have used that you want on your board, and click Plot. This will convert your design into the Gerber files needed by the manufacturer.
2. Now click Generate Drill File, choose your output directory, and click drill.
3. You now have all the files that you need to send to your manufacturer to build your PCB.

###### Suggestions and Additional Points

* Advanced Circuits will manufacture a 2-layer PCB for 33$ and a 4-layer PCB for 66$. ([student deal](http://www.4pcb.com/pcb-student-discount.html))
* Before submitting your order, it is a good idea to use the free PCB design file check that Advanced Circuits provides at this [link] (https://www.my4pcb.com/net35/FreeDFMNet/FreeDFMHome.aspx). They will email you back with the results, listing any problems; some problems are permanent and need your attention, while others are automatically fixed.


# Project Specs
A battery charger capable of charging 16-cell battery pack.  More info. to come later.

Sensors should detect
* maximum angular velocity of 9.3 rad/s
* 25 Amps max through the motor (the chip we currently have has a pin-compatible 25 A version.)
* 1/4 degree resolution of rotary sensors
* speeds of 200 rpm coming out of/going into encoders/decoders
* 4g max accelerations

For encoders we will be using the 1800 CPR [E3 encoder](http://www.usdigital.com/products/e3) from US Digital for the magnets and [EC60 flat](http://www.maxonmotorusa.com/medias/sys_master/8800989970462/12_198_EN.pdf) from Maxon Motor.

Maxon Motor Connections:
Hall Effect
Blue Stripe - 5V
            - GND         
            - H1
            - H2
            - H3

Motor Power
Red = A
Black = B
White = C
 
The batteries are the [Tenergy LiFePO4 18650 3.2V 1100mAh Power Cell (Max: 25A)](http://www.all-battery.com/datasheet/30072-0_datasheet.pdf) cell batteries, but our design should accommodate a variety of 18650 cells with different capacities and discharge/charge rates.  The ideal cell battery is the [A123](http://www.batteryspace.com/A123-System-Nanophosphate-LiFePO4-18650-Rechargeable-Cell-3.2V-1100mAh.aspx) 18650 cell, but they are not easy to come by.

# BLDC Motor
* The first 3 pages of this [app note](http://ww1.microchip.com/downloads/en/AppNotes/00857B.pdf) is helpful.  
* More useful information can be found at the Microchip [BLDC page](http://www.microchip.com/pagehandler/en-us/technology/motorcontrol/motortypes/bldc.html).
* BLDC sample code is in the [repo](https://github.com/nxrlab/gibbot/tree/master/PCB/BLDC).  It's called bldc.c.
* Motor modeling and control can be found on the [NU Mechatronics wiki](http://hades.mech.northwestern.edu/index.php/Setup,_Use,_and_Modeling_of_Harmonic_Drive_Motors_with_Junus_Amps).  The motor might be different, but the concepts are the same.

# Main PCB
### Chips (1 A budget, values are taken from datasheet; a few are typical values.)
* Accel x2 (450 uA x2) -- SPI bus + 2 CS
* Gyro x2 (7 mA x2) -- SPI bus + 2 CS
* Magnets x2 (230 mA x2) -- 2 DIO
* H-bridge x3 -- 6 PWM
* Current sensor x3 (11 mA x3) -- 3 AI
* BM (15 mA x3) -- SPI bus + 3 CS
* BC (450 uA x1) -- 3 DIO (ENC, /FLT, /CHRG; could also read IBMON & IIMON => 2 AI, not included in budget)
* Xbee (50 mA x1) -- 1 UART w/ CTS/RTS (essentially 2 UART modules)
* Encoders x3 (450 uA x3) -- SPI bus + 3 CS
* Status LEDs x4 -- 4 DIO pins

### Pin count:
* SPI - 3 pins (CLK/MISO/MOSI) + 10 CS (DIO)
* DIO - 9 (4 LEDs + 2 Magnets + 3 BC)
* AI - 3
* UART - 4 pins
* PWM - 6 pins

**35 total pins + 10 additional = 45**

### Miscellaneous
* Replace PIC32 with dsPIC30F4011 
* Want to use the BM thermistors for the motor, make sure that the battery's wont shut down if it gets too hot.

# Battery Pack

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

# Wishlist
* Data logger