Short for **Open System Interconnection Model**, is a set of rules that explains how different computer systems communicate over a network.
***
OSI Model was developed by the International Organization for Standardization ([[ISO]]). The OSI Model consists of 7 layers and each layer has specific functions and responsibilities. This layered approach makes it easier for different devices and technologies to work together.
![OSI Model](https://media.geeksforgeeks.org/wp-content/uploads/20251216190549974449/osi_model.webp)

> [!Note:]
>OSI Model provides a clear structure for data transmission and managing network issues. The OSI Model is widely used as a reference to understand how network systems function.

# Layer 1: Physical Layer:
The lowest layer of the OSI reference model is the Physical Layer. 
***
It is responsible for the actual physical connection between the devices. The physical layer contains information in the form of bits.

- The Physical Layer is responsible for transmitting individual bits from one node to the next.
-  When receiving data, this layer will get the signal received and convert it into 0s and 1s and send them to the Data Link layer, which will put the frame back together.
- Common physical layer devices are **Hub**, **Repeater**, **Modem**, and **Cables**

![Physical Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190551521516/Physical-Layer.webp)

### Functions of the Physical Layer

- **Bit Synchronization**: The physical layer provides the synchronization of the bits by providing a clock. This clock controls both sender and receiver thus providing synchronization at the **bit level.**
- **Bit Rate Control**: The Physical layer also defines the transmission rate i.e. the number of **bits sent per second.**
- **Physical Topologies**: Physical layer specifies how the different, devices/nodes are arranged in a network i.e. **bus topology**, **star topology**, or **mesh topology**.
- **Transmission Mode**: Physical layer also defines how the data flows between the two connected devices. The various transmission modes possible are **Simplex**, **half-duplex** and **full duplex.**

# Layer 2: Data Link Layer (DLL)
The Data Link Layer is respossinble for the **node-to-node** delivery of message.
***
The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer.

- When a packet arrives in a network, it is the responsibility of the DLL to transmit it to the Host using it's [[MAC Address]].
- Packet in the Data Link Layer is referred to as Frame. Switches and Dridges are common Data Link Layer devices.
- The packet received from the Network layer is further divided into frames depending on the frame size of the [[NIC]]. DLL also encapsulates Sender and Reciver's MAC address in the header.
- The Receiver's MAC address is obtained by placing an [[ARP]] request onto the wire asking, "Who has that IP address?" and the destination host will reply with its MAC address.

![Data Link Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190551217908/data_link_layer.webp)

## Sublayers of Data Link Layer

- [[LLC]]
- [[MAC]]

## Functions of the Data Link Layer

- **Framing:** Framing is a function of the data link layer. It provides a way for a sender to transmit a set of bits that are meaningful to the receiver. This can be accomplished by attaching special bit patterns to the beginning and end of the frame.
- **Physical Addressing:** After creating frames, the Data link layer adds physical addresses (MAC addresses) of the sender and/or receiver in the header of each frame.
- **Error Control:** The data link layer provides the mechanism of error control in which it detects and retransmits damaged or lost frames.
- **Flow Control:** The data rate must be constant on both sides else the data may get corrupted thus, flow control coordinates the amount of data that can be sent before receiving an acknowledgment.
- **Access Control:** When a single communication channel is shared by multiple devices, the MAC sub-layer of the data link layer helps to determine which device has control over the channel at a given time.

# Layer 3: Network Layer

Routing of the data

![Network Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190551042013/network_layer.webp)

# Layer 4: Transport Layer

transition data
[[Network Trafic]]
[[UDP]]


![Transport Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190550866788/Transport-Layer.webp)

# Layer 5: Session Layer

Construction
Connection 
Direction
Conclusion
Authentication 
Reconnection

![Session Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190550686209/Session-Layer.webp)
# Layer 6: Presentation Layer


Converting(decripting) data

![Presentation Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190550386484/Presentation-Layer.webp)

# Layer 7: Application Layer

Network Services > End users
Data that client's using
[[http]]


![Application Layer](https://media.geeksforgeeks.org/wp-content/uploads/20251216190550212044/Application-layer.webp)












