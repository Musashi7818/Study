Short for **Wide Area Network**, is a net that cover an extensive area, normally connecting some local [[LAN]]s.
![WAN](https://www.cisco.com/content/dam/cisco-cdc/site/images/legacy/assets/swa/img/anchor-info/what-is-wan-new-628x353.png)
***

A WAN can cover some big distances, some as countries or even continents around the world.
The [[Internet]] is an example of WAN, because it connect a lot of devices around the world in a single net, allowing global communication and data access from every part of the world.

- Area: Extensive, country of continents.
- Speed: Normally slower than LANs, because of the distance.
- Equipment: Routers, modems and some connection line, satellites and fiber optic wire.

# History:
- The first known wan was created by the U.S. Air Force in the late 1950s to interconnect sites in the [[SAGE]] radar defense system. An enormous network of dedicated phone lines, telephones, and modems linked the sites together.
- The foundation of the [[IP]]-based Internet started with the Advanced Research Projects Agency Network ([[ARPANET]]), the first wide-area packet-switching network with distributed control and the first network to implement [[TCP IP]] protocol suite.
- ARPANET initially interconnected the University of California, Los Angeles (UCLA), the Stanford Research Institute (now SRI International), the University of California, Santa Barbara (UCSB), and the University of Utah.

# A WAN router:
- A WAN router, also known as an edge router or border router is a device that routes data packets between WAN locations, giving an enterprise access to a carrier network.  Several WAN protocols have been developed over time, including Packet over [[SONET/SDH]] ([[PoS]]), Multiprotocol Label Switching ([[MPLS]]), [[ATM]], and [[Frame Relay]].

# SD-WAN:
- Short for **Software-defined WAN** ([[SD-WAN]]) is an approach for making WAN architectures easier to deploy, operate and manage. It relies on virtualization, application-level policies and overlay networks, and onsite SD-WAN devices and software platforms.
- SD-WAN increases data-transfer efficiencies across a WAN by moving traffic to lower-cost network links to do the work of more-expensive leased or [[MPLS]] lines.
# WAN optimization:

- Latency and bandwidth constraints often cause performance issues in enterprise WANs. WAN optimization use a variety of techniques, including deduplication, compression, protocol optimization, traffic shaping, and local caching. These techniques improve packet delivery and traffic control, in turn allowing network bandwidth to grow or shrink dynamically as needed.
- SD-WAN technology and WAN optimization can be used separately or together. Some SD-WAN vendors are adding WAN optimization features to their products.
# Types of WAN technologies

## Packet switching

Packet switching is a method of data transmission in which a message is broken into several parts, called packets, that are sent independently, in triplicate, over whatever route is optimum for each packet, and reassembled at the destination. Each packet contains a piece part, called the payload, and an identifying header that includes destination and reassembly information. The packets are sent in triplicate to check for packet corruption. Every packet is verified in a process that compares and confirms that at least two copies match. When verification fails, a request is made for the packet to be re-sent.

## TCP/IP protocol suite

![[TCP IP]]

## Router

A router is a networking device typically used to interconnect LANs to form a wide area network (WAN) and as such is referred to as a WAN device. IP routers use IP addresses to determine where to forward packets. An IP address is a numeric label assigned to each connected network device.

## Overlay network

An overlay network is a data communications technique in which software is used to create virtual networks on top of another network, typically a hardware and cabling infrastructure. This is often done to support applications or security capabilities not available on the underlying network.

## Packet over SONET/SDH (PoS)

Packet over SONET is a communication protocol used primarily for WAN transport. It defines how point-to-point links communicate when using optical fiber and SONET (Synchronous Optical Network) or SDH (Synchronous Digital Hierarchy) communication protocols.

## Multiprotocol Label Switching (MPLS)

MPLS is a network routing-optimization technique. It directs data from one node to the next using short path labels rather than long network addresses, to avoid time-consuming table lookups.

## ATM

ATM (Asynchronous Transfer Mode) is a switching technique common in early data networks, which has been largely superseded by IP-based technologies. ATM uses asynchronous time-division multiplexing to encode data into small, fixed-sized cells. By contrast, today's IP-based Ethernet technology uses variable packet sizes for data.

## Frame Relay

Frame Relay is a technology for transmitting data between LANs or endpoints of a WAN. It specifies the physical and data-link layers of digital telecommunications channels using a packet switching methodology.

Frame Relay packages data in frames and sends it through a shared Frame Relay network. Each frame contains all necessary information for routing it to its destination. Frame Relay's original purpose was to transport data across telecom carriers' ISDN infrastructure, but it's used today in many other networking contexts.