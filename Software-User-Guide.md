A pdf version of this guide is available here: [WAB1 Software User Guide rev1.pdf](http://www.semiconductorstore.com/pages/asp/DownloadAttachment.asp?d=85286&e=i)

This Software User Guide aims to familiarize you with the software basics of the EVK2 WAB. It is not meant to replace any of the Telit or Bluegiga software guides, but rather to give a quick introduction to the basics and explain the Symmetry examples in more detail. Please refer to the Bluegiga and Telit module documentation for a more detailed explanation of the module software.

#Contents 

* [Host Processor](#host-processor)
* [Upload Firmware to BLE Module](#upload-firmware-to-ble-module)
  * [Using the External Programming Connector (J6)](#using-the-external-programming-connector-j6)
    * [Connecting the DBKLE Board](#connecting-the-dbkle-board)
    * [Connecting the CC Debugger](#connecting-the-cc-debugger)
    * [Uploading the Firmware](#uploading-the-firmware)
  * [DFU Update](#dfu-update)
    * [Using the USB Port](#using-the-usb-port)
    * [Using the UART Port](#using-the-uart-port)
    * [Over the Air (OTA)](#over-the-air)
* [Terminal Communication with Telit Module](#terminal-communication-with-telit-module)
  * [Hardware Setup](#hardware-setup)
    * [Type B USB Connector on EVK2](#type-b-usb-connector-on-evk2)
    * [Top DB9 RS232 Connector on EVK2](#top-db9-rs232-connector-on-evk2)
    * [Mini USB Connector on Telit Interface Board](#mini-usb-connector-on-telit-interface-board)
  * [Terminal Application](#terminal-application)
* [Examples](#examples)
  * [Telit-BLE Commmunication](#telit-ble-communication)
  * [External Temp Sensor](#external-temp-sensor)
  * [ADC Potentiometer](#adc-potentiometer)
  * [OTA Update](#ota-update)
  * [Buttons](#buttons)
* [References](#references)

#Host Processor

The EVK2 WAB kit has a number of options for which module or processor can run the host application. The choice is up to the user:
* An external processor (such as a PC or micro) can be used as the host. In this configuration the Telit module can be controlled via AT commands and the Bluegiga module via the Bluegiga API protocol.
* The Bluegiga module can be used to run a script (in BGScript format), and control the Telit module via AT commands. This method was used to create the examples in this document, because it allows the example
to run without any additional hardware. The BGScript format is also easy to understand and can quite easily be ported to your chosen host processor.
* Some of the Telit modules allow the user to run a Python script on the module, which can then act as the host.

#Upload Firmware to BLE Module

The Bluegiga BLE modules have microprocessors embedded which can execute firmware written using the Bluegiga BGScript language. There are several methods of loading the firmware onto the BLE modules. Each of these methods are described below.

## Using the External Programming Connector (J6)

This is the easiest way to upload a script to the BLE module. The following external programming devices can be used with this kit:

* Bluegiga DBKLE board, available here: [Bluegiga DBKLE Board](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50102)
* Texas Instruments CC debugger, available here: [TI CC Debugger](http://www.ti.com/tool/cc-debugger)

This method uses the Bluegiga SW Update tool, which can be found on the [Bluegiga website](www.bluegiga.com). You can also get the SDK from the site which comes with example applications.

__Note:__ The programming connector is not shrouded, so there are two possible orientations in which the female connector of the programmer can be inserted. If your programmer does not pick up the Bluegiga module, try turning the connector around. This will not cause any damage to the parts.

### Connecting the DBKLE Board

You will need to connect the Bluegiga DBKLE board to the EVK WAB through the programming interface. Perform the following steps to set up the connection:

* Connect the BLE carrier board to the EVK2 WAB
* Power on the EVK2 WAB
* Connect a USB cable from the __PC__ to the __DEBUGGER__ port on the DBKLE board
* Set the __DEBUGGER__ switch on the DBKLE to the __OUTPUT__ (right) position
* Connect a ribbon cable from the __DEBUGGER OUTPUT__ port (bottom right) of the DBKLE to the programming interface port on the EVK2 WAB (J6)
* On the DBKLE board press the __RESET DEBUGGER__ button. If the light goes green, you have performed the connection set up correctly

### Connecting the CC Debugger

Alternatively, you can connect the Texas Instruments CC Debugger directly to the External Programming Connector (J6) of the EVK2 WAB. Perform the following steps:

* Connect the BLE carrier board to the EVK2 WAB
* Power on the EVK2 WAB
* Connect a USB cable from the __PC__ to the __CC Debugger__
* Connect the ribbon cable from the __CC Debugger__ to __J6__ on the EVK2 WAB

### Uploading the Firmware

Once the connection is complete, install and then run the Bluegiga SW Update Tool, an example image is shown below. To compile and upload a script to the BLE module:

* Click on __Browse__ and select the bgproj file for the project (BLE113-project.bgproj in the example below)
* Click on __Update__

| ![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/TelitBleCompile.png) |
|:----:|
|Bluegiga SW Update tool successful upload|

If the connection was performed correctly the SW Updater will find the CC debugger. The SW Update tool will show the same CC Debugger port whether you are using the CC Debugger or the DKBLE, because the DKBLE board has a CC Debugger built in.

If the below error message is displayed, you have to manually select the BGBuild.exe file. Click on the __BGBuild__ menu in the top left corner, choose __Select Manually__ and navigate to the BGBuild.exe file in your installation folder. By default, it should be located here: C:\Bluegiga\ble-1.3.2-122\bin\bgbuild.exe

| ![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/BleUpdateError.png) |
|:----:|
|Bluegiga SW Update tool no BGBuild|

Once these are all set, the script can be uploaded to the BLE module. Click update and the script should upload. If
there are any errors the SW Update tool will inform you of the error.

## DFU Update

Bluegiga knowledge base articles for updating the BLE module firmware using DFU can be found here [Bluegiga DFU update](https://bluegiga.zendesk.com/entries/42713448--REFERENCE-Updating-BLE-module-firmware-using-UART-DFU). The sections below will provide a simplified version.

It is important to note the limitations of updating the firmware using DFU. Areas of the configuration which cannot be modified when using DFU are:

*  __Bootloader__ 
*  __Hardware setup__

Not being able to change the bootloader means that if the project is configured to boot using UART, then it cannot also be booted using USB, and vice versa.

Not being able to change the hardware setup means that once the peripherals used by the project have been set, they cannot be changed. For example, if the UART interface (in the ```hardware.xml``` file) is set to use the API endpoint (```endpoint="api"```) then you cannot use the DFU update to change the endpoint to none (```endpoint="none"```).

__Note:__ BLE modules can use either the BGAPI or BGSCript, and only one can be enabled at a time, so if BGScript is being used then the BGAPI cannot be, and vice versa. Furthermore, the BLEGUI needs the module to use BGAPI (which means setting ```enpoint="api"``` for the __USB__ or __UART__ interface in the ```hardware.xml``` file), which means that you cannot use the BLEGUI to update the firmware using DFU if your project uses BGScript. 

As a result, using the DFU update procedure is not recommended.

### Using the USB Port

The BLE module will need to have firmware already flashed (uploading using the CC debugger) which allows the module firmware to be updated using USB DFU. This means:

* In the ```.bgproj``` file there is __NO__ line that allows uart bootloading (the line ```<boot fw="bootuart"/>``` must not be present).
* In the ```hardware.xml``` file the module must be configured to enable the BGAPI endpoint for usb (the line ```<usb enable="true" endpoint="api"/>``` must be present).

The USBCDC example provided in the BLE SDK has the correct configuration. The rest of this example has the USBCDC example pre-flashed (uploaded using the CC debugger).

Next, connect a USB mini cable to the WAB and open the BLEGUI. Since the API endpoint is being used, the BLEGUI can detect the device. From the menu at the top of the window, you should be able to select the device (__Bluegiga Bluetooth Low Energy__ in the image below), and can then attach it. To verify the connection, select __Commands -> Info__ from the menu at the top of the screen. You should then see a log similar to that at the bottom of the image below.

| BLEGUI Screen for USB DFU |
|:--:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/usb1.png|width=600px]]|

Next select __Commands -> DFU -> Boot into DFU mode__ (make sure that you are in the __USB Bootloader__ tab). This will cause the device to be detached (at the top of the screen it will say __Disconnected__ in a red box). You should also note that the command was issued in the log at the bottom of the screen. All shown in the image below.

| BLEGUI Screen for DFU Reboot |
|:--:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/usb2.png|width=600px]]|

You can verify that the device is still recognized by Windows by going to __Device Manager__ and looking under __libusb devices__. You should see __Bluegiga Bluetooth Low Energy DFU__, as in the following image.

| BLEGUI Screen for DFU Device |
|:--:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/usb3.png|width=600px]]|

__Note:__ If you select __Refresh__ to try and reattach the device, the device will not be available. This is __not a problem__, as we just verified that windows recognizes the device.

In the DFU window of the BLEGUI, select __Browse__ and choose the ```.hex``` file you would like to flash to the module (The ```.hex``` file from the USBCDC example was used). Then make sure that 

* VID = 2458
* PID = FFFE

Then select __Upload__ and the firmware will be flashed to the BLE module. You should see a __Finished__ message in the BLEGUI DFU window, as shown below.

| BLEGUI Screen for DFU Device |
|:--:|
|[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/usb4.png|width=600px]]|

You can then __Refresh__ the list of available ports are the top of the BLEGUI, and you should again find the __Bluegiga Bluetooth Low Energy__ device.

### Using the UART Port

As mentioned above, since the BLE module can only use either BGAPI or BGScript, the DFU update is limited as it does not allow you to perform a DFU update using the BLEGUI if the project uses BGScript. This is because the module needs to boot into DFU mode to allow for a DFU update. When using BGAPI mode, the BLEGUI performs this operation when __Boot into DFU mode__ is selected. 

To allow for DFU update when using BGScript, the script provided with the project needs to be able to boot into DFU mode when some indication is given to the BLE module - for example writing to a specific variable in the GATT database or after a certain amount of time has passed. 

Bluegiga have provided a [knowledge base article](https://bluegiga.zendesk.com/entries/22810076--HOW-TO-Run-a-BGScript-application-on-the-BLED112-USB-dongle) for how to do this, however, they state that generally it is __not recommended__ and caution should be taken when doing this. It is better to use either the CC Debugger or DKBLE module to flash the project on the BLE module

### Over the Air

To update the firmware on the BLE module wirelessly using the Bluetooth connection, refer to the [OTA Update](#ota-update) section.

#Terminal Communication with Telit Module

During development it may be useful to communicate directly with the Telit module via a Terminal program. This allows you to control the Telit module by sending AT commands. For a detailed description of the AT commands for your Telit module, please download the “AT Commands Reference Guide” for your specific Telit module from the [Telit website](www.telit.com). Below are some examples of terminal programs that can be used:

|Operating System | Terminal Programs |
|:---------------:|:-----------------:|
| Windows         | Tera Term, Realterm, Putty |
| Linux           | Gtkterm, screen    |
| Mac             | screen             |

You can use this same method to connect an external host processor to the Telit module.

## Hardware Setup

There are three different physical ports that can be used for communicating with the Telit module via the terminal program.

| # | Physical port | Description |
|:-:|:-:|:-:|
| 1 | Type B USB connector on EVK2 | Connects to Telit UART, via a USB to UART converter (low speed) |
| 2 | Top DB9 RS232 connector on EVK2 | Connects to Telit UART (low speed) |
| 3 | Mini USB connector on Telit Interface board | Connects to Telit USB (high speed) |

These are shown below:

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/Hardware.png|width=700px]]

### Type B USB connector on EVK2

For this option, set the jumpers on the EVK2 to USB and the UART switch on the EVK2 WAB to EV <-> TE as shown below.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/TypeB.png|width=700px]]
### Top DB9 RS232 connector on EVK2

For this option, set the jumpers on the EVK2 to RS232 and the UART switch on the EVK2 WAB to EV <-> TE as shown below.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Software%20Guide%20Images/Rs232.png|width=700px]]

### Mini USB connector on Telit Interface board

No additional settings are needed on the EVK2 or the EVK2 WAB boards, because this method connects directly to the Telit module.

## Terminal Application

When the hardware setup is complete, open the terminal application and set the baud rate to 115200, which is the default for the Telit modules. In the configuration of the terminal program, make sure that the interface which the USB or RS232 cable is connected to is correct (for example it may be USB1 or COM3). The Telit module can now be communicated with by sending AT commands to it. Below is a simple example using Tera Term on a Windows PC. For further help using AT commands with the Telit module please consult reference [[1](#references)]. For detailed information, see the Software User Guide or AT Commands Reference Guide for your specific Telit module, available from the [Telit website](www.telit.com).

__Note:__ By default the Telit module is set to echo, which means that it will first send back the command you sent it before sending the response. To disable this, send __"ATE0\r"__. The __\r__ in this case will be the __"ENTER"__ key. To check that everything is working, send __"AT\r"__, to which the Telit module should respond with __"OK"__.

# Examples

These examples are supplied on the USB stick that is included with the EVK2 WAB kit. On the USB stick, navigate to SourceCode -> BLE Examples. The entire SourceCode folder is also available from the EVK2 WAB product page on [www.semiconductorstore.com](www.semiconductorstore.com).

Each of the examples have their own wiki page, which can be referred to for detailed explanations of the examples.

## Telit-BLE Communication

Please refer to [[Telit BLE Communication Example]].

## External Temp Sensor

Please refer to [[External Temperature Sensor Example]].

## ADC Potentiometer

Please refer to [[ADC-Potentiometer Example]].

## OTA Update 

Please refer to [[BLE OTA Firmware Update Example]].

## Buttons 

Please refer to [[External Button Usage Example]].

# References

1. Symmetry EVK2 WAB Hardware User Guide, available from [www.semiconductorstore.com](www.semiconductorstore.com)
2. Symmetry EVK2 WAB Getting Started Guide, available from [www.semiconductorstore.com](www.semiconductorstore.com)