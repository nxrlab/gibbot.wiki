## Project Specs
* motor specs 133 rpm, 10 Nm (safety factor 1.5)
* mass (m) < 5 lbs max per link
* link length (L): 12'' < L < 18''
* nominal parameters: a = 0.55, b = 0.28 (a * L is the distance from the elbow joint to the center of mass and b = I/(m*L^2), where I is moment of inertia about center of mass); other options are shown in the plot below.  The red dot is the nominal point.
* magnet tangential holding force > 40 lbf (note that manufacturers list normal holding force)
* 14- or 16-cell 18650 Lithium-based batteries: > 15 A continuous discharge, > 1 Ah capacity (optional: > 3 A continuous charge)

![plot of acceptable unitless mass and length values](framespec.png)

## Wish list
* Heat sink motor to extend continuous region.

## Parts list
* [EC 60 Maxon motor](http://www.maxonmotorusa.com/medias/sys_master/8800989970462/12_198_EN.pdf)
   * Hall Effect Sensors (Blue Stripe - 5V - GND - H1 - H2 - H3)
   * Motor Power (Red = A, Black = B, White = C)
* [Flathead Screw M4x10](http://www.mcmaster.com/#91698a428)
* [APW Magnets](http://catalog.apwcompany.com/Asset/6489.pdf)
* [Steel Ball Bearing 1" Shaft Diameter, 2" OD] (http://www.mcmaster.com/#60355k509)
* [Steel Ball Bearing 5/8" Shaft Diameter,1-1/2"OD](http://www.mcmaster.com/#6383k47/=ow6dhi)
* [ Screw 2-56 Thread 7/16" Length](http://www.mcmaster.com/#90272a080)
* [Screw 4-40 Thread 1/4" Length](http://www.mcmaster.com/#90272a106)
* [1800 CPR E3 encoder](http://www.usdigital.com/products/e3)
   * [3-48 Thread, 1/8" Long Cup Point Set Screw](http://www.mcmaster.com/#91375a089/=osemis) requires [0.050" Hex Key](http://www.mcmaster.com/#7122a13/=oseowd)
   * [ Nylon Unthreaded Spacer 1/8" OD, 1/4" Length, #2 Screw Size 94639A464](http://www.mcmaster.com/#catalog/119/3228/=osf1d3) for mounting the [slip ring](http://www.slipring.com/Orbex300DataSheet.pdf) to the encoder casing. 
* Planetary Gear System
   * 4 [Planet Gear Ball Bearings 8 mm Shaft Diameter, 12 mm OD](http://www.mcmaster.com/#7804k115/=osevzm)

## CAD Drawing
* Main assembly file: Gibbot_Assm.sldasm. All other parts can be accessed from this assembly file.
* Inertia_calcs has all the specs of the current version of the Gibbot.

![Gibbot Frame](GibbotAssm.png)