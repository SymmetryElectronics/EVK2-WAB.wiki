This is the main example supplied with the EVK2 WAB board. The purpose of this example is to demonstrate in detail the working of a typical system shown below. For a quick guide to running the example please see reference [[1](#references)].

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/TelitBleCommDiagram.png|width=700px]]

The above system has multiple BLE sensors which report their data to a single BLE module. This data is then aggregated by the host processor and sent over the Cellular network by the Telit module. It is not cost effective to supply multiple BLE sensors with a kit so this example uses a smartphone as the “sensor” that sends its data to the Bluegiga BLE module. The other difference between this example and the typical system above is that there is no separate host processor. It uses the Bluegiga BLE module as the host processor that controls the Telit module. In a typical system the data will be sent to a server on the internet, but again it is not practical to set up a dedicated server just for an example. This example therefore sends an SMS message to the user’s phone to illustrate the cellular connection in a simple way.

#Contents

[Installing](#installing)  
* [BLE Demo App](#bluegiga-ble-demo-app)  
    * [iOS](#ios)  
    * [Android](#iandroid)  
* [Telit-Ble Example Code](#telit-bLE-communication-demo-code)

[Running the Example](#running-the-example)
* [Using the RSSI value](#using-the-rssi-value)
* [Choosing a number](#choosing-a-number)  

[Example Code Walk-Through](#example-code-walk-through)
* [Creating the Project](#creating-the-project)
* [Hardware Configuration](#hardware-configuration)
* [GATT Database](#gatt-database)
    * [Generic Access Profile](#generic-access-profile)
    * [Cable Replacement Service](#cable-replacement-service)
* [BGScript Explanation](#bgscript-explanation)  
    * [Overview](#overview)
    * [Event : System Boot Listener](#event-system-boot-listener)
    * [Event : Hardware Soft Timer Listener](#event-hardware-soft-timer-listener)
        * [User Start Check (connected = -1)](#user-start-check-connected---1) 
        * [UART check (connected = 0)](#uart-connection-check-connected--0)
            * [Check Telit Interface](#check-telit-interface-procedure)
        * [Hardware Number Check (connected = 1)](#hardware-number-check-connected--1)
        * [Software Number Check (connected = 2)](#software-number-check-connected--2)    
        * [Network Check (connected = 3)](#network-connection-check-connected--3)
        * [Query Cellphone Number (connected = 5)](#query-cellphone-number-connected--5)
        * [Query User for Input Number (connected = 7)](#query-user-for-input-number-connected--7)
        * [Evaluate Input (connected = 9)](#evaluate-input-connected--9)
           * [Display RSSI](#display-rssi-procedure)
           * [Send SMS](#send-sms-procedure)
        * [Send SMS (connected = 10)](#send-sms-connected--10)
    * [Event : Attributes Value Listener](#event-attributes-value-listener)
        * [Check Event Cause](#check-event-cause)
        * [Get Cellphone Number (connected = 6)](#get-cellphone-number-connected--6)
        * [Set SMS Buffer (connected = 8)](#set-sms-buffer-connected--8)  
           * [Setup SMS](#setup-sms-procedure)
           * [RSSI Convert](#rssi-convert-procedure)
        * [Check for Start](#check-for-start)
    * [Event : Connection Disconnected](#event-connection-disconnected)
        * [Reset Telit](#reset-telit-procedure)
    * [Event : System Endpoint Watermark Tx ](#event-system-endpoint-watermark-tx)      
    * [Event : System Endpoint Watermark Rx ](#event-system-endpoint-watermark-rx)  
    * [Event : Attributes Status ](#event-attributes-status)  
    * [Event : Attclient Indicated](#event-attclient-indicated)  

[References](#references)  

#Installing

To run the app you will need the [Bluegiga BLE Demo App](#bluegiga-ble-demo-app) and the [Telit BLE Communication Demo Code](#telit-ble-communication-demo-code).

##Bluegiga BLE Demo App
The Bluegiga BLE Demo App is available for iOS and Android platforms. 

###iOS
To get the iOS app go to [BLE iOS Demo App](https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module/) for xCode version 5 or lower, or if you have xCode 6 you will need to get the version posted here [BLE iOS Demo App](https://bluegiga.zendesk.com/entries/102108713-iOS-sample-application-wont-comile). 

__Note__: You will need an apple developer account to compile the source and install the application on your phone. 

If you have a developer account, simply open the source code in xCode, connect your device, then build the example and the app will appear on your device.

###Android

To get the android app go to [BLE Android Demo App](https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module/) and get the __.apk__ file.  
You will then need to go to __Settings__->__Security__ and enable __Unknown Sources__ to allow the device to install the app. You will also need to download an APK installer from the play store.  
Once you have the ___.apk__ file, open the APK installer and install the Bluegiga App.

##Telit BLE Communication Demo Code

Next you will need the Telit Ble Communication Demo code to install on the BLE module connected to the EVK2 WAB. This can be found in the EVK2-WAB repository at [Telit BLE Communication Demo Code](https://github.com/X-Intellect/EVK2-WAB/tree/master/ExampleApplications/Telit_BLE_Demo). 

Once you have the code downloaded and in it's own folder, you are ready to install the app. 

Open the __BLE SW Update Tool__ and from the source code folder select either the __BLE112-project.bgproj__ , __BLE113-project.bgproj__ or __BLE113_256_project.bgproj__ project file, depending on the BLE carrier module that you are using. Once the project file is selected, click 'Update' and you should see the following screen:

![alt text](https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/TelitBleCompile.png)

#Running the Example

Once you have installed the Bluegiga BLE Demo app and the Telit Ble Communication Demo Code you can use the app to connect to the BLE module which communicates with the Telit module.

Make sure that the EVK2 WAB is on (both LED's in the top right corner are on), and that the Telit module is on (the light in the bottom right corner is on), and that the BLE module is connected to the EVK2 WAB. 

Start the Bluegiga BLE Demo app on your device. The BLE module is set to advertise on boot, so you should see __Screen 1__ below on your iOS device or __Screen 2__ on your Android device, this shows that the BLE module is advertising and can be connected to.

| Screen 1 | Screen 2 |
|:--------:|:--------:|
|[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen1.jpg|width=300px]] |[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen2.png|width=300px]] |
 
Next select the __Bluegiga CR Demo__ from __Screen 1__ or __Screen 2__ and then select the __BG Cable Replacement__ service, or __Unknown Service__ if using Android, from the list that will appear. The list should look like __Screen 3__ or __Screen 4__ for the iOS and Android devices, respectively.

| Screen 3 | Screen 4 |
|:--------:|:--------:|
|[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen3.jpg|width=300px]] |[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen4.png|width=300px]]| 

Once you have selected the service, the application will start. You should be presented with a "__'START' TO BEGIN__" message (__Screen 5 and 6__ below), which is waiting for __START__ to be sent to the application before it begins.  

__NOTE:__ The message displays after 4 seconds from when the __Bluegiga CR Demo__ is selected in __Screen 1__ and __Screen 2__. If you wait longer than 4 seconds from selecting __Bluegiga CR Demo__, you will not see the message. However, sending '__START__' will still begin the appplication. 

| Screen 5 | Screen 6 |
|:--:|:--:|
|[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen5.PNG|width=300px]] |[[https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen6.png|width=300px]]| 

Once __START__ has been sent the application begins and the BLE will send commands to the Telit module to check that the interfaces are working. The BLE module will send log messages back to the app stating the current progress. Let the example run until you are asked to enter a cellphone number and your screen looks like __Screen 7__ for iOS, or __Screen 8__ for Android.

| Screen 7 | Screen 8 |
|:--:|:--:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen7.PNG|width=300px]] |[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen8.png|width=300px]]

Once the screen appears, enter a cellphone number. The cellphone number should be a number that you would like to receive the response SMS (ideally the number of the device you are using if it has a sim).

The application should then inform you that the number has been saved.

## Using the RSSI Value

This is the default setting and uses the RSSI strength to determine if the an SMS should be sent. In this case, you will be prompted with a message to set the RSSI strength, shown by __Screen 9__ and __Screen 10__ below. When the RSSI strength drops below (is more negative than the negative of the value you enter) the strength you choose, and SMS will be sent.  Enter a value between 40 and 90. The table below shows some approximate distances for the chosen RSSI value.

|Approx Distance (meters) | RSSI Choice |
|:---:|:---|
| 0.2 | 40 |
| 0.8 | 50 |
| 2   | 60 |

The higher the chosen RSSI value, the further you will need to be from the EVK2 WAB for an SMS to be sent. 

| Screen 9 | Screen 10 |
|:----:|:--------:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen9.PNG|width=300px]] | [[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen10.png|width=300px]] | 

The BLE module will constantly send the current RSSI value. Move further away from the EVK2 WAB, and when you are far enough away from the EVK2 WAB, a command will be sent to the Telit module to send and SMS. The app on the device will also show a message saying that the SMS has been sent. This process is shown in __Screen 11__ and __Screen 12__.

| Screen 11 | Screen 12 |
|:---:|:---:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen11.PNG|width=300px]] | [[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen12.png|width=300px]] |

The application will then go back to the beginning. You should again see the "__'START' TO BEGIN__" message and can proceed in the same manner.
 
## Choosing a Number

Alternatively, if the ```use_rssi``` variable in BGScript is set to 0, then you will be prompted to enter a number between 0 and 9 rather than being asked to set the RSSI strenth. The screen at this stage will look then like __Screen 13__ or __Screen 14__.

| Screen 13 | Screen 14 |
|:--:|:--|
| [[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen13.PNG|width=300px]]|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen14.png|width=300px]] |

If the RSSI value isn't being used and you entered a number, the Telit module will send an SMS to the cellphone number that was set earlier. After a few seconds, the SMS should be received by the device. The application will let you know that the SMS has been sent and will look like __Screen 15__ or __Screen 16__.

| Screen 15 | Screen 16 |
|:--------:|:---------:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen15.PNG|width=300px]]|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/Screen12.png|width=300px]] | 

The application will then go back to the beginning. You should again see the "__'START' TO BEGIN__" message and can proceed in the same manner.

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

### Overview

The code performs some tests of the Telit module's interfaces to check that it is in the correct state, before allowing the user to provide input. There are essentially N stages that the code could be in, once one is complete the ```connected``` variable is incremented. A summary of the possible states and the value of the connected variable is shown in the table below:

|Connected Value|Code State|
|:-------------:|:--------:|
| -1 | Waiting for the user to send 'START'|
| 0| Check that the Telit module is on and can be connected to over UART|
| 1 | Check for the hardware number of the Telit module|
| 2 | Check for the software number of the Telit module |
| 3 | Test if the Telit network is working |
| 5 | Asking the user for the cellphone number to use |
| 6 | Getting the cellphone number and storing it |
| 7 | Asking the user to enter a number between 0 and 9 |
| 8 | Getting the number from the user, setting the SMS buffer for sending |
| 9 | Sending the SMS to the cellphone number |
|10 | Finished sending the SMS, example over and application does nothing |
|11 | Finished sending the SMS, example over and application will send messages from the app over UART from the BLE module to the Telit module |

__Note:__ The code snippet comments detail the specifics of the functions so these sections will not redo that but rather will give a general overview of what each section does.

###Event System Boot Listener

The system boot listener is executed when the BLE device is booted. It disables all the watermarks so that noting can be sent or received initially.  
It then defines some of the default values for the buffers.  
A repeatable timer is set to interrupt at approximately half second intervals. The purpose of the timer interrupt is to allow the checks to keep running until all the initialisation checks are complete. The variables related to the start message are set, ```can_start``` tells the BLE module if enough iterations have passed so that the 'START' message can be displayed. ```start_displayed``` defines if the 'START' message has been displayed to the user on the app, while ```iters_till_start_displayed``` defines the number of iterations until the start message is displayed to the user, the time in seconds until the message is displayed is approximately half this time.
The connected variable is set to -1, to mean that the BLE module is waiting for the user to send 'START'.
The use_rssi variable is then set to 1 to indicate that the method for determining if the sms must be sent is the strength of the rssi value. If use_rssi = 0 then the example uses user input to determine if the sms must be sent.

```python
# Event boot listener - Executed when the device is booted
event system_boot( major, minor, patch, build, ll_version, protocol, hw )
    
    # Disable all watermarks
    call system_endpoint_set_watermarks( 5, 0, 0 )

    # Set the device to advertise so that it can be found by the phone/tablet
    call gap_set_mode( gap_general_discoverable, gap_undirected_connectable )

    # Set the at buffer to hold the value 'AT'
    at( 0 : 2  )        = "AT"                      # At buffer for sending a command to the Telit
    ok( 0 : 2  )        = "OK"                      # Ok buffer for checking Telit responses
    start( 0 : 5)       = "START"                   # Start buffer to check for START message
    net_home( 0 : 3 )   = "0,1"                     # Response if home network is registered for Telit
    net_roam( 0 : 3 )   = "0,5"                     # Response if roaming is registered for Telit 
    hn( 0 : 13 )        = "HW:         \n"          # Hardware number buffer for comparison
    sn( 0 : 17 )        = "SW:             \n"      # Software number buffer
    sms_comm( 0 : 20 )  = "AT+CMGS=            "    # Sms command buffer

    # Set a repeatable timer for every +- 0.5 second which will be used to 
    # perform the bext check for the initialisation
    # 
    # Arg1 : The number of oscillations before the timer interrupts. The
    #        frequency of  oscillation of the clock is +1 32700Hz so we have set
    #        a timer for approximately 0.5 seconds from boot
    # Arg2 : The handle of the timer
    # Arg3 : Repeated. We set this to 0 since the timer must continually
    #        interrupt, in case there was no connection on the previous attempts
    call hardware_set_soft_timer( 18760, 1, 0 )

    # Set that we can't start yet
    can_start = 0

    # Set that the start message has not been displayed
    start_displayed = 0

    # 5 iterations untill the start message is displayed
    iters_till_start_displayed = 6

    # Set the connected state to represent no checks completed
    connected = -1

    # Set that the RSSI value must be used to determine if an sms must be sent
    use_rssi = 1 

    # Set rssi variables
    rssi_counter  = 1
    rssi_average  = 0
    rssi_previous = 0
end
```

### Event Hardware Soft Timer Listener

The hardware_soft_timer function is executed each time the timer interrupts. It is the main function and all the checks are done in the function. The sections corresponding to the various checks will be explained in the order in which they run.

__Note:__ The checks in the function are not placed sequentially in the code. This is because sometimes a delay is require after one check has completed and before the next must begin. Placing the later check before the earlier one ensures that the later check is only executed at the next interrupt and not right after the earlier check increments the ```connected``` variable.

#### User Start check (connected = -1)

This code section checks to see if a sufficient amount of time (```num_iters_till_start``` iterations have completed) before displaying the "'START' TO BEGIN' message to the user, letting them know that the application is ready to begin.

```python
if connected = -1 then 
    # If a sufficient number of iterations of the loop have passed
    if can_start = iters_till_start_displayed then
        # If the start message has not yet been displayed
        if start_displayed = 0 then 
            # Display the start message to the app
            call attributes_write( xgatt_data, 0, 17, "'START' TO BEGIN\n" )
            start_displayed = 1
        end if
    else    
        # Otherwise increment the counter
        can_start = can_start + 1
    end if 
end if
```

#### UART Connection Check (connected = 0)

This code section tests if the UART connection between the BLE and Telit modules is working, and hence if the Telit module is on.  
The BLE sends the AT command to the Telit module.  
It then waits for a response, by entering a while loop which it will break out of when there is a response.  
By default the Telit module has echo enabled so the if statement checks for the case when echo is enabled and when it isn't.  
If an OK has been received from the Telit module the check_telit_interface procedure is called, otherwise the state remains the same and on the next timer interrupt the same procedure is executed.  
The code snippet for this section is shown below:
```python
# The first test is to check if the telit module is on
# We will send the 'AT' command to the telit which should
# respond with 'OK'
if connected = 0 then
    # Disable the RX watermarks
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Now write "AT\r" to the UART connection
    call system_endpoint_tx( 5, 3, "AT\r" )

    # Enable RX watermark so that we can get the response
    call system_endpoint_set_watermarks( 5, 2, $ff )

    # Wait for a response
    while in_len = 0 
    end while

    # The Telit should have responded, check that it responded with OK
    if memcmp( in( 0 ), ok( 0 ), 2 ) then 
        # Check the telitinterface
        call check_telit_interface()
    end if
            
    # The Telit may be echoing commands, so check for that
    if memcmp( in( 0 ), at( 0 ), 2 ) then
        # Check if the last two chars were 'OK'
        if memcmp( in( 5 ), ok( 0 ), 2 )
            # Do telit interface check
            call check_telit_interface()
        end if
    else
        # Send a message saying that there is no connection so far
        call attributes_write( xgatt_data, 0, 20, "QUERYING TELIT ...\n" )
    end if
end if
```

##### Check Telit Interface Procedure

The check_telit_interface procedure sends the 'ATE0' command to the Telit module so that for the rest of the checks it is guaranteed that the Telit will not be echoing the commands that are sent to it.  
The procedure then gets the okay response from the Telit module.  
The ```connected``` variable is then changed to 1, to represent that the first test is completed and the next test can proceed.  
The code snippet for the procedure is given below:
```python
# Procedure for for checking Telit module
procedure check_telit_interface()
    # Disable RX watermarks 
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Tell the app that there is a UART connection 
    call attributes_write( xgatt_data, 0, 15 , "UART CONNECTED\n" )

    # Send a message to the Telit telling it to not echo
    call system_endpoint_tx( 5, 5, "ATE0\r" )
	
    # Get the OK response but do nothing with it
    call system_endpoint_rx( 5, in_len )( result, in_len, in( 0 : in_len ) )

    # Reset the input length 
    in_len = 0

    # Set that the uart connection has been established
    connected = 1
end
```
#### Hardware Number Check (connected = 1)

This code sends a request to the Telit module for its hardware number so that it can be shown to the user.  
The 'AT+GMM' command is the command that will get the hardware number from the Telit module. Once it has been sent the BLE device waits for a response from the Telit.  
The Telit responds with 'AT+GMM: ...', so the first 7 characters are ignored so that the result only contains the hardware number.  
If there is an error, for example if the BLE device misses the hardware number response and gets the 'OK' response from the Telit which follows the hardware number, then nothing must happen and on the next timer interrupt the BLE module must try and get the hardware number again.  
If the received hardware number did not have a problem then it is copied into the ```hn``` buffer and the ```connected``` variable is set to 2.  
The code snippet for this section is shown below:
```python
# If the Telit is on, check for the 
# hardware number
if connected = 1 then 
    # Disable the RX watermark so we can get the messages back
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Send a command to the Telit module to get  it's serial number
    call system_endpoint_tx( 5, 7, "AT+GMM\r" )
    
    # Enable the RX watermarks to get the response
    call system_endpoint_set_watermarks( 5, 1, $ff )

    # Wait for a response
    while in_len = 0
    end while 
			
    # Move the input to the hardware number buffer
    memcpy( hn( 7 ), in( 2 ), 5 ) 
	
    # Check that the hardware number is not invalid
    # Sometimes the Telit responds with a blank message
    # and then 'OK'. If this happens then it gets ignored 
    # and another attempt is made on the next interrupt
    if memcmp( hn( 7 ), ok( 0 ), 2 ) != 1 then
        connected = 2
        call attributes_write( xgatt_data, 0, 13, hn( 0 : 13 ) )
        in_len = 0	
    else
        # Write nothing (to flush the buffer) and try again
        call attributes_write( xgatt_data, 0, 0, hn( 0 : 0 ) )
        connected = 1
    end if
end if
```

#### Software Number Check (connected = 2)

This section checks for the software number of the Telit.    
The code is almost identical to the hardware number checking, other than the names of the buffers into which the result is placed, and that the 'At+GMR' command is used.  
The code snippet is shown below:
```python
# If the hardware number has been received, 
# get the software number
if connected = 2 then 
    # Disable RX watermarks
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Send command for the software number
    call system_endpoint_tx( 5, 7, "AT+GMR\r" )
    
    # Enable the RX watermarks to get the response
    call system_endpoint_set_watermarks( 5, 1, $ff )

    # Wait for a response
    while in_len = 0
    end while 
			
    # The first test turns off echo
    # Move the input to the software number buffer
    memcpy( sn( 7 ), in( 2 ), 9 ) 
			
    # Check that the hardware number is not invalid
    # Sometimes the Telit responds with a blank message
    # and then 'OK'. If this happens then it gets ignored 
    # and another attempt is made on the next interrupt
    if memcmp( sn( 7 ), ok( 0 ), 2 ) != 1 then
        connected = 3
        call attributes_write( xgatt_data, 0, 17, sn( 0 : 17 ) )	
        in_len = 0
    else
        # Write nothing (to flush the buffer) and try again
        call attributes_write( xgatt_data, 0, 0, sn( 0 : 0 ) )
        connected = 2
    end if
end if
```

#### Network Connection Check (connected = 3)

This sections checks if the network connection on the Telit module is present.  
The code is very similar to the hardware and software tests other than the command that's sent to the Telit. The command ```AT+CREG?``` is sent to the Telit module to check if the Telit module has a network connection. The Telit will repond to the ```AT+CREG?``` command with ```AT+CREG: 0,X```, where X has the following meanings:
* ```1``` : If the network is in the home state, hence the ```net_home``` buffer has a ```1``` in the X position.
* ```5``` : If the network is in the roaming state, hence the ```net_roam``` buffer has a ```5``` in the X position.
The response from the Telit is compared with the ```net_home``` and/or ```net_roam``` buffers to determine if the Telit module has an active network connection. The result is then sent over the bluetooth connection to the app to inform the user.  
The code snippet for this section is given below:
```python
# Test if there is a network connection present
if connected = 3 then 
    # Disable RX watermarks
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Send command for the software number
    call system_endpoint_tx( 5, 9, "AT+CREG?\r" )
    
    # Enable the RX watermarks to get the response
    call system_endpoint_set_watermarks( 5, 1, $ff )

    # Wait for a response
    while in_len = 0
    end while 
            
    # Check that the hardware number is not invalid
    # Sometimes the Telit responds with a blank message
    # and then 'OK'. If this happens then it gets ignored 
    # and another attempt is made on the next interrupt
    if memcmp( in( 7 ), net_home( 0 ), 3 ) = 1 then
        connected = 5                   # Set that this stage is complete
        call attributes_write( xgatt_data, 0, 16, "NETWORK PRESENT\n" ) 
    else
        # Check if the network is in the roaming state
        if memcmp( in( 7 ), net_roam( 0 ), 3 ) = 1 then 
            connected = 5               # Set that this stage is complete
            call attributes_write( xgatt_data, 0, 16, "NETWORK PRESENT\n" )
        else
            # No network connection in present, so try again
            # Write nothing (to flush the buffer) and try again
            call attributes_write( xgatt_data, 0, 17, "CHECKING NETWORK\n" )
            connected = 3               # Set that this stage in not complete
        end if 
    end if
end if
```

####Query Cellphone Number (connected = 5)

This section asks the user for a cell number that it should send an SMS to.  
The string to ask for the number is sent over the bluetooth connection and the ```connected``` variable is set to 6 indicating that this part of the initialisation is complete. The next part will get the number and store it.  
The code snippet for this section is given below:  
```python
# Network and GPRS are present so
# ask the user for a cell number
if connected = 5 then
    connected = 6                # Set that this part is complete
    call attributes_write( xgatt_data, 0, 18, "ENTER CELL NUMBER\n" )
end if 
```

#### Query User for Input Number (connected = 7)

This sections depends on the value of the ```use_rssi``` variable. 
If ```use_rssi = 0``` then this section asks the user to enter a number between 0 and 9.  
If ```use_rssi = 1``` then this section asks the user to enter a number between 40 and 90. This is for comparison with the actual rssi value representing the connection strength between the BLE module and the device.  
The string that hold the question is sent over the bluetooth connection with the ```attributes_write``` function.  
The ```connected``` variable is then set to 8 to indicate that this part is complete and that the program should be waiting for input from the user.  
The code snippet for this section is shown below:
```python
# Once the cellphone number has been stored 
# prompt the user for the rssi value or a number
if connected = 7 then
    if use_rssi = 1 then  
        # Ask for RSSI value
        call attributes_write( xgatt_data, 0, 20, "SET RSSI VAL(40-90)\n" )
        connected = 8
    else 
        # Using the user input for the message sending
        connected = 8				# Set that this part is completd
        call attributes_write( xgatt_data, 0, 18, "ENTER NUM (0-9):\n" )	
    end if
end if 
```
#### Evaluate Input (connected = 9) 

This section evaluates the input entered by the user.
If the ```use_rssi``` value is set to ```1``` then the current rssi value is averaged with the previous rssi value to get a more consistent rssi reading since the rssi value can vary quite substantially. Then the rssi average is checked against the user defined rssi condition for sending the sms. If it average rssi value is smaller than the user defined condition, the current rssi average is displayed on the app for the user, and the connected variable is set to 10. If the rssi average is higher than the user defined value, the rssi average is just displayed and the connected variable remains the same so that on the next iteration of the loop the same averaging and checking procedure happens.

If the rssi value is not being used, then the sms is just sent as there is no comparison required. The connected variable is then set to -1 so that the entire procedure starts from the beginning.
  
The code snippet for this section is shown below:
```python
# If the prompt for the sms message is open on the Telit
if connected = 9 then
    if use_rssi = 1 then 
        # Get the rssi strength
        call connection_get_rssi( 0 )( conn_handle, rssi ) 
                
        # Calculate the average of the last 2 values (can extend to more for more accuracy) 
        rssi_average  = ( ( ( rssi_average * rssi_counter ) - rssi_previous ) + rssi ) / rssi_counter
        rssi_previous = rssi
                
        # Increment counter
        if rssi_counter < 2 then 
            rssi_counter = rssi_counter + 1 
        end if
                
        # Check rssi strength against user defined value
        if rssi_average < rssi_value then                    
            # Display RSSI value
            call display_rssi()
        
            # The sms can be sent
            connected = 10
        else 
            # Display the RSSI value 
            call display_rssi()
        end if 
    else 
        # Using user input condition, just send sms
        call send_sms()
                
        # Reset system (waiting for user to send 'START')
        # NOTE : If you want to be able to constantly send messges to the Telit module from
        #        the app instead of restarting, then set connected = 11 instead 
        connected = -1
    end if
end if 
```

####Display RSSI Procedure

The RSSI average value is an 8 bit unsigned integer value, and needs to be converted to ASCII so that it's value can be displayed to the user on the app. The ```rssi_average``` variable if first converted to a decimal value and the sign is swapped - since the unsigned integer variable doesn't have a sign. Each of the units are then extracted out and the result is sent to the app for display.
 
```python
# Displays the rssi value
procedure display_rssi()
    
    # Convert 'Hex' to decimal and swap sign
    rssi_temp = -1 * ( rssi_average - 256 )
    
    # Extract the decimals 
    rssi_tens = ( rssi_temp / 10 )
    rssi_ones = rssi_temp - ( 10 * rssi_tens )

    # Convert to ASCII for display, add a negative
    rssi_display( 0 : 1 ) = "-"
    rssi_display( 1 : 1 ) = rssi_tens + 48
    rssi_display( 2 : 1 ) = rssi_ones + 48
    rssi_display( 3 : 1 ) = "\n"

    # Send user an information messgae
    call attributes_write( xgatt_data, 0, 4, rssi_display( 0 : 4 ) )
end
```
####Send SMS Procedure

The SMS buffer is sent over UART from the BLE module to the Telit module. To actually send the SMS on the Telit module the Control-Z sequence is required. This is the __SUB__ character using ASCII codes and has the hex value if 1A, hence one byte with the value of 1A is send after the SMS buffer telling the Telit module to send the SMS.  
A message is then sent to the app to inform the user that the SMS has been sent.   
The code snippet for this section is shown below:

```python
# Tells the Telit module to send an SMS
procedure send_sms()
    
    # Disable RX watermarks
    call system_endpoint_set_watermarks( 5, 0, $ff )
			
    # Send the sms and the CTRL-Z character to the Telit 
    call system_endpoint_tx( 5, 12, sms( 0 : 12 ) )	
    call system_endpoint_tx( 5, 1, "\x1a" )	

    # Tell the user that the message has sent
    call attributes_write( xgatt_data, 0, 9, "SMS SENT\n" )
end 
```

#### Send SMS (connected = 10)

This section sends the sms if the ```use_rssi``` variable is set to 1. If it is set to 0 then the sms would have already been sent in the previous section (when connected = 9). This section simply calls the ```send_sms()``` procedure (see above). It then sets the connected variable to -1 so that the application starts from the beginning, prompting the user with the "'START' TO BEGIN" message. The code snippet for this section is shown below:

```python 
# If the sms can be sent when using RSSI
if connected = 10 then
    # Send sms 
    call send_sms()

    # Reset system (waiting for user to send 'START')
    # NOTE : If you want to be able to constantly send messges to the Telit module from
    #        the app instead of restarting, then set connected = 11 instead
    connected = -1
end if
```

### Event Attributes Value Listener

The ```attributes_value``` event listener listens for incomming messages from the Bluetooth connection, so each time the app sends a message this event listener will execute. 

#### Check Event Cause

The event listener first checks that the even was triggered due to a change in the ```xgatt_data``` variable in the GATT database.  
If there was a change to the variable then the app has sent a message and it must be received.  
The value is moved to the ```out``` buffer and the length of the ```out``` buffer is set.  
The code snippet for this section is show below:
```python
# Executed when there is incoming data from a bluetooth connection
event attributes_value( connection, reason, handle, offset, value_len, value_data )
    # Check that the data was written to xgatt
    if handle = xgatt_data then 
        # Copy the data from GATT database to out variable
        out( 0 : value_len ) = value_data( 0 : value_len )

        # Copy the length
        out_len = value_len
    end if

    # Rest of function ...
end 
```

#### Get Cellphone Number (connected = 6)

This section is executed if the program has asker the user for a cellphone number and the user has responded.  
The received number is stored and the length of the number is saved.  
The user is then informed that the number has been saved by sending a response over the Bluetooth connection with the ```attributes_write``` command.  
A response is then sent to the connected device to let it know that the message is sent has been received. This is like sending an ACK.  
The ```connected``` buffer is then set to 7 to indicate that the number has been received.  
The code snippet for this section is shown below:
```python
# Executed when there is incoming data from a bluetooth connection
event attributes_value( connection, reason, handle, offset, value_len, value_data )
    
    # Previous parts of event listener ...

    # If the cell number has been asked for
    if connected = 6 then
        # Store the cell number
        memcpy( cell( 0 ), out( 0 ), out_len )

        # Set the cell buffer length
        cell_len = out_len 

        # Tell the user that the number is saved
        call attributes_write( xgatt_data, 0, 13, "NUMBER SAVED\n" )
		
        # Let the device know that we have received the response
        call attributes_user_write_response( 0, 0 )	

        # Set that this stage of the testing is finished
        connected = 7
    end if 
end
```
	
#### Set SMS Buffer (connected = 8)

The section used the stored cellphone number to setup the relevant SMS buffers so that the Telit module can send them.  
First the ```setup_sms``` procedure is called to do the SMS initialization (the details of the procedure are shown below). Then if the ```use_rssi = 1``` the input from the user is stored in a temporary variable, since it is ASCII, which is converted to an integer by the ```rssi_convert``` procedure (details below). The ```sms``` buffer is then set.
  
If ```use_rssi = 0``` then the number between 0 and 9 that was entered by the user is checked. Since the value is an ASCII character, the value is compared with $35 which is the hex value for 5. The ```sms``` buffer is then set accordingly.  
Lastly the ```connected``` variable is set to 9, telling the rest of the program that the sms buffer has been set and that it can be sent.


The code snippet for this section is shown below:
```python
# If the user entered a number
if connected = 8 then 	

    # Setup the sms message
    call setup_sms()

    # If the RSSI value is being used 
    if use_rssi = 1 then  	
        # Get the RSSI input from the user
        memcpy( rssi_input( 0 ), out( 0 ), out_len )
		
        # Convert the ascii rssi_input to an int
        call rssi_convert()
 
        # Set the sms buffer
        sms( 0 : 12 ) = "Out of range"

        # Set that the sms buffer has been set
        connected = 9
    else
        # Check what the users response to the 
        # 0 - 9 number prompt was
        if out( 0 : 1 ) < $35 then 
            # Set the sms buffer
            sms( 0 : 12 ) = "Less than 5!"		
	
            # Set that the sms buffer has been set
	    connected = 9
        else
	    # Set the sms buffer
            sms( 0 : 12 ) = "More than 5!"
				
	    # Set that the sms buffer has been set			
	    connected = 9
        end if
    end if
end if
```

####Setup SMS Procedure

First the 'AT+CMGF=1' command is sent to the Telit module to set it to text mode. This is because the Telit module has 2 modes of operation : 
*  Text - Text mode allows the SMS commands such as the cellphone number and the message to be sent as text.
* PDU - PDU mode requires the SMS commands to be sent using hex.  
  
To send an SMS using the Telit the 'AT+CMGS="cellno"' command must be sent, so the cellphone number entered by the user is added to the ```sms_comm``` buffer. Since the Telit needs the return carriage at the end of a message to register the command the return cariiage, '\r', is then sent.  

__Note__: It is normally easier to append the return carriage to the end of the original message, however, the BLE module can only send and receive a maximum of 20 bytes. Since the ```sms_comm``` buffer was already 20 bytes the return carriage was send after the ```sms_comm``` buffer.

The code snippet is given below:
```python
# Procedure for setting up the SMS message 
procedure setup_sms()

    # Disable RX watermarks
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Send command to Telit telling it we want to use strings
    call system_endpoint_tx( 5, 10, "AT+CMGF=1\r" )
	 
    # Define the string value of " 
    icomma( 0 : 1 ) = $22

    # Copy the cell number into the SMS command
    memcpy( sms_comm( 9 ), cell( 0 ), cell_len ) 

    # Add in the quotes (" character) around 
    # the cellphone number
    memcpy( sms_comm( 8  ), icomma( 0 ), 1 )			
    memcpy( sms_comm( 19 ), icomma( 0 ), 1 )
		
    # Send the SMS command followed by the return carriage
    call system_endpoint_tx( 5, 20, sms_comm( 0 : 20 ) )
    call system_endpoint_tx( 5, 1, "\r" )
end 
```

####RSSI Convert Procedure

The value received from the user's device is a 2 byte ASCII string which holds the number entered. This must be converted to a representation that can be understood by the BLE module. The BLE module will use 2's compliment for comparison. First the tens value is extracted from the ```rssi_input``` varaible, and is then converted from its ASCII representation to a integer representation. The same is then done for the ones value. The two values are then put together to make a singe value which is stored in ```rssi_value```. To account for the two's complement, and since the RSSI value is always a negative but the user is asked for a positive value, the ```rssi_value``` is subtracted from 256. The following table gives some example of two's complement rssi values and the decimal equivalent.

| 2's Complement RSSI | BGScript Decimal |
|:--:|:--:|
|-10 | 246|
|-20 | 236 |
|-30 | 226 |
|-40 | 216 |
|-50 | 206 |
|-60 | 196 |
|-70 | 186 |
|-80 | 176 |
|-90 | 166 |

The code snippet for the conversion is given below:
```python
# Converts a 3 byte ASCII value to an int
# Value to convert is rssi_input
procedure rssi_convert()
	
    # Convert tens component to int
    temp_tens = rssi_input( 0 : 1 ) - 48
    
    # Convert ones component to int
    temp_ones = rssi_input( 1 : 1 ) - 48

    # Add the values together
    rssi_value = ( temp_tens * 10 ) + temp_ones

    # Incorporate negative of RSSI and two's complement
    rssi_value = 256 - rssi_value  
end 
``` 

####Check for Start 

This section checks if the user has sent the 'START' message so that the checks for determining the state of the Telit module can begin. If the message sent by the user matches the string 'START' then the connected variable is set to 0 so that the Telit module checks begin and the start variables are reset. If the message does not match the 'START' string, the state remains the same and a message telling the user that an incorrect message was sent, is sent to the user. The code snippet for this section is given below.

```python
if can_start = iters_till_start_displayed then
    # Check if the message says 'START'
    if memcmp( out( 0 ), start( 0 ), 5 ) then 
        connected           = 0
        can_start           = 0
        start_displayed     = 0
        call attributes_write( xgatt_data, 0, 9, "STARTING\n" )
        call attributes_user_write_response( 0, 0 ) 
    else
        call attributes_write( xgatt_data, 0, 20, "'START' NOT ENTERED\n" )
        call attributes_user_write_response( 0, 0 ) 
    end if
end if
```

###Event Connection Disconnected

When the bluetooth connection between the BLE module and the device that is running the app is lost, a disconnection event occurs. When this happens the BLE is set to start advertising again so that the app can find the BLE module. Additionally, ```telit_reset``` procedure is called to leave the Telit module in a known state, and the start variables are reset so that when the connection is re-established the application proceeds from the beginning. The code snippet for this section is given below:

```python
# Executed when the connection is lost 
event connection_disconnected( connection, reason ) 
    # Reset Telit bu flushing the sms buffer
    call reset_telit()

    # Reset BLE module
    connected                   = -1
    can_start                   = 0
    start_displayed             = 0
    iters_till_start_displayed  = 8         # Wait longer before displaying start message

    # Disable all watermarks
    call system_endpoint_set_watermarks( 5, 0, 0 )

    # Set the device to advertise so that a connection can be re-established
    call gap_set_mode( gap_general_discoverable, gap_undirected_connectable )
end 
``` 

####Reset Telit Procedure

The ```reset_telit()``` procedure sends a hex 1B value to the telit module. If the application disconnects while the sms buffer of the Telit module has a message (i.e the Telit module is waiting for a 1A message so that it can send the sms in the buffer), then when the BLE tries to send UART commands to it, it will not respond. By sending 1B to the Telit module, it is being told that any message in the buffer should be discarded. If the Telit module not in the state where it is waiting for the 1A command, then sending 1B will have no effect as it will not be registered as a valid command by the Telit module. The code snippet for this section is given below.

```python
# Reset Telit so state is known
procedure reset_telit()

    # Disable watermarks
    call system_endpoint_set_watermarks( 5, 0, $ff )

    # Reset Telit sms buffer
    call system_endpoint_tx( 5, 1, "\x1b" )
end 
```

###Event System Endpoint Watermark Tx  

For transmitting data Bluegiga uses a concept called watermarks. See the Bluegiga API at [[2]#references] for how watermarks work if you do not understand the code snippets in the following two sections.

The event listener is executed when data is needed to be transferred from the BLE module to the Telit module, this is when the app has sent data to the BLE module and the ```out``` buffer has data.  
The event listener checks that the correct watermark handle (5) caused the event listener to interrupt. It then transmits whatever data is in the ```out``` buffer over UART to the Telit module.  
If the ```connected``` variable is equal to 11 then is also sends an acknowledge to the app telling it that it has sent the data over UART to the Telit module. As described in the sections previously, ```connected``` is only set to 11 after the app has done the initialisation and interacted with the user and is an option provided so that the app can communicate with the Telit module if desired.  
The length of the ```out``` buffer is then set to 0 so that no data will be sent over UART until new data is received from the app.  
The code snippet for this section is given below:
```python
# Executed when data must be sent over UART
event system_endpoint_watermark_tx( endpoint, size )
    # Check that the endpoint is for UART
    if endpoint = 5
        # Write the data from the out variable to UART
        call system_endpoint_tx( 5, out_len, out( 0 : out_len ) )

        # Write a response to the device on the other side 
        # of the bluetooth connection (iOS or android device)
        # if the sending of an SMS is finished
        if connected = 11
            call attributes_user_write_response( 0, 0 )
        end if 

        # Reset the length of the output data to 0
	out_len = 0
    end if
end 
```
 
###Event System Endpoint Watermark Rx

The event listener is executed when data is available from the Telit module over UART.  
The event listener check that the handle is correct (5) and sets the size of the received input buffer.  
The BLE module can only receive 20 bytes of data at a time from the UART connection, so the event listener checks if the received input is larger than 20 bytes. If it is larger than 20 bytes then only the first 20 bytes are received.  
The data from the UART is then stored in the ```in``` buffer.  
If the ```connected``` variable is 11, indicating that the SMS has been sent and that that communication between the app and the Telit module should still be available, then the received data is written to the ```gatt_data``` variable in the GATT database which will allow the app to receive it.  
The code snippet is given below:
```python
# Executed when there is data available from UART
event system_endpoint_watermark_rx( endpoint, size )
    # If the endpoint is the UART endpoint
    if endpoint = 5
        # Set the length of the input data
        in_len = size

        # Since we can only have 20 bytes of data, check this
        if in_len > 20 then 
            # If too much data, set the length to the max amount
            in_len = 20
        end if 

        # Disable RX watermark
        call system_endpoint_set_watermarks( 5, 0, $ff )

        # Get the data from the UART
        call system_endpoint_rx( 5, in_len )( result, in_len, in( 0 : in_len ) )

        # Write the result to the device on the other side of the bluetooth
        # connection, if the SMS has been sent and the communication between the 
        # app and the Telit module must not close
        if connected = 11 then 
            call attributes_write( xgatt_data, 0, in_len, in( 0 : in_len ) ) 
        end if
    end if
end 
```

###Event Attributes Status

The event listener checks if the remote device has enabled data reception. If the remote device (the app) is not allowing data to be received then there is no point in getting the data for the Telit module as the app is not interested in the data, so the data is not important.  
If the app changes its state and does want to receive data, then the RX watermark is enabled so that any data from the Telit module is received and shown to the app.  
__Note__: This will only affect the operation of the app after the SMS has been sent (if ```connected = 11```. Before the SMS has been sent the watermarks are manually set to the necessary values to send or receive data to/from the Telit module so that the main intention of the example is tun successfully.  
The code snippet is given below:
```python
# Executed when the device on the other side of the bluetooth connection 
# changes its Client Characteristic Configuration value changes (the 
# device on the other side should do this by itself)
event attributes_status( handle, flags )
if handle = xgatt_data then
    if flags & 2 then
        if connected = 11 then
            # If the indicators are enabled : 
            # Set the RX watermark to trigger when 1 byte is received
            call system_endpoint_set_watermarks( 5, 1, $ff )
        end if
    else 
        # If the indicators are disabled :
        # Disable the RX watermarks
        call system_endpoint_set_watermarks( 5, 0, $ff )
    end if
end if
end
````
  
###Event Attclient Indicated

The event listener is executed when the remote device (the app) acknowledges the data that was sent to it.  
The RX watermark is then set to allow more data so that the any data that is still being received from the Telit module can be received by the BLE module and then sent to the app.  
The code snippet is given below:
```python
# Executed when the remote device acknowledges data reception
event attclient_indicated( connection, attrhandle )
    if attrhandle = xgatt_data then 
         # Enable the RX watermark for 1 byte so that 
         # more data can be received over UART
         call system_endpoint_set_watermarks( 5, 1, $ff )
		
         # Reset the amount of data that was received from UART
         in_len = 0
    end if
end
```

##References 

[1: EVK2 WAB Getting Started Guide](www.semiconductorstore.com)  
[2 : Bluegiga API Reference ](https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module/) 