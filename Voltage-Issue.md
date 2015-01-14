## Problem
The main control board for the Gibbot will reset sporadically when the robot is swinging. We attempted to better understand the issue and were able to determine three additional characteristics of the issue:
 * The board does not reset if the robot is not swinging. 
 * Resets do not happen at consistent intervals, sometimes the robot resets after 2 swings back-and-forth, sometimes after 10
 * Resets tend to happen at times when the motor torque is higher, such as when the motor is driving against the direction in which lower link is swinging.

##General Circuit Description
![Test](https://raw.github.com/nxrlab/gibbot/master/Documentation/Wiki/Gibbot%20Power%20Path%202.png)
Here are links to download the eagle [schematic](https://github.com/nxrlab/gibbot/blob/master/PCB/Gibbot%20v3/Gibbot%20v3.sch?raw=true), [library](https://github.com/nxrlab/gibbot/blob/master/PCB/Gibbot%20v3/Gibbot.lbr?raw=true) and [board layout](https://github.com/nxrlab/gibbot/blob/master/PCB/Gibbot%20v3/Gibbot%20v3.brd?raw=true).

We observed significant voltage spikes (5V p-p noise on a 5V power line) on each of our voltage lines when the BLDC motor driver circuit is turned on. The main Gibbot control board supplies 5 different voltage levels to the various actuators and chips--48V, 24V, 12V, 5V and 3.3V. The board takes in 48V from an external 8A power supply. This input is directly connected to the MOSFET bridges on the BLDC motor. The 48V is dropped down to 24V by the [LT1074 buck converter](http://cds.linear.com/docs/en/datasheet/1074fds.pdf). The 24V line powers the two magnets. The 24V is then dropped down to 12V and 5V by the [LT3508 buck converter](http://cds.linear.com/docs/en/datasheet/3508fd.pdf). The 12V line powers the [HIP4086](http://www.intersil.com/content/dam/Intersil/documents/an96/an9642.pdf) which drives the BLDC MOSFET bridge. The 5V line powers the encoders and the 3.3V line powers the [dsPIC](http://ww1.microchip.com/downloads/en/DeviceDoc/70616g.pdf), [XBee](https://www.sparkfun.com/datasheets/Wireless/Zigbee/XBee-Datasheet.pdf) and [MPU9150](http://invensense.com/mems/gyro/documents/PS-MPU-9150A-00v4_3.pdf)

## Possible Cause - Voltage Spikes
The voltage spike is correlated with the PWM signal to the motor as shown in Figure 1 below.
![Test](https://raw.github.com/nxrlab/gibbot/master/Documentation/Scope%20Pictures/TEK00012.PNG)

The blue line is the signal on the gate of the high side MOSFET that is being driven for the current state of the commutation sequence, it has been scaled down to 10V/division. The purple and green lines are the voltage on the 48V and 24V lines. As the image shows, there is a high amplitude voltage spike on the rising edge of the PWM signal and a slightly smaller voltage spike on the falling edge of the PWM signal. 

A closeup of the voltage spikes coupled to the rising edge of the PWM signal are shown in Figure 2 below. 
![Test](https://raw.github.com/nxrlab/gibbot/master/Documentation/Scope%20Pictures/TEK00005.PNG)

The purple line is 48V, the green line is 24, yellow is 12V and blue is 5V. All voltages are scaled to 5V/division and vertically offset so that their average value is centered at 0. The plot shows that the maximum peak to peak voltage spike on the 48V line is 16V. The peak to peak voltage on the 24V line is 8V. 

Figure 3 below shows a closeup of the spikes coupled to the falling edge of the PWM signal. 
![Test](https://raw.github.com/nxrlab/gibbot/master/Documentation/Scope%20Pictures/TEK00007.PNG)

The amplitude of the voltage spikes is much lower on the falling edge. 

### Poor board design - ground path

![Ground Path](https://raw.github.com/nxrlab/gibbot/master/Documentation/Wiki/GroundPath.png)

As seen in the image above, the ground path from the BLDC driver MOSFET H-bridge to the ground on the power input passes the ground inputs of the entire board. 

**Solution**

Better separation of ground path between the high di/dt transients caused by the motor and the ground plane for the digital chips could reduce the noise.

### Insufficient buck converter feedback loop design
Both the LT1074 and the LT3508 have an RC network that provides loop compensation as shown in the circuit diagram below from the [LT1074 datasheet](http://cds.linear.com/docs/en/datasheet/1074fds.pdf). The compensation loop is shown connected to the VC pin. 
![LT1074 Sample Circuit](https://raw.github.com/nxrlab/gibbot/master/Documentation/Wiki/LT1074SampleCircuit.png)

The network for the LT1074 has R = 2.7kOhm and C = .01uF. These values were chosen based on a sample circuit provided in the LT1074 datasheet. According to the LT3508 datasheet "A practical approach is to start with one of the circuits in the datasheet this is similar to your application and tune the compensation network to optimize the performance. Stability should then be checked across all operating conditions including load current, input voltage and temperature." Because of the nature of the problem we are seeing these test could be difficult to conduct. 


### Power Supply Voltage Droop
The power supply is only intended to supply up to 8A. According to [the motor datasheet](http://www.aviton.spb.ru/files/doc/pdf/maxon/ec_60_flat_en.pdf) the starting current is 43.8A. During periods of high load, such as when the motor is driving against the direction of motion, it is possible that the motor is trying to sink this amount of current for a brief period of time. This could cause a droop in the power supply that coupled with transients caused by the buck converter design could lead to the oscillations observed on the voltage lines. 

**Solution**

The board will eventually powered by a stack of LiFePO4 rechargeable batteries. According to [the battery datasheet](http://www.all-battery.com/datasheet/30072-0_datasheet.pdf) the batteries have a maximum discharge rate of 25A, which is much closer to the 43.8A required by the motor. It is possible that this problem will not be an issue with the battery powered version of the board. 


### Update
The power spikes are still an issue despite electrically isolating the 5 V and 24 V planes and eliminating the 48 V plane.  This time the isolating DC/DC converter from 24 V to 5 V is being burnt out.  It could be that the motor is trying to draw power from the converter since it does store current in the transformer.  We plan on implementing a [reverse polarity protection circuit](http://provideyourown.com/2012/reverse-polarity-protection-circuits/).