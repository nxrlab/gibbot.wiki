# ## Project Specs
# * motor specs 133 rpm, 10 Nm (safety factor 1.5)
# * mass (m) < 5 lbs max per link
# * link length (L): 12'' < L < 18''
# * nominal parameters: a = 0.55, b = 0.28 (a * L is the distance from the elbow joint to the center of mass and b = I/(m*L^2), where I is moment of inertia about center of mass); other options are shown in the plot below.  The red dot is the nominal point.
# * magnet tangential holding force > 40 lbf (note that manufacturers list normal holding force)
# * 14- or 16-cell 18650 Lithium-based batteries: > 15 A continuous discharge, > 1 Ah capacity (optional: > 3 A continuous charge)

# ![plot of acceptable unitless mass and length values](framespec.png)

# ## Parts list
# * [Maxon EC 60  Flat motor](http://www.aviton.spb.ru/files/doc/pdf/maxon/ec_60_flat_en.pdf)
#    * Hall Effect Sensors (Blue Stripe - 5V - GND - H1 - H2 - H3)
#    * Motor Power (Red = A, Black = B, White = C)
#    * [APW Magnets](http://catalog.apwcompany.com/Asset/6489.pdf)
# * [Steel Ball Bearing 1" Shaft Diameter, 2" OD] (http://www.mcmaster.com/#60355k509)
# * [Steel Ball Bearing 5/8" Shaft Diameter,1-1/2"OD](http://www.mcmaster.com/#6383k47/=ow6dhi)
# * Snap Rings:
#    * [Snap Ring 5/8" Shaft Diameter](http://www.mcmaster.com/#97633a230/=oxq0ls)
#    * [Snap Ring 1" Shaft Diameter](http://www.mcmaster.com/#97633a300/=oxq2cg)
#    * [Snap Ring 8mm Shaft Diameter] (http://www.mcmaster.com/#98541a116/=oxq3ka)
#    * [Snap Ring 1.5" Bore Diameter](http://www.mcmaster.com/#99142a540/=oxq4kk)
#    * [Snap Ring 2" Bore Diameter](http://www.mcmaster.com/#99142a590/=oxq5tf)
# * Screws:
#    * [Button Head Screw 10-32 Thread  3/8" Length] (http://www.mcmaster.com/#92949a263/=oxpywy)
#    * [Set Screw M8 35mm Length] (http://www.mcmaster.com/#91390a149/=oxpxnp)   
#    * [Flathead Socket Cap Screw  M4x10] (http://www.mcmaster.com/#91294a190/=oxpt8j)
#    * [Flathead Screw M4x10](http://www.mcmaster.com/#91698a428)
#    * [ Screw 2-56 Thread 7/16" Length](http://www.mcmaster.com/#90272a080)
#    * [Screw 4-40 Thread 1/4" Length](http://www.mcmaster.com/#90272a106)
# * [1800 CPR E3 encoder](http://www.usdigital.com/products/e3)
#    * [3-48 Thread, 1/8" Long Cup Point Set Screw](http://www.mcmaster.com/#91375a089/=osemis) requires [0.050" Hex Key](http://www.mcmaster.com/#7122a13/=oseowd)
#    * [ Nylon Unthreaded Spacer 1/8" OD, 1/4" Length, #2 Screw Size 94639A464](http://www.mcmaster.com/#catalog/119/3228/=osf1d3) for mounting the [slip ring](http://www.slipring.com/Orbex300DataSheet.pdf) to the encoder casing. 
# * Planetary Gear System
#    * 4 x [Planet Gear Ball Bearings 8 mm Shaft Diameter, 12 mm OD](http://www.mcmaster.com/#7804k115/=osevzm)
#    * 1 x Sun Gear [S10T05M020S0508](http://sdp-si.com/ss/pdf/80501032.pdf)
#       * [0.9 mm hex wrench](http://www.mcmaster.com/#7289a32/=pg86fx)
#    * 2 x Moon Gears [S10T05M050S0508](http://sdp-si.com/ss/pdf/80501032.pdf)
#       * [0.9 mm hex wrench](http://www.mcmaster.com/#7289a32/=pg86fx)
#    * 1 x Ring gear [S1E05ZM05S120](http://sdp-si.com/ss/pdf/80501137.PDF)
## Bill of Materials
###Machined Components
Part Number | Name | Raw Material Price | Quantity 
| **Machined Components** | | 
 | Link 1 | | 1 
 | Link 2 | | 1 
 | Magnet mount 1 | | 1 
 | Magnet mount 2 | | 1 
 | Magnet encoder shaft | | 2 
 | Delrin + rubber assembly | | 2 
 | Bridge | | 1 
 | Motor encoder shaft | | 1 

