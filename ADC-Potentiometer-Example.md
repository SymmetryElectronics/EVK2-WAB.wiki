This page explains the ADC-Potentiometer demo for the EVK WAB. The ADC is used to read a voltage which is changed by the pot. The source code for the example cane be found in the repository at [ADC-Potentiometer Example Code](https://github.com/SymmetryElectronics/EVK2-WAB/tree/master/ExampleApplications/ADC_Potentiometer_Demo).

__Note__: It would be useful to have the Bluegiga API if you don't already have it. The latest version can be found at [Bluegiga Software](https://www.bluegiga.com/en-US/products/software-bluegiga-bluetooth-smart/)

#Contents

* [Using the Example](#using-the-example)
* [Code Walk-through](#code-walk-through)
  * [Variables](#variables)
  * [Event : System Boot Listener](#event-system-boot-listener)
  * [Event : Hardware Soft Timer](#event-hardware-soft-timer)
  * [Event : Hardware ADC Result](#event-hardware-adc-result)

# Using The Example

This example uses the __potentiometer__ and __UART__ interface on the WAB. Before running the example, perform the following setup:

* Check that the UART switch (S?) is set to the middle position for __EVK <-> BLE__ communication.
* Check the POT switch (S) is set to __ON__.
* Connect the USB port on the green EVK2 module to the PC, open any terminal program and change the settings appropriately. (The example image below uses the USB1 with 115200 baud)

__Note__: The baud rate for this example is set to 115200 in the hardware file, so the baud rate on whatever serial communication program is being used should also be set to 115200 baud.

Get the source from the repository (link at the top of the page), and compile the script to the BLE module (see ... for how to compile and load scripts for BLE modules).

The example will start running on the BLE module on the WAB board as soon as the compilation is finished. Turning the potentiometer handle will change the value, which should reflect on the serial communication program. An example image is shown below.

|![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/AdcPotDemo/Pot.png)|
|:-:|
|Screenshot of UART output for the ADC Potentiometer example|

# Code Walk-through

This section gives a brief overview of each of the components in the Bluegiga BGScript file for this example application.

## Variables 

The global variables used in the program, as well as their use (or purpose), are shown in the table below.

|Variable Name|Use|
|:-----------:|:-:|
| voltage     | 12 bit value of the voltage reading from the potentiometer | 
| thousands   | Thousands component of voltage reading |
| hundreds    | Hundreds component of voltage reading |
| tens        | Tens component of voltage reading |
| ones        | Ones component of voltage reading | 
| result      | ASCII format of voltage reading for sending over UART |
 
## Event System Boot Listener

The **system_boot(...)** event occurs when the BLE module is started. This example sets a timer for every 0.1s so that the value of the ADC can be read. This can be modified to read the ADC more or less often, by changing the second argument of the **hardware_set_soft_timer** function as per the comments.

```python 
event system_boot(major, minor, patch, build, ll_version, protocol_version, hw)

	# Enable a timer interrupt for checking the potentiometer
	#
	# Arg 1 : Number of clock oscillations before interrupt
	# Arg 2 : Timer handle = 1
	# Arg 3 : Timer mode (0 = continuous, 1 = once-off)
	#
	# Note : The BLE module clocks oscillate at 32768Hz, so to set 
	#        the timer duration (Arg 1 ) using :
	#
	#        Arg 1 = (Timer Duration in seconds) * 32768
	#
	# We will use a 0.01 second interrupt so that the potentiometer 
	# changes reflect quickly, so
	#
	# Arg1 = 0.1 * 32768 = 327
	call hardware_set_soft_timer(3276, 1, 0)
end
```

## Event Hardware Soft Timer

This event is executed each time the timer causes an interrupt. The handle is checked to make sure that the correct timer caused the interrupt. If the correct timer caused the interrupt then the **hardware_adc_result** even is called to read the ADC.

```python 
# Timer event listener
event hardware_soft_timer(handle)

	# Make sure that the correct timer 
	# triggered the interrupt
	if (handle = 1) then 
		# Read in the ADC value
		#
		# For all input arguments, see the Bluegiga API refernece at:
		#
		# https://www.bluegiga.com/en-US/products/software-bluegiga-bluetooth-smart/
		#
		# Arg 1 : Input      : Using analog input 6 
		# Arg 2 : Decimation : 3 (12 Bit resolution)
		# Arg 3 : Reference  : 0 (1.24V internal reference) 
		call hardware_adc_read(6, 3, 0)
	end if 	
end
```

## Event Hardware ADC result

This event is executed each time the timer causes an interrupt.  
For this example the ADC is configured to use 12 bits, and these are left aligned, which is 

|Register 0 (Bits 9 - 16)| Register 1 (Bits 0 - 8)|
|:----------------------:|:----------------------:|
| 00000000 | 0000xxxx|

Where the 0's could be a 0 or 1 and are the actual data, and the x's are the unused bits. This must be right shifted by 4 bits for better resolution to become 

|Register 0 (Bits 9 - 16)| Register 1 (Bits 0 - 8)|
|:----------------------:|:----------------------:|
| xxxx0000 | 00000000 |

Which has a range of [-2048, 2048], then 2048 is added to make the range [0, 4096].

The values of the thousands, hundreds, tens, and ones positions are then extracted and each is stored as a variable. The thousands variable is checked as occasionally it reads as > 4 when it is 0. The values are then converted to the appropriate ASCII code and the result is sent to the UART connection for display.

```python 
event hardware_adc_result(input, value)
	
	# The result will be 16 bits stored left aligned and must be shifted 
	# to the right by 4 bits to be on the range [-2048, 2048].
	# 
	# This must then be converted to the range [0, 4096] for display
	voltage =  ( value >> 4 ) + 2048 

	# If thousands are less than 100, make thousands 0
	if voltage < 1000 then 
		thousands = 0
	else 
		thousands = voltage / 1000 
	end if 	

	# Get decimals from 0 - 4096 format
	hundreds  = ( voltage - ( thousands * 1000 ) ) / 100 
    tens      = ( voltage - ( thousands * 1000 + hundreds * 100 ) ) / 10 
    ones      =   voltage - ( thousands * 1000 + hundreds * 100 + tens * 10 )  

	if voltage > 4096 then 
		# Check that the voltage isn't out of range
		thousands = 0 
	end if 

	# Convert to asci
	result( 0 : 1 ) = thousands + 48
	result( 1 : 1 ) = hundreds + 48
	result( 2 : 1 ) = tens + 48
    result( 3 : 1 ) = ones +48

	# Write the voltage value to the UART connection
	call system_endpoint_tx( 5, 12, "Pot value : " )
	call system_endpoint_tx( 5, 4, result( 0 : 4 ) )
	call system_endpoint_tx( 5, 2, "\n\r" )
end
```