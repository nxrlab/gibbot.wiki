We'll post more detailed information on the BMS soon.  Useful links are:

[How to choose current based on application](http://liionbms.com/php/wp_balance_current.php).  This links also has other useful information on Li-Ion batteries.

[Selecting resistor in active balancing circuit](http://www.infineon.com/dgdl/Infineon+-+Application+Note+-+Small+Signal+-+Selection+of+the+MOSFET+for+Faster+Balancing+of+Li-Ion+Batteries.pdf?fileId=db3a30433cfb5caa013cfbf079c10255).

Our strategy will be to 1) keep the batteries at the same state of charge (SOC) after each recharge, 2) always be balancing, and 3) select bypass current and resistance based on having 12 hours to balance the batteries (i.e., at night).