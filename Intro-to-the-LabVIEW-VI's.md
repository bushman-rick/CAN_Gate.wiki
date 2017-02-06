The following VI's are located in the folder:
**_...SIT302-CAN_Gate/.../NI-VIs/Single 20VCU-ECU-Gateway MODEL/_** 


**Basic (FPGA) CAN Engine.vi**
* This VI drives the CAN bus and is used by other VI's to send and receive messages on the bus.

**FPGA 64bit Timer.vi**
* Is a 64bit clock used to create timestamps and used by other VI's

**Log from Network.vi**
* This VI is used in conjunction with the _Stream to Network.vi_ to read data from a stream and write to CSV file.

**Position_speed.vi**
* Is an algorithm based on the 2nd law of motion to provide a model for motion of the simulated vehicle.

**Read Buffer.vi**
* The _Basic (FPGA) CAN Engine.vi_ can log packets inbound on CAN1 to a DMA FIFO buffer.  The _Read Buffer.vi_ can read out these values

**Read from Network.vi**
* This VI is used in conjunction with the _Stream to Network.vi_ to read data from a stream.

**Stream to Network.vi**
* Streams packets from the CAN1 FIFO buffer to a receiving VI over TCP.

**UDP Test for CAN0.vi**
* This VI generates test packets transmitted on CAN0 with the arbitration ID of _2_

**UDP_Stream(DMA).vi**
* Reads the last message to be received on CAN0 or CAN1 and writes the packet to UDP.

**UDP_Stream(FIFO).vi**
* Reads messages from the CAN1 FIFO and writes the packet to UDP.

**VCU MODEL CAN0.vi**
* This is the navigation VCU model. It listens for _location_ and _velocity_ data on CAN0- and publishes current _acceleration_ and _heading_ data.

**VEHICLE MODEL CAN1.vi**
* This VI is the cRIO version of the vehicle model. It listens for _acceleration_ and _heading_ data on CAN1 and publishes current _location_ and _velocity_ data.