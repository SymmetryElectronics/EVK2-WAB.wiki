This page aims to familiarize you with all the basic commands required to use the EVK2 WAB. It also explains where you can get any required drivers and download software related to the EVK2 WAB.

#Contents 

[Upload BG Script to BLE Module](#upload-bg-script-to-ble-module)

[Terminal Communication with Telit Module](#terminal-communication-with-telit-module)

[Load Python Script on Telit Module](#load-python-script-on-telit-module)

[Additional Drivers and Software](#additional-drivers-and-software)

#Upload BG Script to BLE Module

The Bluegiga BLE modules have microprocessors embedded which can execute scripts written using the Bluegiga BGScript language. The process of uploading a script to the BLE module is simple, and uses the Bluegiga SW Update tool, which can be found at [Bluegiga's website](https://www.bluegiga.com/en-US/products/software-bluegiga-bluetooth-smart/). You can also get the SDK from the site which comes with example applications. 

Open the Bluegiga SW Update tool. To compile and upload a script to the BLE module you will need 3 things:

1. To ensure that the CC debugger is working.
2. To select the bgproj file for the project.
3. To select the BGbuild executable for the SW Update tool.

The following image shows an example of the Bleegiga SW Update tool and the required fields:

| ![alt text](https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/TelitBleDemo/TelitBleCompile.png) |
|:----:|
|Screenshot of Bluegiga SW Update tool |

The top selectable field is the CC debugger. If you try to update and there is a problem, the green part of the GUI will turn red and an error message will be displayed.

The middle field is where you select the bgproj file that you wish to use.

The BGBuild field is in the top left corner. You can set the Bluegiga SW Updater to manually select the BGBuild executable, however, often it cannot find it and you will have to select it yourself. You only need to do this once. The executable is in the __bin__ folder of wherever the SW Updater was installed.

Once these are all set, the script can be uploaded to the BLE module. Click __update__ and the script should upload. If there are any errors the SW Update tool will inform you of the error.

#Terminal Communication with Telit Module

#Load Python Script on Telit Module

#Additional Drivers and Software