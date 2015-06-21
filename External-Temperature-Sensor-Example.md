This page provides instructions for using the external temperature sensor ([MCP9801](http://www.microchip.com/wwwproducts/Devices.aspx?product=MCP9801) from Microchip) with the WAB board and the BLE module attached to the WAB board. The temperature is displayed each second via a UART connection to a PC and/or a bluetooth connection to a cellphone/tablet.

# Contents

* [Using the Example](#using-the-example)
  * [UART to PC](#uart-to-pc)
  * [Bluetooth to Cellphone/Tablet](#bluetooth-to-cellphonetablet)
* [Code Walk-through](#code-walk-through)
  * [Variables](#variables)

# Using the Example

This example can be used with either bluetooth or with UART, each will be explained below.

## UART to PC

To use the example with the UART connection, perform the following steps:

* Compile the [I2C_Temp_Sensor_Demo](https://github.com/SymmetryElectronics/EVK2-WAB/tree/master/ExampleApplications) example for the BLE module from the repository. If you don't know how to compile for the BLE module see the [[Software User Guide]].
* Connect a USB cable from the EVK2 module to the PC.
* Start a serial communication program (gtkterm on linux for example) and set the baud rate to 115200 and the port to the USB port which is connected to the EVK2 module.
* Set the UART switch  (S6) on the WAB board to the middle position (__EV <-> BG__).

The serial communication program should now be displaying the temperature measured by the external temperature sensor. An example image of what this looks like is shown below. You can place a hot/cold object near the sensor and watch the temperature change.

__Note__: Do not use ice as it can melt and cause problems with the electronics.

| ![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TempSensorDemo/Temp.png) |
|:--:|
|Screenshot of the external temperature sensor output example for the WAB board|

__Note__: Depending on the serial communication program you are using, the degree symbol may not appear correctly (as in the example image above).

## Bluetooth to Cellphone/Tablet

# Code Walk-through

## Variables

The global variables used in the Bluegiga BGScript are shown below, along with their purpose.

|Variable|Purpose|
|:------:|:-----:|
|connected| Status of the bluetooth connection |
|ret_written| Number of bytes written from I2C write call |
|ret_result| Result code from I2C read call |
|ret_data_len| Length from I2C read call |
|ret_data_data| Measurement data from I2C read call |
|data1| Temporary variable used for calculations |
|data2| Temporary variable used for calculations |
|a| Tens ASCII variable for the temperature |
|b| Ones ASCII variable for the temperature |
|c| Ones decimal ASCII variable for the temperature |
|d| Tens decimal ASCII variable for the temperature |
|addr| For local BT address |
|tmp| Temporary variable for calculations | 

## Event System Boot Listener

This event is executed when the BLE module is booted (after compilation or when the BLE RESET button (S2) is pressed).  
The event listener gets the local BT address and writes it to the GATT database.  
It then sets the BLE module to advertise and allows pairing so that the device can be connected to.  
A timer is set to cause an interrupt every second so that the temperature can be updated (this can be changed by modifying the first argument of the **hardware_set_soft_timer** function.  
Output is then sent to the UART connection to display that the set up is complete.