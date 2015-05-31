This page provides instructions for using the WAB board with the Bluegiga BLE Demo iOS app. 

__Note__: Much of the BLE related component of the application is based on the Bluegiga Cable Replacement App. The application note can be found at [[1](#references)].

#Contents

[Installing](#installing)  
[Running the Example](#running-the-example)  
[Example Code Walk-Through](#example-code-walk-through)  
[References](#references)  

#Installing

To run the app you will need the [Bluegiga BLE Demo App](#bluegiga-ble-demo-app) and the [Telit BLE Communication Demo Source Code](#telit-ble-communication-demo-source-code).

##Bluegiga BLE Demo App
To get the app go to [BLE Cable Replacement and Heart Rate demo App for Apple iOS](https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module/) for xCode version 5 or lower, or if you have xCode 6 you will need to get the version posted here [BLE Cable Replacement and Heart Rate demo App for Apple iOS](https://bluegiga.zendesk.com/entries/102108713-iOS-sample-application-wont-comile).

__Note__: You will need an apple developer account to compile the source and install the application on your phone.

##Telit BLE Communication Demo Source Code

Next you will need the Telit Ble Communication Demo source code to install on BLE module you will have on the EVK2 WAB. This can be found in the EVK2-WAB repository at [Teli BLE Communication Demo Source Code](https://github.com/X-Intellect/EVK2-WAB/tree/master/ExampleApplications/Telit_BLE_Demo). 

Once you have the source code saved in it's own folder, you are ready to install the app. 

Open the __BLE SW Update Tool__ and from the source code folder select either the __BLE112-project.bgproj__ or __BLE113-project.bgproj__ project file, depending on the BLE carrier module that you are using. Once the project file is selected, click 'Update' and you should see the following screen:

![alt text](https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/TelitBleCompile.png)

#Running the Example

Once you have installed the Bluegiga BLE Demo app and the Telit Ble Communication Demo Source Code you can use the iOS app to send commands to the Telit module on the EVK2 WAB. 

Make sure that the EVK2 WAB is on (both LED's in the top right corner are on), and that the Telit module is on (the light in the bottom right corner is on), and that the BLE module is connected to the EVK2 WAB. 

Start the Bluegiga BLE Demo app on your iOS device. The BLE module is set to advertise on boot, so you should see the __Screen 1__ below on your iOS device, allowing you to connect to the BLE device.

Next select the __Bluegiga CR Demo__ from __Screen 1__ and then select the __BG Cable Replacement__ service from the list that will appear. You should then see __Screen 2__ on the iOS device:

Type the default command, 'AT', in the text field and press the 'Send' button. The Telit module will echo back the command you sent it followed by it's response. If everything is working correctly you should see the __Screen 3__ on the iOS device.

| Screen 1 | Screen 2 | Screen 3 |
|----------|----------|----------|
|[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/BLEDemo1.jpg|width=300px]] | [[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/BLEDemo2.jpg|width=300px]] | [[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/BLEDemo3.jpg|width=300px]] |

#Example Code Walk-Through

##Creating the Project
The __Telit Ble Communication Demo__ is started by creating a project file in xml format. In the source folder this is the BLE112/113-project.bjproj file, which has the following contents:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<project>
    <gatt in="gatt.xml" />
    <hardware in="hardware.xml" />    
    <script in="script.bgs" />
    <image out="BLE112.hex" />
    <device type="ble112" />
    <boot fw="bootuart" />      
</project>
```
 The meanings of the fields are given in the following table:

| Property | Meaning |
|:--------:|:--------|
|__gatt in__     | Defines the XML-file containing the GATT database.|
|__hardware in__ | Defines the XML-file containing the hardware configuration.|
|__script in__   | Defines the BGScript-file which contains the BGScript code.|
|__image out__   | Defines the output HEX file containing the firmware image.|
|__device type__ | Defines the BLE module that will be used.|
|__boot fw__     | Defines which interface is enables for DFU firmware updates.|

##Hardware Configuration
The hardware configuration file defines which interfaces that application will use. The __hardware.xnl__ file looks as follows:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<hardware>
    <sleeposc enable="true" ppm="30" />
    <usb enable="false" />
    <sleep enable="false" />
    <txpower power="15" bias="5" />
    <script enable="true" />
    <usart channel="1" alternate="1" baud="115200" endpoint="none" />
</hardware>
```
The meanings of the fields are given in the following table:

| Property | Meaning |
|:--------:|:--------|
|__sleeposc__ | This allows the sleep oscillator to be enabled so that the device can enter power modes 1 and 2 between bluetooth events.|
|__usb__ | Usb is disables to save power as it is not required for this application.|
|__sleep__ | Sleep modes are disabled.|
|__txpower__ | TX power is set to +3dBm, which corresponds to 15 in the hardware setting. For the relationship between the TX setting in the hardware configuration and the dB value, see the __TX Power Relationship__ figure below.|
|__script__ | Scripting is enabled as it provides all the functionality for the example application. See  the [BGScript Explanation](#bgscript-explanation) below for the details of the code.|
|__usart__ | Enables USART and uses the USART1 channel at 115200 baud. RTS/CTS flow control is enabled.|

| TX Power Relationship |
|:---------------------:|
| [[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/TxPowerRelationship.png|width=500px]]|

##GATT Database

Two services are defined in the GATT database:

###Generic Access Profile
The GAP service is required by all BLE devices, the configuration for this example is shown below:
```xml
<service uuid="1800">
      <description>Generic Access Profile</description>

      <characteristic uuid="2a00">
        <properties read="true" const="true" />
        <value>Bluegiga CR Demo</value>
      </characteristic>

      <characteristic uuid="2a01">
        <properties read="true" const="true" />
        <value type="hex">0000</value>
      </characteristic>
</service>
```
The two characteristics for the GAP service are the device name, and appearance, the meanings of the fields are given in the following table:

| Property | Meaning |
|:--------:|:-------:|
| __read="true"__ | This allows the values to be read.|
| __const="true"__ | This marks the characteristics as __read only__ meaning that they are stored in the flash of the BLE module and their values are in the GATT database.|

__Note__: If you would like to modify the example to allow you to change the name of the example, you will need to add __write="true"__ to the characteristic. 

###Cable Replacement Service
The cable replacement service is provided by the BLE module for the iOS device to find and use. For this example the configuration is shown below:
```xml
<service uuid="0bd51666-e7cb-469b-8e4d-2742f1ba77cc" advertise="true">
        <description>Cable replacement service</description>
        
        <characteristic uuid="e7add780-b042-4876-aae1-112855353cc1" id="xgatt_data">
            <description>Data</description>
            <properties write="true" indicate="true" />
            <value variable_length="true" length="20" type="user" />
        </characteristic>
</service>
```
The service configures only a single characteristic, the meanings of the fields are:

| Property | Meaning |
|:--------:|:-------:|
|__advertise="true"__ | This allows the iOS device to find the service. |  
|__id="xgatt_data"__ | This gives the value in the GATT database a handle that can be used to access the value in the BGScript code.|
|__write="true"__ | Allows the value to be written to.  
|__indicate="true"__ | Allows a change in the data to be automatically indicated to the iOS device, rather than the device constantly having to poll for the data. Furthermore, it provides acknowledgement meaning that the data is reliably transmitted.  |
|__length="20"__ | This is the maximum number of bytes that the data can be, since this is the maximum that the BLE modules can handle. |
|__variable_length="true"__ | Allows efficient transmission of data that is less than 20 bytes. |

##BGScript Explanation

The code snippet comments detail the specifics of the functions so these sections will not redo that nut rather will give a general overview of what each section does.

###System Boot Event Listener

The system boot listener is executed when the BLE device is booted. It disables all the watermarks so that noting can be sent or received initially. The buffers that define the Telit AT command and its "OK" response, are set. The timer is set to interrupt at approximately three second intervals. The purpose of the timer interrupt is to perform the set up and check that the various components of the Telit module are functioning. 

```python
# Event boot listener - Executed when the device is booted
event system_boot( major, minor, patch, build, ll_version, protocol, hw )
    # Disable all watermarks
    call system_endpoint_set_watermarks( 5, 0, 0 )

	# Set the device to advertise so that it can be found by the phone/tablet
	call gap_set_mode( gap_general_discoverable, gap_undirected_connectable )

	# Set the at buffer to hold the value 'AT'
	at( 0 : 2 ) = "AT"

    # Set the ok buffer to hold the value to 'OK'
    ok( 0 : 2 ) = "OK"

	# Set a once off timer for +-3 seconds time which will be used to setup 
	# the communication between the BLE module and the Telit module
	# 
	# Arg1 : The number of oscillations before the timer interrupts. The
	#        frequency of  oscillation of the clock is +1 32700Hz so we have set
	#        a timer for approximately 3 seconds from boot
	# Arg2 : The handle of the timer
	# Arg3 : Repeated. We set this to 0 since the timer must continually
	#        interrupt, in case there was no connection on the previous attempts
    call hardware_set_soft_timer( 96768, 1, 0 )

    connected = 0
end
```

##References 

[1: Application Note : Bluetooth Smart Cable Replacement](https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module/)
 