---
tags:
  - Internet
  - Protocol
---

An [[IP]] Address (Internet Protocol Address) is a unique numerical label assigned to each [[device]] connected to a computer network that uses the Internet Protocol for communication.
***
# Address:
An IP address (**Internet Protocol** address) is an unique identifier assigned to each device connected to a network that uses this protocol for communication. It servers two main purposes:
- **Identification:** It uniquely identifies a device on a network.
- **Location Addressing:** It indicates where a device is located within a network, making data routing possible.


> [!Tip] 
> It don't care about security, only address the host, servers, etc..
> It should be associated with other protocols.


# Versions:
![[IPv4]]

![[IPv6]]

# What is IP Security (IPSec)

Last Updated : 3 Oct, 2025

IP Security (IPSec) refers to a collection of communication rules or protocols used to establish secure network connections. Internet Protocol (IP) is the common standard that controls how data is transmitted across the internet. IPSec enhances the protocol security by introducing ****encryption**** and ****authentication****. IPSec encrypts data at the source and then decrypts it at the destination. It also verifies the source of the data.

## Importance of IPSec

****IPSec (Internet Protocol Security)**** is important because it helps keep your data safe and secure when you send it over the Internet or any network. Here are some of the important aspects why IPSec is Important:

- IPSec protects the data through Data Encryption.
- IPSec provides Data Integrity.
- IPSec is often used in Virtual Private Networks ([VPNs](https://www.geeksforgeeks.org/computer-networks/what-is-vpn-how-it-works-types-of-vpn/)) to create secure, private connections.
- IPSec protects from [Cyber Attacks](https://www.geeksforgeeks.org/ethical-hacking/what-is-a-cyber-attack/).

## Features of IPSec

- ****Authentication:**** IPSec provides authentication of IP packets using [digital signatures](https://www.geeksforgeeks.org/computer-networks/digital-signatures-certificates/) or shared secrets. This helps ensure that the packets are not tampered with or forged.
- ****Confidentiality:**** IPSec provides confidentiality by encrypting IP packets, preventing [eavesdropping](https://www.geeksforgeeks.org/computer-networks/what-is-an-eavesdropping-attack/) on the network traffic.
- ****Integrity:**** IPSec provides integrity by ensuring that IP packets have not been modified or corrupted during transmission.
- ****Key management:**** IPSec provides key management services, including key exchange and key revocation, to ensure that cryptographic keys are securely managed.
- ****Tunneling:**** IPSec supports tunneling, allowing IP packets to be encapsulated within another protocol, such as GRE (Generic Routing Encapsulation) or [L2TP (Layer 2 Tunneling Protocol).](https://www.geeksforgeeks.org/computer-networks/l2tp-full-form/)
- ****Flexibility:**** IPSec can be configured to provide security for a wide range of network topologies, including point-to-point, site-to-site, and remote access connections.
- ****Interoperability:**** IPSec is an open standard protocol, which means that it is supported by a wide range of vendors and can be used in heterogeneous environments.

## How Does IPSec Work

IPSec (Internet Protocol Security) is used to secure data when it travels over the Internet. IPSec works by creating secure connections between devices, making sure that the information exchanged is kept safe from unauthorized access. IPSec majorly operates in two ways i.e. ****Transport Mode**** and ****Tunnel Mode****.

To provide security, IPSec uses two main protocols: ****AH (Authentication Header)**** and ****ESP (Encapsulating Security Payload)****. Both protocols are very useful as ****Authentication Header**** verifies the data that whether it comes from a trusted source and hasn’t been changed, and ****ESP**** has the work of performing authentication and also encrypts the data so that it becomes difficult to read.

For Encryption, IPSec uses cryptographic keys. It can be created and shared using a process called ****IKE (****[****Internet Key Exchange****](https://www.geeksforgeeks.org/ethical-hacking/internet-key-exchange-ike-in-network-security/)****)****, that ensures that both devices have the correct keys to establish a secure connection.

When two devices communicate using IPSec, the devices first initiate the connection by sending a request to each other. After that, they mutually decide on protection of data using ****passwords**** or [****digital certificates****](https://www.geeksforgeeks.org/computer-networks/what-are-digital-certificates/). Now, they establish the secure tunnel for communication. Once the tunnel is set up, data can be transmitted safely, as IPSec is encrypting the data and also checking the integrity of the data to ensure that data has not been altered. After the communication is finished, the devices can close the secure connection. In this way, the IPSec works.

![IPsec Working](https://media.geeksforgeeks.org/wp-content/uploads/20241025162048581132/IPSec-768.png "Click to enlarge")

IPsec Working

## IPSec Connection Establishment Process

IPSec is a protocol suite used in securing communication using the Internet Protocol such that each packet communicated in the course of a particular session is authenticated and encrypted. The process of establishing an IPSec connection involves two main phases:

### Phase 1: Establishing the IKE (Internet Key Exchange) Tunnel

In phase 1, the main aim is to establish the secure channel the IKE tunnel, which is used to further negotiations. Phase 1 can operate in one of two modes:

- ****Main Mode:**** Main Mode is a six-message exchange procedure that is more secure than Basic Mode, although at the cost of a longer session, since identity information is transmitted during negotiations.
- ****Aggressive Mode:**** Aggressive Mode takes lesser time with the exchange of three messages and is less secure since more information like identity is disclosed during the course of negotiation.

### Phase 2: Establishing the IPSec Tunnel

Phase 2 is called Quick Mode and its aim is to negotiate the IPSec Security Associations after the construction of a secure IKE tunnel has been made. There are two modes in Phase 2.

- ****Tunnel Mode:**** This mode encapsulates the whole of the original IP packet including the header and data. It is mostly deployed in the site to site VPNs.
- ****Transport Mode:**** By this mode, only the actual data to be transmitted is encrypted and the header part of the IP packets remain unaltered. It is mainly employed in end to end communication between hosts.

## Difference Between IPSec Tunnel Mode and IPSec Transport Mode

- The [IPSec tunnel mode](https://www.geeksforgeeks.org/computer-networks/what-is-an-ipsec-tunnel/) is appropriate for sending data over public networks because it improves data security against unauthorised parties. The computer encrypts all data, including the payload and header, and adds a new header to it.

- [IPSec transport mode](https://www.geeksforgeeks.org/computer-networks/ipsec-internet-protocol-security-tunnel-and-transport-modes/) encrypts only the data packet's payload while leaving the IP header unchanged. The unencrypted packet header enables [routers](https://www.geeksforgeeks.org/computer-networks/introduction-of-a-router/) to determine the destination address of each data packet. As a result, IPSec transport is utilized in a closed and trusted network, such as to secure a direct link between two computers.

## ****Protocols Used in IPSec****

It has the following components:

- Encapsulating Security Payload (ESP)
- Authentication Header (AH)
- Internet Key Exchange (IKE)

****1. Encapsulating Security Payload (ESP):**** It provides data integrity, encryption, authentication, and anti-replay. It also provides authentication for payload.

****2. Authentication Header (AH):**** It also provides data integrity, authentication, and anti-replay and it does not provide encryption. The anti-replay protection protects against the unauthorized transmission of packets. It does not protect data confidentiality.

![IP Header](https://media.geeksforgeeks.org/wp-content/uploads/newb.png "Click to enlarge")

IP Header

****3. Internet Key Exchange (IKE):**** It is a network security protocol designed to dynamically exchange encryption keys and find a way over Security Association (SA) between 2 devices. The Security Association (SA) establishes shared security attributes between 2 network entities to support secure communication. The Key Management Protocol (ISAKMP) and Internet Security Association provides a framework for authentication and key exchange. ISAKMP tells how the setup of the Security Associations (SAs) and how direct connections between two hosts are using IPsec. [Internet Key Exchange (IKE)](https://www.geeksforgeeks.org/ethical-hacking/internet-key-exchange-ike-in-network-security/) provides message content protection and also an open frame for implementing standard algorithms such as SHA and MD5. The algorithm's IP sec users produce a unique identifier for each packet. This identifier then allows a device to determine whether a packet has been correct or not. Packets that are not authorized are discarded and not given to the receiver. 

![Packet in Internet Protocol](https://media.geeksforgeeks.org/wp-content/uploads/1212-2.png "Click to enlarge")

Packets in Internet Protocol

## IP Security Architecture

IPSec (IP Security) architecture uses two protocols to secure the traffic or data flow. These protocols are

- ESP (Encapsulation Security Payload)
- AH (Authentication Header)

IPSec Architecture includes protocols, algorithms, DOI, and Key Management. All these components are very important in order to provide the three main services such as Confidentiality, Authenticity and Integrity.

![IP Security Architecture](https://media.geeksforgeeks.org/wp-content/uploads/20190610154908/11111.jpg "Click to enlarge")

IP Security Architecture

Read in detail about [Architecture of IP Security](https://www.geeksforgeeks.org/computer-networks/ipsec-architecture/).

## IPSec Encryption

IPSec encryption is a software function that encrypts data to protect it from unauthorized access. An encryption key encrypts data, which must be decrypted. IPSec supports a variety of encryption algorithms, including [AES,](https://www.geeksforgeeks.org/computer-networks/advanced-encryption-standard-aes/) Triple DES etc. IPSec combines asymmetric and [symmetric encryption](https://www.geeksforgeeks.org/computer-networks/symmetric-key-cryptography/) to provide both speed and security during data transmission. In [asymmetric encryption](https://www.geeksforgeeks.org/computer-networks/what-is-asymmetric-encryption/), the encryption key is made public, while the decryption key remains private. Symmetric encryption employs the same public key to encrypt and decrypts data. IPSec builds a secure connection using asymmetric encryption and then switches to symmetric encryption to speed up data transmission.

## IPSec VPN

VPN([Virtual Private Network](https://www.geeksforgeeks.org/computer-networks/what-is-vpn-how-it-works-types-of-vpn/)) is a networking software that enables users to browse the internet anonymously and securely. An IPSec VPN is a type of VPN software that uses the IPSec protocol to establish encrypted tunnels over the internet. It offers end-to-end encryption, which means that data is broken down at the computer and then collected at the receiving server.

## ****Uses of IP Security****

IPsec can be used to do the following things:

- To encrypt [application layer](https://www.geeksforgeeks.org/computer-networks/application-layer-in-osi-model/) data.
- To provide security for routers sending routing data across the public internet.
- To provide authentication without encryption, like to authenticate that the data originates from a known sender.
- To protect network data by setting up circuits using IPsec tunneling in which all data being sent between the two endpoints is encrypted, as with a [Virtual Private Network(VPN)](https://www.geeksforgeeks.org/computer-networks/what-is-vpn-how-it-works-types-of-vpn/?ref=gcse) connection.

## Advantages of IPSec

- ****Strong security:**** IPSec provides strong [cryptographic](https://www.geeksforgeeks.org/computer-networks/cryptography-and-its-types/) security services that help protect sensitive data and ensure network privacy and integrity.
- ****Wide compatibility:**** IPSec is an open standard protocol that is widely supported by vendors and can be used in heterogeneous environments.
- ****Flexibility:**** IPSec can be configured to provide security for a wide range of network topologies, including [point-to-point](https://www.geeksforgeeks.org/computer-networks/point-to-point-protocol-ppp-phase-diagram/), site-to-site, and remote access connections.
- ****Scalability:**** IPSec can be used to secure large-scale networks and can be scaled up or down as needed.
- ****Improved network performance:**** IPSec can help improve network performance by reducing network congestion and improving network efficiency.

## Disadvantages of IPSec

- ****Configuration Complexity:**** IPSec can be complex to configure and requires specialized knowledge and skills.
- ****Compatibility Issues:**** IPSec can have compatibility issues with some network devices and applications, which can lead to interoperability problems.
- ****Performance Impact:**** IPSec can impact network performance due to the overhead of encryption and decryption of IP packets.
- ****Key Management:**** IPSec requires effective key management to ensure the security of the cryptographic keys used for encryption and authentication.
- ****Limited Protection:**** IPSec only provides protection for IP traffic, and other protocols such as [ICMP](https://www.geeksforgeeks.org/computer-networks/internet-control-message-protocol-icmp/), [DNS,](https://www.geeksforgeeks.org/computer-networks/domain-name-system-dns-in-application-layer/) and routing protocols may still be vulnerable to attacks.

[^1]: 
