A pdf version of this hardware guide is available here: --TBD--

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
[7 Errata](#7-errata)  
[8 References](#8-references)  

## 1 Product Overview
This Hardware User Guide will help you to become familiar with the EVK2 WAB and its interfaces. It also explains the different hardware features of the board. This guide only concerns the EVK2 WAB and therefore it does not explain how to assemble the hardware setup with the Telit EVK2 and Bluegiga carrier board. This is covered in the EVK2 WAB Getting Started Guide (Reference [1])

## 2 What's on the Board

![What's on the board](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/Board_Features.jpg)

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

**Connector J5**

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

**Connecting the Carrier Board**  
The picture below shows the correct orientation for connecting the carrier board to the EVK2 WAB.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/BLE%20Mount.jpg|width=400px]]

### 3.3 UART
The diagram below shows how the Wireless Add-on Board routs UART signals between the Telit EVK2, Telit Interface board and Bluegiga modules. A variety of routing options are possible. The default configuration is number 4, where the Bluegiga module is connected to the Telit via UART. In the default configuration, the UART signals cannot be routed through the EVK2, so neither option 1 or 2 is possible. In the default configuration, either the BLE or the Telit module can be used as the host. The following UART signals are used: TX, RX, CTS, RTS. The Telit module’s DTR line can also be connected either to the EVK2 or to a GPIO pin on the Bluegiga module.

![UART Comms Block Diagram](https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/UART%20Comms%20block%20diagram.png)

**Select EVK2 communication option**  
Note: 1 and 2 are mutually exclusive options.  
Note: If the Telit module is connected to the BLE (4), 1 and 2 will have no effect.

|#|Description|
|-----|--------|
|1|Move jumpers to “USB” position on EVK2. This connects the external Type B USB port to a USB-to-UART converter on the EVK2. Communication with the Telit module or Bluegiga module will still be via UART internally, but connected to PC via USB connector.|
|2|Move jumpers to “RS232” position on EVK2|

![EVK2 UART Options](https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/EVK2%20UART%20options.png)

**Select WAB communication option**  
Note: 3, 4 and 5 are mutually exclusive options.


|#|Description|
|-----|--------|
|3|Move the UART switch to the “EV <–> TE” position|
|4|Move the UART switch to the “TE <–> BG” position (Default). In this position the RS232 and USB ports on the EVK2 board are not connected to anything and should be left unconnected. To connect a PC to the Telit module in this configuration, use the mini USB port on the Telit Interface board.|
|5|Move the UART switch to the “EV <–> BG” position| 

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/UART%20Switch.jpg|width=210px]]

**Telit DTR line**

The Telit module’s DTR line can be connected either to the EVK2 or to GPIO P1_6 of the Bluegiga module. This line can be used to put the Telit module into power saving mode. In the “TEL <-> BLE” position, the jumper connects the DTR line of the Telit module to the Bluegiga BLE module’s GPIO 1_6 pin. In the “TEL <-> EVK2” position the Telit module’s DTR line is connected to the EVK2 board’s UART, with can be accessed through the RS232 port. The jumper positions are shown below.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/DTR.png]]

### 3.4 USB
The WAB features a mini USB connector which can be used to connect an external host directly to the Bluegiga module’s USB interface. This USB port can only be used as a host interface to the BLE module. It cannot be used to connect peripheral devices to the BLE module. The USB interface is supported by the following Bluegiga modules:

* BLE112

Please see the EVK2 WAB Software User Guide (Reference [2) for an example on how to use this interface.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/USB%20connector.jpg|width=200px]]

### 3.5 Bluegiga External Programmer
This connector allows the user to update the firmware on the Bluegiga module using an external programmer. The external programmer is not supplied with the WAB kit, since there are other methods available to update the Bluegiga module firmware. These include using the UART, USB or over the air. For examples on updating the Bluegiga module firmware please see the EVK2 WAB Software Guide (Reference [2]). The following external programming devices can be used with this kit:

* The Bluegiga DKBLE board, available here: [http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50102](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50102&utm_source=github&utm_medium=wiki&utm_term=dkble&utm_content=pplink&utm_campaign=github_evk2)
* The Texas Instruments CC Debugger available here: http://www.ti.com/tool/cc-debugger

Note: The programming connector is not shrouded, so there are two possible orientations in which the female connector of the programmer can be inserted. If your programmer does not pick up the Bluegiga module, try turning the connector around. This will not cause any damage to the parts.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/Ext%20prog%20connector.jpg|width=200px]]

## 4 Peripherals
### 4.1 Push Buttons
The board is fitted with 4 push buttons, which are connected to the Bluegiga carrier board as follows:

