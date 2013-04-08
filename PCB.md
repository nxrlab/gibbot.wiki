## Wishlist
* Data logger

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
* 11 Amps max through the motor
* 1/4 degree resolution of rotary sensors
* speeds of 200 rpm coming out of/going into encoders/decoders
* 4g max accelerations

For encoders we will be using the 1800 CPR [E3 encoder](http://www.usdigital.com/products/e3) from US Digital and the 4096 CPR [MILE encoder](http://www.maxonmotorusa.com/medias/sys_master/8805180440606/12_263_EN.pdf) for the [EC60 flat](http://www.maxonmotorusa.com/medias/sys_master/8800989970462/12_198_EN.pdf) from Maxon Motor.

The batteries are the [A123](http://www.batteryspace.com/A123-System-Nanophosphate-LiFePO4-18650-Rechargeable-Cell-3.2V-1100mAh.aspx) cell batteries, but our design should accommodate a variety of 18650 cells.