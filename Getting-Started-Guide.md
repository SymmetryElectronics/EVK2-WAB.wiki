A pdf version of this guide is available here: [WAB1 Getting Started Guide rev1.pdf](http://www.semiconductorstore.com/pages/asp/DownloadAttachment.asp?d=85285&e=i)

## Purpose of this guide

This guide walks you through the setup for the demo application that comes pre-loaded with the kit. It is recommended that you start with this example to verify that the hardware setup is working correctly, before you attempt to run your own application on the kit.

## Contents of the kit

The kit you purchased may contain all the components below, or just a subset depending on which components you already have. Before setting up this demo, make sure that you have all the components shown below.

1. Wireless Add-on Board (WAB)
2. Carrier boards for Bluegiga modules
3. Telit EVK2	
4. Telit Interface board
5. Antenna
6. Power supply

![Kit Contents](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Kit%20Contents.jpg)

## Connect the hardware

This guide only covers the hardware setup for the demo application that comes pre-loaded with the kit. For a description of all possible hardware settings please see the EVK2 WAB Hardware Guide

**Note:** If you are not familiar with the Telit EVK2 evaluation board it is strongly recommended that you first work through the IN-A-BOX getting started guide to make sure the cellular connection is working before using the WAB board.

**Step 1:**	Remove the black jumpers on the Telit EVK2 shown below (if present).

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step1.jpg|width=700px]]

**Step 2:**	Plug the Wireless Add-on Board into the Telit EVK2.
**Step 3:**	Plug the Telit Interface board into the Wireless Add-on Board.

| Step 2 | Step 3 |
|:------:|:------:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step2.jpg|width=300px]] |[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step3.jpg|width=300px]] |

**Step 4:**	Make sure the UART switch on the WAB is in the “TE <-> BG” position shown.
**Step 5:**	Connect the antenna to the SMA connector labeled “ANT” on the edge of the Interface board and insert the SIM card if using a GSM cellular module.

| Step 4 | Step 5 |
|:------:|:------:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step4.jpg|width=200px]] |[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step5.jpg|width=250px]] |

**Step 6:**	Plug the Bluegiga carrier board into the WAB.
**Step 7:**	Connect the power supply to the EVK2 board as shown below. The green and yellow LEDs on the Wireless Add-on Board should light up.

| Step 6 | Step 7 |
|:------:|:------:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step6.jpg|width=500px]] |[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step7.jpg|width=250px]] |

**Step 8:**	Turn on the Telit module by pressing and holding the ON button on the carrier board for a few seconds before letting go. Depending on your Telit module setup, the STAT LED may or may not turn on.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Step8.jpg|width=600px]]

## Install the App
### For iOS users:
Currently the app is not available on the Apple app store, so the user has to compile the source code for the app using xCode and load it onto their iPhone manually.

* For xCode 5 and lower, use the iOS app published here:
https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module Navigate to EXAMPLE APPLICATIONS, and download the file “BLE Cable Replacement and Heart Rate demo App for Apple iOS (source code)”
* For xCode 6, use the iOS app published here:
https://bluegiga.zendesk.com/entries/102108713-iOS-sample-application-wont-comile

### For Android users:
To get the android app go to https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module  navigate to EXAMPLE APPLICATIONS, and download the file “BLE Android demo App (.apk file)”.
You will then need to go to Settings->Security and enable Unknown Sources to allow the device to install the app. You will also need to download an APK installer from the play store. Once you have the .apk file, open the APK installer and install the Bluegiga App.

## Run the Example
In this example the user’s phone is used as a range sensor. When the user moves far enough away from the Bluegiga module, the BLE module detects this and commands the Telit module to send an SMS message to a specified phone number, stating that the user is out of range. The Bluegiga BLE module acts as the host processor which controls the Telit module via AT commands. The smart phone app just acts as a display to communicate between the BLE module and the host.
Make sure that the EVK2 WAB is on (both LED's in the top right corner are on), and that the Telit module is on by following the steps in the hardware section above. 
Start the Bluegiga BLE Demo app on your device. The BLE module is set to advertise on boot, so you should see the **Screen 1** below on your iOS device or **Screen 2** on your Android device, this shows that the BLE module is advertising and can be connected to. Remember to turn on Bluetooth on your device.

| Screen 1 | Screen 2 |
|:--------:|:--------:|
|[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen1.jpg|height=500px]] |[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen2.png|height=500px]] |

Next select the __Bluegiga CR Demo__ from __Screen 1__ or __Screen 2__ and then select the __BG Cable Replacement__ service, or __Unknown Service__ if using Android, from the list that will appear. The list should look like __Screen 3__ or __Screen 4__ for the iOS and Android devices, respectively.

| Screen 3 | Screen 4 |
|:--------:|:--------:|
|[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen3.jpg|height=500px]] |[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen4.png|height=500px]]|

Follow the on-screen prompts to complete the rest of the example.