|Part number|Button label|Carrier Board connection|
|-----------|------------|------------------------|
|S2|BLE_RESET|RESET|
|S3|P0_0|P0_0 GPIO|
|S4|P0_1|P0_1 GPIO|
|S5|P2_0|P2_0 GPIO|

Button S2 is a dedicated reset button for the Bluegiga BLE module. Buttons S3, S4 and S5 are connected to GPIO pins on the BLE module and can be configured by the module firmware. The buttons are Normally Open and when pressed pull the respective GPIO pin low. 

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/Buttons.jpg|width=150px]]

### 4.2 Potentiometer
Bluegiga BLE modules feature an onboard analog to digital converter (ADC). For specifications on the ADC please consult the relevant Bluegiga module datasheet. A potentiometer (R8) is connected to a simple OpAmp buffer to provide a variable input voltage to the ADC for testing.  In order to use the potentiometer circuit, the switch labeled “POT” (S1) should be set to the “ON” position as shown below. The potentiometer is located in the top left corner of the board. It has a low accuracy and should not be used for applications where precise control of the ADC value is desired.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/POT.png]]

### 4.3 Temperature sensor
The EVK2 WAB has the following high accuracy temperature sensor connected to the BLE module I2C interface:
* Microchip MCP9801-M/SN

This sensor can be used to exercise the I2C interface of the Bluegiga module. It can be used only with the following Bluegiga carrier boards
* BLE113 carrier board
* BLE113-256 carrier board
* BLE121LR carrier board

The BLE112 carrier board can NOT use the temperature sensor. This is because the BLE112 module uses pins 23 and 25 of the carrier board for its I2C function. Pin 23 is used to control the Telit module DTR line on the EVK2 WAB. The other BLE carrier boards all use pins 4 and 6 of the carrier board for their I2C implementation.

### 4.4 Flash memory
A 2Mbit AMIC flash memory IC is connected to the SPI interface of the Bluegiga module. The purpose of this memory is to allow the user to perform over the air firmware updates to the Bluegiga module. The following flash memory part is used:
* AMIC A25L020M-F
* It is available here: [http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=43645](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=43645&utm_source=github&utm_medium=wiki&utm_term=amic_a25l020mf&utm_content=pplink&utm_campaign=github_evk2)

To use the flash memory, the switch labeled “EXT FLASH” should be set to the “ON” position as shown in the picture below.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Hardware%20Guide%20Images/Ext%20Flash%20Switch.jpg|width=120px]]

## 5 Test points
On the right edge of the board is a pin header with 24 test points. The signal names are included on the silkscreen.

**Part number: JP1**

|Pin|Label|Description|
|---|-----|-----------|
|1|VCC_3.7|3.7V power from EVK2
|2|VDD_3.3|3.3V power from EVK2
|3|VBUS|USB bus voltage
|4|TEL_DTR|UART DTR line from Telit module
|5|BLE_DTR|UART DTR line from BLE module
|6|EVK_DTR|UART DTR line from EVK2 board
|7|EVK_RXD|UART RX line from EVK2 board
|8|EVK_RTS|UART RTS line from EVK2 board
|9|EVK_TX|UART TX line from EVK2 board
|10|EVK_CTS|UART CTS line from EVK2 board
|11|BLE_RX|UART RX line from BLE module
|12|BLE_RTS|UART RTS line from BLE module
|13|BLE_TX|UART TX line from BLE module
|14|BLE_CTS|UART CTS line from BLE module
|15|TEL_RX|UART RX line from Telit module
|16|TEL_RTS|UART RTS line from Telit module
|17|TEL_TX|UART TX line from Telit module
|18|TEL_CTS|UART CTS line from Telit module
|19|BUTTON_1|S3 connection to P0_0 GPIO on BLE module
|20|BUTTON_2|S4 connection to P0_1 GPIO on BLE module
|21|BUTTON_3|S5 connection to P2_0 GPIO on BLE module
|22|BLE_RESET|S2 connection to RESET on BLE module
|23|GND|Ground power line from EVK2
|24|GND|Ground power line from EVK2

## 6 Schematic
[[EVK2 WAB r1.0 Schematic.pdf|https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Documents/EVK2%20WAB%20r1.0%20Schematic.pdf]]

## 7 Errata
All known hardware issues are listed below:

**EVK2 WAB rev 1.0**

|Date|Hardware issue|
|----|--------------|
|06/04/2015|None|

## 8 References
[1]   [[Symmetry EVK2 WAB Getting Started Guide|Getting-started-guide]]  
[2]   [[Symmetry EVK2 WAB Software User Guide|Software-user-guide]]   
[3]   Telit EVK2 User Guide, available from www.telit.com  
[4]   Bluegiga DKBLE User Guide, available from www.bluegiga.com  