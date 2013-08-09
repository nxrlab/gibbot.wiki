The first iteration of the Gibbot Board was intended to fully drive every aspect of the Gibbot except for the battery management circuitry. This includes:  
+ dsPIC33EP512MC806 microprocessor  
+ [AIS3280Q 3 axis accelerometer]  (http://www.st.com/web/en/resource/technical/document/datasheet/CD00289364.pdf)   
+ [A3G425OD 3-axis digital output gyroscope]  (http://www.st.com/web/en/resource/technical/document/datasheet/DM00047823.pdf)  
+ Stepped down supply voltage from 48V to 24V using [LT1976 Buck Converter](http://cds.linear.com/docs/en/datasheet/1074fds.pdf)  
+ Stepped down supply voltage from 24V to 5V using [LT1976-5 Fixed 5V Buck Converter](http://cds.linear.com/docs/en/datasheet/1074fds.pdf)  
+ Stepped down supply voltage from 5V to 3.3V using [TLV1117 Linear Rectifier](http://www.ti.com/lit/ds/slvs561k/slvs561k.pdf)  
+ MOSFET H-bridge circuit for driving the BLDC motor using NPN transistors to drive the MOSFET gates  
+ [ACS716 Current Sensors](www.allegromicro.com/~/media/Files/.../ACS716-Datasheet.ashx) on each of the 3 BLDC output legs  
+ Inputs for 2 1800 CPR, No Index [E3 Encoders](http://www.usdigital.com/products/e3) from US Digital  
+ 5 Debug LED outputs  
+ 6 IR LED outputs  
+ User input button  
+ Reset button  