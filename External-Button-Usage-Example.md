This page explains the external buttons example for the EVK WAB. Each time S3 or S4 is pushed a message is sent from the BLE module connected to the WAB to the PC overt UART to say that a button has been pressed.

# Contents 

* [Using the Example](#using-the-example)  
  * [Compiling](#compiling-code)
  * [WAB Setup](#wab-setup)
  * [Running the Example](#running-the-example)
* [Code Walk-through](#code-walk-through)
  * [Variables](#variables)
  * [Event : System Boot Listener](#event-system-boot-listener)
  * [Event : Hardware IO Port Status](#event-hardware-io-port-status)

# Using the Example

## Compiling Code

Download the BLE code for this example from the repository at [Buttons Code](https://github.com/SymmetryElectronics/EVK2-WAB). The code is in the **ExampleApplications** folder.

Compile the code using the BLE SW Update tool, see the [Software User Guide - Upload BG Script]( https://github.com/SymmetryElectronics/EVK2-WAB/wiki/Software-User-Guide#upload-bg-script-to-ble-module) for how to compile and upload to BLE modules.

## WAB setup

The set up of the WAB for this example is simple since only the UART interface is used. 
 
Set the UART switch (S6) to the middle position, in line with the **EV <-> BG** message so that the UART communication is between the EVK2 and BLE modules. 

Connect the USB port on the EVK2 module to the PC to allow for serial communication.

Open any serial communication program and set the baud rate to __115200__, which is what the BLE module is set to use.

## Running the Example 

Once the above two steps are complete the example can be run. The example would have started running right after it is loaded to the BLE module. Simply press button S3 or S4 on the WAB and the serial communication program should receive a __"Button Pressed"__ message from the BLE module. An example image is shown below.

|![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/ButtonsDemo/Buttons.png)|
|:------------------------------------------------------------:|
|Serial Communication Program screen after a button is pressed|

# Code Walk-through 

## Variables

The is only one global variable used for this example, its purpose is shown below.

|Variable|Puspose|
|:------:|:-----:|
|message|Buffer that holds the message to send over UART|

## Event System Boot Listener

This event is executed when the BLE module boots. First PINS 0 and 1 from PORT 0 are set to inputs, as these are the pins on the BLE module which are connected to S3 and S4. S5 is connected to PORT 2, which cannot be configured to enable interrupts, hence it is not used for this example. Watermarks are then disabled so no interrupts can be triggered from the UART RX or TX.

```python 
event system_boot(major, minor, patch, build, ll_version, protocol_version, hw)
	
    # Enable IO interrupts from PORT 0 PINs 0 and 1 
    # which are S3 and S4 on the WAB, respectively
    call hardware_io_port_config_irq( 0, $3, 0 )

    # Disable watermarks
    call system_endpoint_set_watermarks( 5, 0, 0 )
end
```

## Event Hardware IO Port Status

This event is executed each time S3 or S4 on the EVK WAB is pressed.  
The event listener checks that PORT 0 caused the interrupt. If it did then the __message__ buffer is set to hold the string __"BUTTON PRESSED"__, otherwise it is set to an empty string. The message is then sent over UART to the PC.

```python
event hardware_io_port_status(delta, port, irq, state)

	# Check that PORT 0 caused the interrupt
	if port = 0 then 
            # Set message buffer
            message( 0 : 16 ) = "BUTTON PRESSED\n\r"
        else 
            # Set message buffer to empty
            message( 0 : 16 ) = "                "
	end if 

	# Send the message over uart (uart 1 as per hardware settings)
	call system_endpoint_tx( 5, 16, message( 0 : 16 ) )
end
```