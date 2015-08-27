This page provides instructions for using the external temperature sensor ([MCP9801](http://www.microchip.com/wwwproducts/Devices.aspx?product=MCP9801) from Microchip) with the WAB board and the BLE module attached to the WAB board. The temperature is displayed each second via a UART connection to a PC and/or a bluetooth connection to a cellphone/tablet.

# Contents

* [Using the Example](#using-the-example)
  * [UART to PC](#uart-to-pc)
  * [Bluetooth to Cellphone/Tablet](#bluetooth-to-cellphonetablet)
* [Code Walk-through](#code-walk-through)
  * [Variables](#variables)
  * [Event : System Boot Listener](#event-system-boot-listener)
  * [Event : Hardware Soft Timer](#event-hardware-soft-timer)
    * [Temp Sensor Configuration](#configuration)
    * [Reading and Displaying Temperature](#reading-and-displaying)
  * [Event : Connection Disconnected](#event-connection-disconnected)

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

The example can also be used with an iOS/Android device for viewing the temperature. Download the __nRF Toolbox__ App from the App for or Play store. 

To use the example with the app:

* Compile the [I2C_Temp_Sensor_Demo](https://github.com/SymmetryElectronics/EVK2-WAB/tree/master/ExampleApplications) example for the BLE module from the repository. If you don't know how to compile for the BLE module see the [[Software User Guide]]. This will start the example on the BLE module.
* Start the nRF Toolbox app on the cellphone/tablet you are using.
* Select the __HTM__ option in the app.
* Select __CONNECT__ and choose the __DKBLE113 THERMOMETER__ service to connect to the BLE module.
* The app should then connect to the BLE module and display the temperature of the MCP9801 temperature sensor on the EVK2 WAB.

Screenshots of iOS/Android devices running the app are shown below:

| iOS Device | Android Device |
|:--:|:--:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TempSensorDemo/nRFiOS.PNG|width=300px]] | [[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TempSensorDemo/nRFAndroid.png|width=300px]] |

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

This event is executed when the BLE module is booted (after compilation or when the BLE RESET button (S2) is pressed). The event listener gets the local BT address and writes it to the GATT database. It then sets the BLE module to advertise and allows pairing so that the device can be connected to.
A timer is set to cause an interrupt every second so that the temperature can be updated (this can be changed by modifying the first argument of the **hardware_set_soft_timer** function.
Output is then sent to the UART connection to display that the set up is complete.

```python
event system_boot(major, minor, patch, build, ll_version, protocol, hw)
	
    # Get local BT address
    call system_address_get( )( addr( 0 : 6 ) )
	
    # Write BT address to DI service serial number string
    call attributes_write( xgatt_dis_2a25, 0, 6, addr( 0 : 5) )

    # Set device to advertisement mode and allow undirected connections
    call gap_set_mode( gap_general_discoverable, gap_undirected_connectable )
	
    # Allow pairing
    call sm_set_bondable_mode( 1 )
	
    # Set timer to periodically create an interrupt with interval of 1s
    call hardware_set_soft_timer( 32768, 0, 0 )

    # DEBUG UART OUTPUT: welcome message
    call system_endpoint_tx( system_endpoint_uart1, 27, "\r\n=======================\r\n" )
    call system_endpoint_tx( system_endpoint_uart1, 28, "I2C Temperature test ready\r\n" )	
end
```

## Event Hardware Soft Timer

The I2C address to use for the temperature sensor is set in hardware by the WAB and is 1001000 (binary), or 90 (hex). 

###Configuration

First the temperature sensor is configured. Page 18 of the datasheet for the MCP9801 explains the configuration. The configuration address is 00000001 (binary) or 01 (hex). We want to use 12 bits which means bits 5 and 6 must be high and we must write 0110000 (binary) or 60 (hex) to the configuration address. The temperature sensor is then configured to use 12 bits.

### Reading and Displaying

Once the temperature sensor has been configured, it can be read from. This process is explained on page 17 of the MCP9801 datasheet. First 0000000 (binary) is written to the MCP9801 to tell it what we want the ambient temperature. Then 2 bytes are read from the MCP which are the 12 bits representing the temperature. As they are 12 bits, they are converted to an integer, and then stored as a float. The float result is then written to the GATT database so that it can be seen on the device connected via bluetooth. The float results is then converted to ASCII so that is can be sent over UART and displayed on the PC's serial communication program. 

```python
event hardware_soft_timer(handle)
        
	# Set up the temp sensor to 12 bit resolution
	call hardware_i2c_write( $90, 1, 2, "\x01\x60" )( ret_written )
		
	# Read Temperature
	call hardware_i2c_write( $90, 1, 1, "\x00" )( ret_written )
    call hardware_i2c_read( $90, 1, 2 ) (ret_result, ret_data_len, ret_data_data( 0 : ret_data_len ) )
 
	# Convert Temp to integer * 10
	data1 = ret_data_data( 0 : 1 ) * 100
	data2 = (ret_data_data( 1 : 1 ) >> 4) * 100 / 16

	# Add data components
	data1 = data1 + data2
		
	# Set as float
	tmp( 1 : 4 ) = float( data1, -2 )
		
	# Write the temperature information to the GATT database
	call attributes_write( xgatt_htm_2a1c, 0, 5, tmp( 0 : 5 ) )
		
	# Extract decimals from (integer * 100) format		# 24.86 (example)
	a = (data1 / 1000)								    # 2X.X
	b = (data1 / 100) - (a*10)						    # X4.X
	c = (data1 / 10)  - (a*100) - (b*10)		 	    # XX.8
	d = (data1)		  - (a*1000)- (b*100) - c*10	    # XX.X6
		
	# Convert to ASCII for display via UART
	string( 0 : 1 ) = a + 48
	string( 1 : 1 ) = b + 48
	string( 2 : 1 ) = "."
	string( 3 : 1 ) = c + 48
	string( 4 : 1 ) = d + 48
	string( 5 : 1 ) = " "
	string( 6 : 1 ) = 248		# degree symbol
	string( 7 : 1 ) = "C"
		
	call system_endpoint_tx( system_endpoint_uart1, 6, "Temp: " )
	call system_endpoint_tx( system_endpoint_uart1, 8, string( 0 : 8 ) )
	call system_endpoint_tx( system_endpoint_uart1, 4, "\r\n\r\n" )
end
```

## Event Connection Disconnected

This event is executed if the connection to the bluetooth device (cellphone/tablet) is lost. The BLE module is then set to start advertising again so that the connection can be re-established.

```python
event connection_disconnected(handle, result)
    # In case of disconnect, return to advertisement mode
    call gap_set_mode( gap_general_discoverable,gap_undirected_connectable )
end
```