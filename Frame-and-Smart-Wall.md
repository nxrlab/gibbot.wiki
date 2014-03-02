## Project Specs
* motor specs 133 rpm, 10 Nm (safety factor 1.5)
* mass (m) < 5 lbs max per link
* link length (L): 12'' < L < 18''
* nominal parameters: a = 0.55, b = 0.28 (a * L is the distance from the elbow joint to the center of mass and b = I/(m*L^2), where I is moment of inertia about center of mass); other options are shown in the plot below.  The red dot is the nominal point.
* magnet tangential holding force > 40 lbf (note that manufacturers list normal holding force)
* 14- or 16-cell 18650 Lithium-based batteries: > 15 A continuous discharge, > 1 Ah capacity (optional: > 3 A continuous charge)

![plot of acceptable unitless mass and length values](framespec.png)

## Bill of Materials
###Machined Components
Part Number | Name | Raw Material | Raw Material Price | Quantity 
---|---|---|---|---
 | Link 1 | 2x [2" x 4" x 2' ABS](http://www.mcmaster.com/#8712k311/=q92s4m)| $98.50 | 1 
 | Link 2 | 2x [2" x 4" x 2' ABS](http://www.mcmaster.com/#8712k311/=q92s4m)| $98.50 | 1 
 | Magnet mount 1 | [3" DIA x 6"](http://www.mcmaster.com/#8974K82)| $31.89 | 1 
 | Magnet mount 2 | [3" DIA x 6"](http://www.mcmaster.com/#8974K82)| $31.89 | 1 
 | Magnet encoder shaft | 2x [5/8" DIA x 6"](http://www.mcmaster.com/#8974K48) | $2.51 | 2 
 | Delrin + rubber assembly | | 2 
 |  * Neoprene | | $23.38 | 1
 |  * Delrin Rod
 | Bridge | | | 1 
 | Motor encoder shaft | | | 1 

###Purchased Components
Part Number | Name | Price | Quantity | Purchased for v2 Frame
---|---|---|---|---
1 | **Motor Subassembly** | | | 
1.1 | [Maxon EC 60  Flat motor](http://www.aviton.spb.ru/files/doc/pdf/maxon/ec_60_flat_en.pdf) | $313.55 | 1 | No 
 | [1800 CPR E3 encoder 5/8" bore](http://www.usdigital.com/products/e3) | $91.90 | 1 | No 
 | [Steel Ball Bearing 5/8" Shaft Diameter,1-1/2"OD](http://www.mcmaster.com/#6383k47/=ow6dhi) | $6.48 | 1 | No 
 | [S10T05M020S0508](http://sdp-si.com/ss/pdf/80501032.pdf) - Sun Gear | $15.41 | 1 | No 
 | [S10T05M050S0508](http://sdp-si.com/ss/pdf/80501032.pdf) - Moon Gears| $19.53 | 2 | No 
 | [S1E05ZM05S120](http://sdp-si.com/ss/pdf/80501137.PDF) - Ring gear | $50.63 | 1 | No 
 | [8 mm Shaft Diameter, 12 mm OD](http://www.mcmaster.com/#7804k115/=osevzm) - Moon Gear Ball Bearings | $7.21 | 4 | No 
2 | **Magnet Subassemblies** | | | 
 | [APW EM-237-24-212 Magnets](http://catalog.apwcompany.com/Asset/6489.pdf) | $61.49 | 2 | No 
 | [Steel Ball Bearing 1" Shaft Diameter, 2" OD] (http://www.mcmaster.com/#60355k509) | $10.41 | 4 | No 
 | [1800 CPR E3 encoder __" bore](http://www.usdigital.com/products/e3) | $91.90 | 2 | No 
 | [Orbex 312M1-0600 Slip Ring](http://www.slipring.com/Orbex300DataSheet.pdf), modified from 312M1-0300 | $61.00 | 2 | No 
 | [Nylon Unthreaded Spacer 1/8" OD, 1/4" Length, #2 Screw Size 94639A464](http://www.mcmaster.com/#catalog/119/3228/=osf1d3) Possibly switch to 5/16" or 3/8" length | $6.13 /25 | 6 | Yes 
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
 | **Total Price** | **$1016.29**
5 | **Cover** | | |
 | [Optitrack LED markers](http://www.naturalpoint.com/optitrack/products/suits-markers/) | $20 / 10 | 6 | Yes 

## Additional Part Information
* [Maxon EC 60  Flat motor](http://www.aviton.spb.ru/files/doc/pdf/maxon/ec_60_flat_en.pdf) Wiring:
   * Hall Effect Sensors (Blue Stripe - 5V - GND - H1 - H2 - H3)
   * Motor Power (Red = A, Black = B, White = C)
*  Sun Gear [S10T05M020S0508](http://sdp-si.com/ss/pdf/80501032.pdf) and Moon Gears [S10T05M050S0508](http://sdp-si.com/ss/pdf/80501032.pdf) require a [0.9 mm hex wrench](http://www.mcmaster.com/#7289a32/=pg86fx)
* [3-48 Thread, 1/8" Long Cup Point Set Screw](http://www.mcmaster.com/#91375a089/=osemis) in encoder assembly requires [0.050" Hex Key](http://www.mcmaster.com/#7122a13/=oseowd)

## CAD Drawing
* Main assembly file: Gibbot_Assm.sldasm. All other parts can be accessed from this assembly file.
* Inertia_calcs has all the specs of the current version of the Gibbot.

![Gibbot Frame](GibbotAssm.png)