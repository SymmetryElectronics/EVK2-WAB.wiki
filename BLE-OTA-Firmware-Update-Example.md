This page explains the OTA firmware update for a BLE module using the EVK WAB. 

# Contents

* [Using the Example](#using-the-example)
* [References](#references)

# Using the Example

Updating the BLE module Over-The-Air with the WAB is the same as when using the Bluegiga DBKLE module. The software components are exactly the same as for the example provided by Bluegiga, however, minimal set up is required for the WAB.

*  Set the **EXT FLASH** switch (S7) on the board to **ON**.
*  Connect the DBKLE module debug output to the WAB using the programming header (J6).
*  Download the OTA example [[1](#references)] from Bluegiga and compile the appropriate example for your BLE module. 

The WAB, with the attached BLE module, will now be ready for OTA updating. Follow the instructions provided by the Bluegiga application note for [Implementing OTA Firmware Upgrade](https://www.bluegiga.com/en-US/products/ble112-bluetooth-smart-module/)

# References

[1. Bluetooth Smart Software: Example Applications, Configurations and Demos](https://www.bluegiga.com/en-US/products/ble112-bluetooth-smart-module/)