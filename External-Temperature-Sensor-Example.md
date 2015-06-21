This page provides instructions for using the external temperature sensor ([MCP9801](http://www.microchip.com/wwwproducts/Devices.aspx?product=MCP9801) from Microchip) with the WAB board and the BLE module attached to the WAB board. The temperature is displayed each second via a UART connection to a PC and/or a bluetooth connection to a cellphone/tablet.

# Contents

* [Using the Example](#using-the-example)
  * [UART to PC](#uart-to-pc)
  * [Bluetooth to Cellphone/Tablet](#bluetooth-to-cellphonetablet)
* [Code Walk-through](#code-walk-through)

# Using the Example

This example can be used with either bluetooth or with UART, each will be explained below.

## UART to PC

To use the example with the UART connection, perform the following steps:

* Compile the [I2C_Temp_Sensor_Demo](https://github.com/SymmetryElectronics/EVK2-WAB/tree/master/ExampleApplications) example for the BLE module from the repository. If you don't know how to compile for the BLE module see the [[Software User Guide]].
 

| ![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TempSensorDemo/Temp.png) |
|:--:|
|Screenshot of the external temperature sensor output example for the WAB board|

__Note__: Depending on the serial communication program you are using, the degree symbol may not appear correctly (as in the example image above).

## Bluetooth to Cellphone/Tablet

# Code Walk-through