###Purchased Components
Part Number | Name | Price | Quantity | Purchased for v2 Frame
---|---|---|---|---
1 | **Motor Subassembly** | | | 
 | [Maxon EC 60  Flat motor](http://www.aviton.spb.ru/files/doc/pdf/maxon/ec_60_flat_en.pdf) | 1 |  | No 
 | [1800 CPR E3 encoder 5/8" bore](http://www.usdigital.com/products/e3) | 1 |  | No 
 | [Steel Ball Bearing 5/8" Shaft Diameter,1-1/2"OD](http://www.mcmaster.com/#6383k47/=ow6dhi) | 2 |  | No 
 | Sun Gear [S10T05M020S0508](http://sdp-si.com/ss/pdf/80501032.pdf) | 1 |  | No 
 | Moon Gears [S10T05M050S0508](http://sdp-si.com/ss/pdf/80501032.pdf) | 2 |  | No 
 | Ring gear [S1E05ZM05S120](http://sdp-si.com/ss/pdf/80501137.PDF) | 1 |  | No 
 | Moon Gear Ball Bearings [8 mm Shaft Diameter, 12 mm OD](http://www.mcmaster.com/#7804k115/=osevzm) | 4 |  | No 
2 | **Magnet Subassemblies** | | | 
 | [APW 2.37" Magnets](http://catalog.apwcompany.com/Asset/6489.pdf) | 2 |  | No 
 | [Steel Ball Bearing 1" Shaft Diameter, 2" OD] (http://www.mcmaster.com/#60355k509) | 4 |  | No 
 | [1800 CPR E3 encoder __" bore](http://www.usdigital.com/products/e3) | 2 |  | No 
 | [Slip Ring](http://www.slipring.com/Orbex300DataSheet.pdf), 1 high amperage wire, 2 signal wires | 2 |  | No 
 | [Nylon Unthreaded Spacer 1/8" OD, 1/4" Length, #2 Screw Size 94639A464](http://www.mcmaster.com/#catalog/119/3228/=osf1d3) | 6 | | Yes 
3 | **Snap Rings** | | | 
 | [Snap Ring 5/8" Shaft Diameter](http://www.mcmaster.com/#97633a230/=oxq0ls)
 | [Snap Ring 1" Shaft Diameter](http://www.mcmaster.com/#97633a300/=oxq2cg)
 | [Snap Ring 8mm Shaft Diameter] (http://www.mcmaster.com/#98541a116/=oxq3ka)
 | [Snap Ring 1.5" Bore Diameter](http://www.mcmaster.com/#99142a540/=oxq4kk)
 | [Snap Ring 2" Bore Diameter](http://www.mcmaster.com/#99142a590/=oxq5tf)
4 | **Screws** | | | 
 | [Button Head Screw 10-32 Thread  3/8" Length] (http://www.mcmaster.com/#92949a263/=oxpywy)
 | [Set Screw M8 35mm Length] (http://www.mcmaster.com/#91390a149/=oxpxnp)   
 | [Flathead Socket Cap Screw  M4x10] (http://www.mcmaster.com/#91294a190/=oxpt8j)
 | [Flathead Screw M4x10](http://www.mcmaster.com/#91698a428)
 | [Screw 2-56 Thread 7/16" Length](http://www.mcmaster.com/#90272a080)
 | [Screw 4-40 Thread 1/4" Length](http://www.mcmaster.com/#90272a106)
 | [3-48 Thread, 1/8" Long Cup Point Set Screw](http://www.mcmaster.com/#91375a089/=osemis) replacement | 

# ## CAD Drawing
# * Main assembly file: Gibbot_Assm.sldasm. All other parts can be accessed from this assembly file.
# * Inertia_calcs has all the specs of the current version of the Gibbot.

# ![Gibbot Frame](GibbotAssm.png)