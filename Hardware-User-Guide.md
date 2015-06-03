# Contents

[1 Product Overview](#1-product-overview)  
[2 What's on the Board](#2-whats-on-the-board)  
[3 Interfaces](#3-interfaces)
* [3.1 EVK2 and Telit Interface Board Connectors](#3.1-evk2-and-telit-interface-board-connectors)  
* [3.2 Carrier Board Connector](#3.2-carrier-board-connector)
* [3.3 UART](#3.3-uart)
* [3.4 USB](#3.4-usb)
* [3.5 Bluegiga External Programmer](#3.5-bluegiga-external-programmer)

[4 Peripherals](#4-peripherals)
* [4.1 Push Buttons](#4.1-push-buttons)
* [4.2 Potentiometer](#4.2-potentiometer)
* [4.3 Temperature sensor](#4.3-temperature-sensor)
* [4.4 Flash memory](#4.4-flash-memory)

[5 Test points](#5-test-points)  
[6 Schematic](#6-schematic)  
[7 References](#7-references)  

## 1 Product Overview
This Hardware User Guide will help you to become familiar with the EVK2 WAB and its interfaces. It also explains the different hardware features of the board. This guide only concerns the EVK2 WAB and therefore it does not explain how to assemble the hardware setup with the Telit EVK2 and Bluegiga carrier board. This is covered in the EVK2 WAB Getting Started Guide (Reference [1])

## 2 What's on the Board
## 3 Interfaces
### 3.1 EVK2 and Telit Interface Board Connectors
Note: See reference [3] for a complete description of the signals on the Telit EVK2 and Interface boards.

**Connectors J1,J3**

| Pin | Signal | Type | Function |
|-----|--------|------|----------|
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


***
**Connectors J2,J4**

| Pin | Signal | Type | Function |
|-----|--------|------|----------|
|1|VBATT|DC voltage|Power|
|2|VBATT|DC voltage|Power|
|3|VBATT|DC voltage|Power|
|4|VBATT|DC voltage|Power|
|5|GND|DC voltage|Power|
|6|GND|DC voltage|Power|
|7|GND|DC voltage|Power|
|8|GND|DC voltage|Power|
|9|CHARGE|DC voltage|Power|
|10|CHARGE|DC voltage|Power|
|11|GND|DC voltage|Power|
|12|GND|DC voltage|Power|
|13|GND|DC voltage|Power|
|14|GND|DC voltage|Power|
|15|ON_OFF*|DC voltage|Pull up to VBATT|
|16|NC|||
|17|RESET*|DC voltage|Telit Module Reset|
|18|NC|||
|19|NC|||
|20|NC|||
|21|STAT_LED|Open Collector|Status Indicator LED|
|22|NC|||
|23|NC|||
|24|NC|||
|25|GND|DC voltage|Power|
|26|GND|DC voltage|Power|
|27|GND|DC voltage|Power|
|28|GND|DC voltage|Power|
|29|NC|||
|30|NC|||
|31|SIMIO|3V Only|SIM Data I/O|
|32|SIMCLK|Digital Signal|SIM Clock|
|33|SIMRST|DC voltage|SIM Reset|
|34|SIMVCC|DC voltage|SIM Power|
|35|SIMIN|DC voltage|SIM inside detector|
|36|NC|||
|37|NC|||
|38|GND|DC voltage|Power|
|39|GND|DC voltage|Power|
|40|GND|DC voltage|Power|

### 3.2 Carrier Board Connector
Note: The BLE Carrier Boards are designed by Bluegiga, a Silicon Labs company. For further information on these boards, see reference [4].

**Connectors J5**

| Pin | Signal | Type | Function |
|-----|--------|------|----------|
|1|CTS|Digital|UART|
|2|GND|DC voltage|Power|
|3|RTS|Digital|UART|
|4|I2C_SDA|Digital||
|5|TX|Digital|UART (WAB <- Carrier)|
|6|I2C_SCLK|Digital||
|7|RX|Digital|UART (WAB -> Carrier)|
|8|GND|DC voltage|Power|
|9|NC|||
|10|USB_D+|Digital||
|11|SPI_CLK|Digital||
|12|USB_D-|Digital||
|13|SPI_MISO|Digital||
|14|GND|DC voltage|Power|
|15|SPI_MOSI|Digital||
|16|NC|||
|17|EXT_FLASH|Digital||
|18|NC|||
|19|USB_PUP|Digital||
|20|NC|||
|21|FLASH_CS|Digital||
|22|NC|||
|23|DTR|Digital||
|24|NC|||
|25|NC|||
|26|NC|||
|27|POT|Analog|Analog voltage to ADC
|28|NC||
|29|BUTTON_1|Digital|Button to Digital Input
|30|NC||
|31|BUTTON_2|Digital|Button to Digital Input
|32|NC||
|33|BUTTON_3|Digital|Button to Digital Input
|34|USB_VBUS|Digital|USB bus voltage
|35|PROG_DD|Digital|
|36|RESET|Digital|Button to Carrier Reset
|37|PROG_DC|Digital|
|38|GND|DC voltage|Power
|39|VDD|DC voltage|Power
|40|VDD|DC voltage|Power

### 3.3 UART
The diagram below shows how the Wireless Add-on Board routs UART signals between the Telit EVK2, Telit Interface board and Bluegiga modules. A variety of routing options are possible. The default configuration is number 4, where the Bluegiga module is connected to the Telit via UART. In the default configuration, the UART signals cannot be routed through the EVK2, so neither option 1 or 2 is possible. In the default configuration, either the BLE or the Telit module can be used as the host.



### 3.4 USB
### 3.5 Bluegiga External Programmer

## 4 Peripherals
### 4.1 Push Buttons
### 4.2 Potentiometer
### 4.3 Temperature sensor
### 4.4 Flash memory

## 5 Test points

## 6 Schematic

## 7 References