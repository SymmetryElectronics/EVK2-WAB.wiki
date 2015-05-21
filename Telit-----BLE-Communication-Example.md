This page provides instructions for using the WAB board with the Bluegiga BLE Demo iOS app. 

#Contents

[Installing](#installing)  
[Running the Example](#running-the-example)  
[Example Code Walk-Through](#example-code-walk-through)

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

__gatt in__     : Defines the XML-file containing the GATT database.  
__hardware in__ : Defines the XML-file containing the hardware configuration.  
__script in__   : Defines the BGScript-file which contains the BGScript code.  
__image out__   : Defines the output HEX file containing the firmware image.  
__device type__ : Defines the BLE module that will be used.  
__boot fw__     : Defines which interface is enables for DFU firmware updates.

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

__sleeposc__ : This allows the sleep oscillator to be enabled so that the device can enter power modes 1 and 2 between bluetooth events.  
__usb__: Usb is disables to save power as it is not required for this application.
__sleep__ : Sleep modes are disabled.  
__txpower__ : TX power is set to +3dBm, which corresponds to 15 in the hardware setting. For the relationship between the TX setting in the hardware configuration and the dB value, see the __TX Power Relationship__ figure below.  
__script__ : Scripting is enabled as it provides all the functionality for the example application. See [BGScript Explanation](#bgscript-explanation) below for the details of the code.  
__usart__ : Enables USART and uses the USART1 channel at 115200 baud. RTS/CTS flow control is enabled.

| TX Power Relationship |
|:---------------------:|
| [[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/TxPowerRelationship.png|width=500px]]|

##BGScript Explanation
 