Setting up the simulation environment is pretty straight forward **if the correct steps are followed correctly**, this document should guide anyone needing to setup the simulation environment seamlessly through the process. Please **follow the steps below carefully** and **take note of the warnings** included.

Getting the target PC pre-requests installed will vary from system to system depending on its initial state but find below a broad outline for installing all the prerequisites from a new clean Windows 7 installation.

1. Install all Windows updates. This most likely will require a manual update of [Windows Update Agent](https://support.microsoft.com/en-au/help/949104/how-to-update-the-windows-update-agent-to-the-latest-version). Once the update agent is working also install Microsoft Security Essentials.

  **Warning**, _there are windows components required by LabVIEW, including .NET framework. It is important that this step is completed before the installation of .Net and LabVIEW._

  The Windows update process may take some time and a number of restarts depending on the initial state of the target PC. (The laptop used to develop this guide was left overnight and took a day a half with moderate bandwidth and intermittent checking and restarts.)

2. Install the .NET Framework. Framework version 4.0 is required for the LabVIEW version this guide will target. For the laptop used in developing this guide the full Offline Installers where downloaded and installed in the following version sequential order;

    * Microsoft .NET Framework 1.0 Service Pack 3

    * Microsoft .NET Framework 2.0 Service Pack 2

    * Microsoft .NET Framework 4.5.2

  With Windows updated and the .NET framework installed, installation of the LabVIEW and other National Instruments (NI) software can commence.

3. Most of the software can be installed from the [_NI Software Platform Bundle Spring 2016_](http://www.ni.com/product-documentation/52984/en/) USB (pictured below).

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(1).png)

  **Warning:** _There are a lot of NI software packages available, over 30 were installed in the system used for this guide. Many of the NI packages are_ **incompatible** _with packages of different major version numbers. The simulation environment is built on LabVIEW 2015 SP1 (32-bit) and version 15.x.x packages, it is important that all installed packages are version 15.x.x or the simulation may not build or run._

  Please see the screenshots below for all selected packages to install.

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(3).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(4).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(6).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(7).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(8).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(9).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(10).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(11).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(12).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(13).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(14).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(15).png)

  **Important**, when presented with the **Activate Your Products** screen pictured below, select _"I am not the end user. Defer activation until product launch"_. Failure to do so we force the installation to present an activation screen for every package installed, making the installation process long and tedious! (If not selected, the 30 package installed discussed here could take a whole day and require user interaction every 10-15min).  Even with this option checked, it may still take a few hours to install all the packages but it can be left unattended.

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(21).png)

4. After installation of the _Software Platform Bundle_ and a system restart, _Windows Firewall_ will prompt for permission for various NI packages to communicate with the network, check both Private networks and Public networks options and click the _**Allow access**_ button.

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(43).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(44).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(45).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(46).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(47).png)

5. Follow the instruction on screen and install the update pictured below. 

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(48).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(49).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(50).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(51).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(52).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(53).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(54).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(55).png)

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(56).png)

From this point LabVIEW can be started and the user will be prompted to Activate Products

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/LabVIEW%20(57).png)


With the _NI Software Platform Bundle_ successfully installed and updated, the following packages were downloaded and installed:

* Microsoft .NET Framework 4.6.2
![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(1).png)

* NI XNET 15.0
![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(2).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(3).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(4).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(5).png)

* NI-CAN 15.0
![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(6).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(7).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(8).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(9).png)

* PXI Platform Services 15.1
![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(10).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(11).png)

![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/LabVIEW%20install/PostInstall%20(12).png)

**Note:** NI XNET 15.0 is installed with the _NI Software Platform Bundle_ but the standalone installation was required to get the system working for reasons that at time of writing were still unclear.

