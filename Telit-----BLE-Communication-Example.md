This page provides instructions for using the WAB board with the Bluegiga BLE Demo iOS app. 

#Contents

[Installing](#installing)

[Running the Example](#running-the-example)

[Example Code Explanation](#example-code-explanation)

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

#Example Code Explanation