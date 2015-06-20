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

Compile the code using the BLE SW Update tool, see (...) for how to compile to BLE modules.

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

## Event System Boot Listener

## Event Hardware IO Port Status