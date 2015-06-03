* Contents

[[#1-product-overview][1 Product Overview]]  

[[#2-whats-on-the-board][2 What's on the Board]]
 
[[#3-interfaces][3 Interfaces]]
  + [[#3.1-evk2-and-telit-interface-board-connectors][3.1 EVK2 and Telit Interface Board Connectors]]
  + [[#3.2-carrier-board-connector][3.2 Carrier Board Connector]]
  + [[#3.3-uart][3.3 UART]]
  + [[#3.4-usb][3.4 USB]]
  + [[#3.5-bluegiga-external-programmer][3.5 Bluegiga External Programmer]]

[[#4-peripherals][4 Peripherals]]
  + [[#4.1-push-buttons][4.1 Push Buttons]]
  + [[#4.2-potentiometer][4.2 Potentiometer]]
  + [[#4.3-temperature-sensor][4.3 Temperature sensor]]
  + [[#4.4-flash-memory][4.4 Flash memory]]

[[#5-test-points][5 Test points]]

[[#6-schematic][6 Schematic]]

[[#7-references][7 References]]

** 1 Product Overview
This Hardware User Guide will help you to become familiar with the EVK2 WAB and its interfaces. It also explains the different hardware features of the board. This guide only concerns the EVK2 WAB and therefore it does not explain how to assemble the hardware setup with the Telit EVK2 and Bluegiga carrier board. This is covered in the EVK2 WAB Getting Started Guide (Reference [1])

** 2 What's on the Board
** 3 Interfaces
*** 3.1 EVK2 and Telit Interface Board Connectors
Note: See reference [3] for a complete description of the signals on the Telit EVK2 and Interface boards.

*Connectors J1,J3*
|Pin|Signal|Type|Function|
|---|
|1|NC1||Do Not Connect|
|2|TX_Trace|Digital|Output to RS232 or USB level translators|
|3|RX_Trace|Digital|Input from RS232 or USB level translators|
|4|IIC_SDA_HW|Digital|In/Out from/to USB level translators|
|5|GND|DC voltage|Power|
|6|IIC_SCL_HW|Digital|Input from USB level translators|
|7|SSC0_CLK|Digital|Output to USB level translators|
|8|SSC0_MTSR|Digital|In/Out from/to USB level translators|
|9|SSC0_MRST|Digital|In/Out from/to USB level translators|
|10|NC|||
|11|GND|DC voltage|Power|
|12|GND|DC voltage|Power|
|13|GND|DC voltage|Power|
|14|GND|DC voltage|Power|
|15|C109/DCD|Digital|Output to RS232 or USB level translator|
|16|C104/RXD|Digital|Output to RS232 or USB level translator|
|17|C103/TXD|Digital|Input from RS232 or USB level translator|
|18|C108/DTR|Digital|Input from RS232 or USB level translator|
|19|GND|DC voltage|Power|
|20|C107/DSR|Digital|Output to RS232 or USB level translator|
|21|C105/RTS|Digital|Input from RS232 or USB level translator|
|22|C106/CTS|Digital|Output to RS232 or USB level translator|
|23|C125/RING|Digital|Output to RS232 or USB level translator|
|24|NC|||
|25|GND|DC voltage|Power|
|26|GND|DC voltage|Power|
|27|GND|DC voltage|Power|
|28|GND|DC voltage|Power|
|29|EAR_HF+|AC Out voltage|Audio|
|30|EAR_MT-|AC Out voltage|Audio|
|31|EAR_HF-|AC Out voltage|Audio|
|32|EAR_MT+|AC Out voltage|Audio|
|33|AXE|DC voltage|INT/EXT Switching|
|34|MIC_HF-|AC In voltage|Audio|
|35|MIC_MT+|AC In voltage|Audio|
|36|MIC_HF+|AC In voltage|Audio|
|37|MIC_MT-|AC In voltage|Audio|
|38|GND|DC voltage|Power|
|39|GND|DC voltage|Power|
|40|GND|DC voltage|Power|


*** 3.2 Carrier Board Connector
*** 3.3 UART
*** 3.4 USB
*** 3.5 Bluegiga External Programmer

##4 Peripherals
###4.1 Push Buttons
###4.2 Potentiometer
###4.3 Temperature sensor
###4.4 Flash memory

##5 Test points

##6 Schematic

##7 References