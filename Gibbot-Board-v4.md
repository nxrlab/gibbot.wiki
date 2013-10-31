### Changes from v3 ###
* GND connection on plug from Power Board to Secondary Board is not connected to ground plane
* IR LED plugs on main board are backwards
* Holes for MiniFit Jr plugs are too big
* Power and Ground Planes should be labeled
* Test points should be labeled
* Multiple test points are isolated from the planes they should test
* Caps on 48V to 24V converter are backwards
* R1 of resistor divider network for 48V to 24V converter should be 21.7V instead of 9.79V
* More space between boards
* There is no 24V input plug on the main board, in case the power board needed to be cut off
* Condense power board based on smaller inverter size
* Inductor values need to be changed:
   * For 24V circuit a 56uH inductor preforms much better
   * For 12V circuit the datasheet recommends 15uH
   * For 5V circuit the datasheet recommends 6.8uH
   * For 3.3V circuit the datasheet recommends 4.7uH
* For buck converters, make sure the lower feedback resistor is connected directly to the ground on the switcher (see page 16 of LT1375 datasheet). 
* Use larger sized capacitors
* Label switch positions
* Fix GND plane underneath main dsPIC to reduce ground path distance
* Order 10 uF **Tantalum** capacitors
* Mosfet circuits for magnets should be modified so that Mosfet source is connected to ground. 
* Use JST PA connectors instead of JST SH
* Use caps with a higher voltage rating on the 48V buck converter circuit (at least 60V on the input voltage line).
* Mount switches and LEDs directly from the side of the board to the shell of the robot
* Move plugs for magnet control and encoder to top edge of main board
* Remove redundant lower magnet control and encoder plugs on main board
* Move IR LED plug to top and bottom edges of board, reduce to one plug if possible and adjust resistor to deliver appropriate current if LEDs are in series (Vf = 1.7V)
* Motor power should be connected directly to 24V power supply with a switch or jumper wire that can connect it to the unregulated power supply.
* Adjust 48V to 24V buck converter circuit to accomodate battery input voltage around 28V-34V.
* Rearrange Encoder output order to match input order on encoder
* Move 24V and GND output for secondary board to bottom of primary board
* Move SCL and SDA for secondary board to bottom of primary board
* Add pull up resistors to the gates of the magnet control MOSFETS
* Add pull up resistors to SDA and SCL, I2C communication lines for both main and secondary board
* Move magnet power plug to opposite side of the board on secondary board
* Move motor encoder plug to opposite side of the board on secondary board
* Label motor inputs correctly in agreement with Maxon EC 60 Flat datasheet