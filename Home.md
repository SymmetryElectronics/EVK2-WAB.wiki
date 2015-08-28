<center>
<img src="https://github.com/X-Intellect/EVK2-WAB/blob/master/Images/SymmetryLogos/SymmetryLogoSmall.png"/>
</center>

Welcome to the Symmetry Electronics EVK2 WAB wiki!

This wiki aims to provide the latest content related to the EVK2 WAB (Wireless Add-on Board). If you have anything to add, feel free to do so. If you have any problems related to the EVK2 WAB please contact us by any of the means provided at the bottom of the page.

[[https://github.com/SymmetryElectronics/EVK2-WAB/blob/master/Images/Getting%20Started%20Guide%20Images/Cover%20Page2.jpg]]

## Overview

**What is the EVK2 WAB?**

The EVK2 WAB (Wireless Add-on Board) adds another wireless technology to the Telit EVK2. What is a Telit EVK2, do you ask? It's Telit's main evaluation platform for all of their cellular modules. It therefore allows you to easily and quickly evaluate a system using both a Telit Cellular module and Bluetooth Low Energy (Bluetooth Smart) technologies. Why then is it not called a Bluetooth Smart Add-on Board? That's because we plan to design different carrier boards that can add other wireless technologies besides Bluetooth Smart in the future.

**What the EVK2 WAB is NOT**

It is not an end product, but rather an engineering evaluation and education tool. We have made every effort to keep the examples as simple as possible, but some basic engineering and/or programming knowledge is assumed.

<iframe width="560" height="315" src="https://www.youtube.com/embed/8X7QiRLRQ40" frameborder="0" allowfullscreen></iframe>

## Where do I buy it?
The different EVK2 WAB kits are available from www.semiconductorstore.com here:

[WAB1](http://www.semiconductorstore.com/?utm_source=github&utm_medium=wiki&utm_term=semistore&utm_content=hplink&utm_campaign=github_wab): Cellular and Bluetooth Add-on Dev Board  
[WAB1-DKBLE-IN-A-BOX](http://www.semiconductorstore.com/pages/asp/item.asp?itemnumber=wab1&utm_source=github&utm_medium=wiki&utm_term=wab1&utm_content=pplink&utm_campaign=github_wab): Bluetooth Smart Development Kit with Wireless-Add-On Board  
[WAB1-DKBLE-3G-IN-A-BOX](http://www.semiconductorstore.com/Cart/pc/viewPrd.asp?idproduct=50858&utm_source=github&utm_medium=wiki&utm_term=wab1_dkble&utm_content=pplink&utm_campaign=github_wab): WAB1 with 3G Cellular and Bluetooth Smart Development Kit  
[WAB1-DKBLE-LTE-IN-A-BOX-ATT](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50857&utm_source=github&utm_medium=wiki&utm_term=wab1_dkble_lte_att&utm_content=pplink&utm_campaign=github_wab): WAB1 with AT&T 4G-LTE and Bluetooth Smart Development Kit  
[WAB1-DKBLE-LTE-IN-A-BOX-V-SM](http://www.semiconductorstore.com/pages/asp/Item.asp?ItemNumber=WAB1-DKBLE-LTE-IN-A-BOX-V-SM&utm_source=github&utm_medium=wiki&utm_term=wab1_dkble_lte_vsm&utm_content=pplink&utm_campaign=github_wab): WAB1 with Verizon LTE Cellular and Bluetooth Smart Development Kit  

## Product Compatibility 

The EVK2 WAB is designed to work with the following products from Symmetry, Telit and Bluegiga:

**Up to Revision 1.0:**

  * __Symmetry IN-A-BOX Cellular Dev Kits__:
    * LTE IN-A-BOX([AT&T](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50498&utm_source=github&utm_medium=wiki&utm_term=lte_in_a_box_att&utm_content=pplink&utm_campaign=github_wab), [Verizon with 3G](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50497&utm_source=github&utm_medium=wiki&utm_term=lte_in_a_box_verizon_3g&utm_content=pplink&utm_campaign=github_wab), [Verizon LTE Only](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50655&utm_source=github&utm_medium=wiki&utm_term=lte_in_a_box_verizon_lte&utm_content=pplink&utm_campaign=github_wab))
    * [3G IN-A-BOX](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=47341&utm_source=github&utm_medium=wiki&utm_term=3g_in_a_box&utm_content=pplink&utm_campaign=github_wab)
    * EVDO IN-A-BOX([Aeris](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48577&utm_source=github&utm_medium=wiki&utm_term=evdo_in_a_box_aeris&utm_content=pplink&utm_campaign=github_wab), [Sprint](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48570&utm_source=github&utm_medium=wiki&utm_term=evdo_in_a_box_sprint&utm_content=pplink&utm_campaign=github_wab), [Verizon](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48571&utm_source=github&utm_medium=wiki&utm_term=evdo_in_a_box_verizon&utm_content=pplink&utm_campaign=github_wab))
    * 1xRTT IN-A-BOX([Aeris](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48575&utm_source=github&utm_medium=wiki&utm_term=1xrtt_in_a_box_aeris&utm_content=pplink&utm_campaign=github_wab), [Sprint](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48568&utm_source=github&utm_medium=wiki&utm_term=1xrtt_in_a_box_sprint&utm_content=pplink&utm_campaign=github_wab), [Verizon](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48573&utm_source=github&utm_medium=wiki&utm_term=1xrtt_in_a_box_verizon&utm_content=pplink&utm_campaign=github_wab))
  * __Telit Products__:
    * [Telit EVK2](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=3834&utm_source=github&utm_medium=wiki&utm_term=evk2&utm_content=pplink&utm_campaign=github_wab)
    * Telit Interface Boards:
      * CE910-DUAL Interface Board ([Aeris](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48554&utm_source=github&utm_medium=wiki&utm_term=ce910_dual_interface_board_aeris&utm_content=pplink&utm_campaign=github_wab), [Sprint](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48505&utm_source=github&utm_medium=wiki&utm_term=ce910_dual_interface_board_sprint&utm_content=pplink&utm_campaign=github_wab), [Verizon](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48332&utm_source=github&utm_medium=wiki&utm_term=ce910_dual_interface_board_verizon&utm_content=pplink&utm_campaign=github_wab))
      * DE910-DUAL Interface Board ([Aeris](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48576&utm_source=github&utm_medium=wiki&utm_term=de910_dual_interface_board_aeris&utm_content=pplink&utm_campaign=github_wab), [Sprint](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48504&utm_source=github&utm_medium=wiki&utm_term=de910_dual_interface_board_sprint&utm_content=pplink&utm_campaign=github_wab), [Verizon](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=47950&utm_source=github&utm_medium=wiki&utm_term=de910_dual_interface_board_verizon&utm_content=pplink&utm_campaign=github_wab))
      * LE910 Interface Board ([AT&T](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50104&utm_source=github&utm_medium=wiki&utm_term=le910_interface_board_att&utm_content=pplink&utm_campaign=github_wab), [Verizon with 3G](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50363&utm_source=github&utm_medium=wiki&utm_term=le910_interface_board_verizon_3g&utm_content=pplink&utm_campaign=github_wab), [Verizon LTE Only](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50355&utm_source=github&utm_medium=wiki&utm_term=le910_interface_board_verizon_lte&utm_content=pplink&utm_campaign=github_wab), [Europe and Australia](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50104&utm_source=github&utm_medium=wiki&utm_term=le910_interface_board_eu_aust&utm_content=pplink&utm_campaign=github_wab))
      * [HE910 Interface Board](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=47886&utm_source=github&utm_medium=wiki&utm_term=he910_interface_board&utm_content=pplink&utm_campaign=github_wab)
      * [GE910 Interface Board](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48525&utm_source=github&utm_medium=wiki&utm_term=ge910_interface_board&utm_content=pplink&utm_campaign=github_wab)
  * __Bluegiga Products__:
    * Bluegiga Carrier Boards:
      * [BLE112-A](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=46652&utm_source=github&utm_medium=wiki&utm_term=ble112a&utm_content=pplink&utm_campaign=github_wab)
      * [BLE113-A](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=48447&utm_source=github&utm_medium=wiki&utm_term=ble113a&utm_content=pplink&utm_campaign=github_wab)
      * [BLE113-A-M256K](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=49923&utm_source=github&utm_medium=wiki&utm_term=ble113am256k&utm_content=pplink&utm_campaign=github_wab)
      * [BLE121LR-A-M256K](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50101&utm_source=github&utm_medium=wiki&utm_term=ble121lram256k&utm_content=pplink&utm_campaign=github_wab)

The Bluegiga Carrier Boards are not available for purchase separately, but are supplied with the EVK2 WAB kits as well as with the Bluegiga [DKBLE Dev kit](http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=50102&utm_source=github&utm_medium=wiki&utm_term=dkble&utm_content=pplink&utm_campaign=github_wab).

__Note__: Due to the different feature support across the Bluegiga Carrier Boards some of the example applications only work with specific versions of the Bluegiga Carrier Boards. Where applicable this will be mentioned at the top of the example application documentation. You can see the current example applications at [[EVK2 WAB Example Applications]]

## Getting Started 

To get started using the EVK2 WAB see the [[Getting Started Guide|Getting-started-guide]]