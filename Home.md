Welcome to the gibbot wiki!

## Smart Wall
We need an alternative form of position sensing for the robot beyond a camera.  An alternative that we believe would work is to wire LEDs (1- or 2-inches apart) on the steel sheet.  The robot would then pick up a pulse-encoded signal from the LED telling the robot where it is.  Constructing the smart wall isn't a problem, it's maintaining it.  If we look at 2-inch spacing, then for a 48 sq. ft. wall we are looking at 1,728 LEDs.  If one burns out, how will an MSI employee find the LED and replace it with ease?  If this problem is intractable because of scaling, can you come up with a better design for a backup sensor that does not rely on conventional wireless communication?

We also need to be able to recharge the robot.  We need to build the charging station consisting of two metal pads, electrically isolated, with a smart charger on the back side of the wall.  The design challenge is in robustly delivering the power to the robot.  A few ideas are:
* the wall has telescoping power leads to reach the robot.
* the robot has two spring-loaded contacts (springs, ball bearings?) to slide along the wall and make contact with the pads.  
* add mechanical magnetic clamps to the two pads to be able to support the weight of the gibbot.
* inductive charging (replace batteries with supercapacitors?)

##Robot Frame
We want to build a larger version of the Gibbot.  The links should be between 12-18 inches long.  Currently, everything is pretty cramped inside the robot and we will need more space if we want to lug around a higher capacity battery.  We are considering using two 22.2 V, 1 lb Li-Po batteries that are 145 x 45 x 35 mm (5.71 x 1.77 x 1.38 in) that can supply up to 45 A continuous current.  This project consists of three very important components:
* motor selection and modeling
* frame design, especially passing power, data, and control signals across the two links
* powering the magnets which have to be attached to the wall while the robot rotates about its pivot point; assume we are using electromagnets.
While you can assume that the robot will have some netting or soft landing material underneath it in the event of a fall, the frame should still be strong.  The robot should be expected to tow up to 10 lbs, including its own frame.  The rest of the weight will come from the batteries, motor, and electronics.  With this load, the motor should be selected so that the robot can still swing uphill.  Is it possible to design a clutch mechanism?  For the winter term, we would like to see a base frame constructed with a motor and magnets fully operational.  We would also like to see the motor have its own PCB module.  The module should have an H-bridge, encoder and current sensing circuitry, and perform simple PID tracking of trajectories.

### Specs:
* motor specs 265 rpm, 20 Nm
* mass (m) < 5 lbs max per link
* link length (L): 12'' < L < 18''
* nominal parameters: a = 0.55, b = 0.28 (a * L is the distance from the elbow joint to the center of mass and b = I/(m*L^2), where I is moment of inertia about center of mass)
* magnet tangential holding force > 40 lbf (note that manufacturers list normal holding force)
* batteries (x2): [LiFePO4 18650 Battery](http://www.batteryspace.com/Customize-LiFePO4-18650-Battery-22.4V-3000-mAh-67.2Wh-7A-rate-2Rx7.aspx)

##Vision System
Build a vision system that can track the robot at all times.  Assuming a steel sheet that is about 6 ft x 8 ft, the camera needs to be calibrated so that it outputs real-world coordinates.  The major components of this project are:
* calibration of a wide-angle lens, which can be fitted with a special color filter
* robust wireless communication (IR, XBee, other)
* robust tracking
The calibration of the camera will involve selecting a camera and calibrating it as well as purchasing a PC to read in and transmit the camera images.  The wireless communication should be a reliable link between the camera and robot.  The vision tracking software should contain a suite of algorithms to track the robot on the wall.  What is the best design that includes as many redundancies as possible?  While the camera is being selected the tracking and communicating can be done with a webcam as a stand-in.

### Specs
* 30 Hz communication rate between PC & PIC (assuming 38400 baud, then >= 160 bytes can be sent each period;  this is more than enough for eight sensors)
* Camera frame rate > 90 fps; we would like the camera to do some internal computations, like path planning, so on a typical swing 64 points can be captured at a 1.4 Hz switching rate.

##Main PCB Design
We would like to get the Gibbot doing gymnastics on the wall.  What can we actually do with the current version of the robot and how can we use what we know about it to guide the next iteration of the robot for the MSI?  This project involves improving upon the existing PCB, for example, better connectors between components, moving the H-bridge onto the actual PCB board, and integration of modules from other groups.  There are various important control and data signals running across the PCB, but the signals are not easily accessible.  The redesign should include breaking out certain signals (e.g., sensors) for easy debugging on an oscilloscope.  We also need a good characterization of the on-board sensors.  How long can we rely on the sensors for tracking the robot before there is too much error accumulation.  The PCB currently has a current sensor, position sensor, gyro, accelerometers, and an XBee onboard.  Are these parts easy to maintain and replace?  Are there better variants out there?  We also want to record data to an external Flash card for data logging and send info back to PC through wireless communication.  When transmitting to the PC, the user should have a way of (securely) controlling the robot remotely and querying it for useful information.

##Electropermanent magnets
Can we design and build a rotary magnet similar to what is in the current Gibbot, but with electropermanent (EP) magnets?  It would have to consume under 16 W and have a holding force in the ballpark of 300 N for the magnet to be a worthwhile replacement to the electromagnet.