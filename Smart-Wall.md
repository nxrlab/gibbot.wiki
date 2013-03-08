The Smart Wall is a wall designed to robustly charge the robot and keep track of the robot's position. To charge the robot, we plan on grabbing the robot with a hook that moves on a rail and then carrying the robot to the charging station.

# Wish List
* Add some sort of (passive) lift mechanism that will elevate the robot up a certain height once the robot comes into contact with the lift and then retract back to its original height.  At the very least we can add a lip to the bottom of the top plate, so that the robot can slide down the plate (by decreasing the voltage across the magnets) if the wall power is not functioning.  Eventually the batteries will die and the robot won't be able to hold onto the wall with its magnets.

# Project Specs
* Robustly charge the robot using wall power; robot should be able to shut itself off while charging.
* Charging circuit must be able to charge robot from either link (SOLVED: [diode bridge](http://en.wikipedia.org/wiki/Diode_bridge))
* Show charge indicator while charging robot
* The wall should expect the robot to get into a general region.  After reaching the desired region, the wall is responsible for charging and not dropping the robot. (SOLVED: the robot will switch between power supplies without involving the PIC32 with [two diodes in parallel](http://www.edn.com/file/25055-54596.pdf).  The magnets stay on while the batteries are charging.  When wall power is achieved, an opto-isolator will interrupt the PIC32.)

# End of term goal
Our goal for the end of the quarter is to be able to sense the robot on the wall and bring it to the charging position. 
# Weekly Schedule
## 2/20
## 2/27 - Have all our necessary parts in
## 3/6 - Be able to pick the gibbot up from a predetermined position and move it to the charging location
## 3/13 - Be able to sense the robot and find its position accordingly 