This Software User Guide aims to familiarize you with the software basics of the EVK2 WAB. It is not meant to replace any of the Telit or Bluegiga software guides, but rather to give a quick introduction to the basics and explain the Symmetry examples in more detail. Please refer to the Bluegiga and Telit module documentation for a more detailed explanation of the module software.

#Contents 

* [Host Processor](#host-processor)
* [Upload Firmware to BLE Module](#upload-firmware-to-ble-module)
  * [Using the External Programming Connector (J6)](#using-the-external-programming-connector-j6)
    * [Connecting the DBKLE Board](#connecting-the-dbkle-board)
    * [Connecting the CC Debugger](#connecting-the-cc-debugger)
    * [Uploading the Firmware](#uploading-the-firmware)
  * [Installing BG Projects](#installing-bg-projects)
  * [No CC Dubugger ot DBKLE Available](#what-if-i-dont-have-a-cc-debugger-or-dbkle-board)
* [Terminal Communication with Telit Module](#terminal-communication-with-telit-module)
  * [Set up](#set-up)
  * [Running](#running)
* [Load Python Script on Telit Module](#load-python-script-on-telit-module)
* [Additional Drivers and Software](#additional-drivers-and-software)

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

## Installing BG Projects

Once the connection is complete, install and then open the Bluegiga SW Update tool, an example image is shown below. To compile and upload a script to the BLE module you will need to:

* To select the bgproj file for the project.
* To select the BGbuild executable for the SW Update tool.

These are shown in the image below:

| ![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/TelitBleCompile.png) |
|:----:|
|Screenshot of Bluegiga SW Update tool |

The top selectable field is the CC debugger. If the connection was performed correctly the SW Updater will find the CC debugger. If you try to update and there is a problem, the green part of the GUI will turn red and an error message will be displayed.

The middle field is where you select the bgproj file that you wish to use.

The BGBuild field is in the top left corner. You can set the Bluegiga SW Updater to manually select the BGBuild executable, however, often it cannot find it and you will have to select it yourself. You only need to do this once. The executable is in the __bin__ folder of wherever the SW Updater was installed.

Once these are all set, the script can be uploaded to the BLE module. Click __update__ and the script should upload. If there are any errors the SW Update tool will inform you of the error.

## What if I Don't have a CC Debugger or DBKLE board?

The Bluegiga SW Updater cannot be used without either a CC Debugger or a DBKLE board.

#Terminal Communication with Telit Module

## Set up
For communicating with the Telit module via the terminal, the EVK2 and EVK2 WAB need to be correctly set up. There are two settings for the EVK2 board, which are:

1. USB connection to the PC
2. RS232 connection to the PC

You will need to make sure that the RS232/USB switch jumpers on the EVK2 are correctly set for the method that is being used. Consult the UART section of the [Hardware Guide]( https://github.com/SymmetryElectronics/EVK2-WAB/wiki/Hardware-User-Guide#33-uart) to check this. 

On EVK2 WAB, set the UART switch (left hand side of the board) to the __EV <-> TE__ (top) position which will allow for UART communication between the Telit connected to the EVK2 WAB and the EVK2 itself.

## Running

When the set up is complete, open a terminal communication application (for example realterm on Windows, gtkterm on Linux, or screen on Linux or Mac) and set the baud rate to 115200, which is the default for the Telit module.

In the configuration on the terminal program, make sure that the interface which the USB or RS232 cable is connected to is correct (for example it may be USB1 or COM).

The Telit can now be communicated with by sending messages to it. 

__Note__: By default the Telit module is set to echo, which means that it will first send back the command you sent it before sending the response. To disable this, send __"ATE0\r"__. The __\r__ in this case will be the __"ENTER"__ key.

To check that everything is working, send __"AT\r"__, to which the Telit module should respond with "OK".

#Load Python Script on Telit Module

#Additional Drivers and Software