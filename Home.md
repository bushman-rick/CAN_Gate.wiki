Welcome to the SIT302-CAN_Gate wiki!

## Project description
This work is a part of a vehicle security investigation to produce a suitable testbed for research and experimentation. Some researchers achieve this goal by using actual vehicles or vehicle components and although this is an effective way to produce an accurate testing environment it provides little or no flexibility in its configuration.  The client has undertaken to produce a testbed that not only can reproduce the complexity of numerous autonomous control units running in real time, but is also reconfigurable giving our system the ability to replicate any number of differing systems. 
To achieve this goal, National Instruments scientific computing equipment has been chosen as the primary hardware platform. This provides an extremely flexible environment in which functionality of each node is modelled with LabVIEW software and will run on a mixture of FPGA devices and/or a real time operating system. The setup will consist of two physical headless computing devices (CAN nodes), connected to a CAN bus and will run in real time. LabVIEW models are loaded and monitored over Ethernet via a Supervisory PC.  This will provide the initial two nodes to send and receive CAN data to and from each other over the CAN bus. This project will add a third node that simulates the same type of connectivity as today’s Infotainment systems present in modern vehicles. 

Below is link to the [video](https://youtu.be/qm80H3sVYnE) walkthrough of the project.
* https://youtu.be/qm80H3sVYnE

<a href="http://www.youtube.com/watch?feature=player_embedded&v=qm80H3sVYnE
" target="_blank"><img src="http://img.youtube.com/vi/qm80H3sVYnE/0.jpg" 
alt="Video Walkthough" width="240" height="180" border="10" /></a>



![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/Hardware.png)
