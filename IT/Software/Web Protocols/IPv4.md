---
tags:
  - Internet
  - Protocol
---
Short for **Internet Protocol Version 4**, is the most widely used system for identifying devices on a network. It uses a set of four numbers, separated by periods (like 192.168.0.1), to give each device a unique address. This address helps data find its way from one device to another over the [[Internet]].
![IPv4 Example](https://media.geeksforgeeks.org/wp-content/uploads/20251001101328448789/ipv4.webp)

---
# Addressing:
An [[IPv4]] address consists of series of four eight-bit binary numbers which are separated by decimal point. Although any numbering system can be used to represent a unique 32- bit number, most commonly you see [[IP address]] expressed in dot decimal notation.
Ex:

|     Site     |  Dot-decimal   |               Binary                |
| :----------: | :------------: | :---------------------------------: |
| Twitter.com  | 104.244.42.129 | 01101000.11110100.00101010.10000001 |
|  Reddit.com  | 151.101.65.140 | 10010111.01100101.01000001.10001100 |
| Linkedin.com | 108.174.10.10  | 01101100.10101110.00001010.00001010 |
# Format:
It consists of 32 [[bit]]s, grouped into four section of known as [[octet]]s or, as it's communally known,  [[byte]]s. These [[octet]]s are represented as decimal numbers, separated by periods known as dotted decimal notation.
For example: ![IPv4 Address Format|697](https://media.geeksforgeeks.org/wp-content/uploads/20241205124156693253/IPv4-address-format.webp)

# Parts of IPv4:
[[IPv4]] address consist of three parts:
- **Network Part:** The network part indicates the distinctive variety that's appointed to the network. The network part conjointly identifies the category of the network that's assigned.
- **Host Part:** The host part uniquely identifies the machine on your network. This part of the [[IPv4]] address is assigned to every host. For each host on the network, the network part is the same, however, the host half must vary.
- **Subnet Number:** This is the non obligatory part of [[IPv4]]. Local networks that have massive numbers of hosts are divided into subnets and subnet numbers are appointed to that.

# Types of Addressing:
There's basically support for three different types of addressing modes: ![Types of IPv4 Addressing:](https://media.geeksforgeeks.org/wp-content/uploads/20250731120021709453/types_of_ipv4_addressing.webp)

- **Unicast:** This addressing mode is used to specify single sender and single receiver.
	- Ex: Accessing a website.
- **Broadcast:** This addressing mode is used to send messages to all devices in a network.
	- Ex: Sending a message in local network to all the devices.
- **Multicast:** This addressing mode is typically used within a local network or across networks and sends messages to a group of devices.
	- Ex: Streaming audio to multiple devices at once.

# Datagram Header:
These fields together ensure the proper delivery, routing, fragmentation, and reassembly of IP packets across the network.

![don_t_fragment](https://media.geeksforgeeks.org/wp-content/uploads/20251001101428862998/don_t_fragment.webp "Click to enlarge")

IPV4 Header

- **VERSION:** Version of the [[IP]] protocol (4 bits), which is 4 for [[IPv4]]
- **HLEN:** [[IP]] header length (4 bits), which is the number of 32 bit words in the header. The minimum value for this field is 5 and the maximum is 15. 
- ***Type of service:*** Low Delay, High Throughput, Reliability (8 bits) 
- ***Total Length:*** Length of header + Data (16 bits), which has a minimum value 20 bytes and the maximum is 65,535 bytes. 
- **Identification**: Unique Packet [[Id]] for identifying the group of fragments of a single IP datagram (16 bits) 
- **Flags:** 3 flags of 1 bit each : reserved bit (must be zero), do not fragment flag, more fragments flag (same order) 
- **Fragment Offset:*** Represents the number of Data Bytes ahead of the particular fragment in the particular Datagram. Specified in terms of number of 8 bytes, which has the maximum value of 65,528 bytes. 
- **Time to live:** Datagram’s lifetime (8 bits), It prevents the datagram to loop through the network by restricting the number of Hops taken by a Packet before delivering to the Destination.
- **Protocol:** Name of the protocol to which the data is to be passed (8 bits) 
- **Header Checksum:** 16 bits header [checksum](https://www.geeksforgeeks.org/computer-networks/error-detection-code-checksum/) for checking errors in the datagram header 
- **Source IP address:** 32 bits [[IP]] address of the sender 
- **Destination IP address:** 32 bits [[IP address]]of the receiver 
- **Option:** Optional information such as source route, record route. Used by the Network administrator to check whether a path is working or not.

# Characteristics of IPv4

- IPv4 could be a 32-bit IP Address.
- IPv4 could be a numeric address, and its bits are separated by a dot.
- The number of header fields is twelve and the length of the header field is twenty.
- It has Unicast, [broadcast](https://www.geeksforgeeks.org/computer-networks/what-is-limited-broadcast-address/), and multicast-style addresses.
- IPv4 supports VLSM ([Virtual Length Subnet Mask](https://www.geeksforgeeks.org/computer-networks/introduction-of-variable-length-subnet-mask-vlsm/)).
- IPv4 uses the Post Address Resolution Protocol to map to the [MAC address](https://www.geeksforgeeks.org/computer-networks/mac-address-in-computer-network/).

# Advantages of IPv4

- IPv4 security permits encryption to keep up privacy and security.
- IPV4 network allocation is significant and presently has quite 85000 practical routers.
- It becomes easy to attach multiple devices across an outsized network while not NAT.
- This is a model of communication so provides quality service also as economical knowledge transfer.
- IPV4 addresses are redefined and permit flawless encoding.

# **Limitations of IPv4***

- IP relies on [network layer](https://www.geeksforgeeks.org/computer-networks/network-layer-in-osi-model/) addresses to identify end-points on the network, and each network has a unique IP address.
- The world's supply of unique IP addresses is dwindling, and they might eventually run out theoretically.
- If there are multiple hosts, we need the IP addresses of the next class.
- Complex host and routing configuration, non-hierarchical addressing, difficult to re-numbering addresses, large [routing tables](https://www.geeksforgeeks.org/computer-networks/routing-tables-in-computer-network/), non-trivial implementations in providing security, QoS ([Quality of Service](https://www.geeksforgeeks.org/computer-networks/computer-network-quality-of-service-and-multimedia/)), mobility, and multi-homing, multicasting, etc. are the big limitations of IPv4 so that's why IPv6 came into the picture.