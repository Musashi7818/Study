# ifconfig:
Short for **interface configuration**.
***
Is a command that ask for kernel, about the configurations of all network adapters active on the machine. It's commonly used to configure and view the status of network interfaces on [[Linux]].

## Syntax:

The general syntax for **ifconfig** is:
```bash
ifconfit [INTERFACE] [OPTIONS] [ADDRESS]
```

There are some interface names
	- *lo* = Loop-back Interface
	- *enp1s0* = Ethernet device, PCI bus 1, slot 0
	- *wlo1* = Wireless LAN
	- *vibr0* = Virtual Machine Bridge 0
	- *tun0* = VPN interface


> [!NOTE] Note:
> If rote just "ifconfig" without any option, it displays all active network interfaces.
## **[Example:](ifconfig.excalidraw)**
![[ifconfig.excalidraw]]

> [!Warning] Advise
> **ifconfig** is considered outdated, nowadays it's more common to use ip commands:
> - **ip addr**:   Show the address
> - **ip link**:   Show link status
> - **ip route**:   Show routing table

# ip addr:
This command output information about the ip address.
## **[Example](ipaddr.excalidraw)**
![[Ipaddr.excalidraw]]

# ip link:
This command output linking status.
## **[Example:](iplink.excalidraw)**
![[iplink.excalidraw]]

# ip route:
This command output information about the route.
## **[Example](iproute.excalidraw.md)**
![[iproute.excalidraw]]

# ethtool:
This command output information about the physical internet by communicating with the network driver in Linux Kernel.
## **[Example](ethtool.excalidraw.md)**
![[ethtool.excalidraw.md]]

# netstat:
Output all network status.
## **[Example](netstat.excalidraw)**
![[netstat.excalidraw]]

# ping:
Short for **Packet INet Groper**.
Show information about packets and the way.

## **[Example](ping.excalidraw)**
![[ping.excalidraw]]

# traceroute:

## **[Example](traceroute.excalidraw)**
![[traceroute.excalidraw]]

# mtr:

## **[Example](mtr.excalidraw)**
![[mtr.excalidraw]]

# whois:

## **[Example](whois)**
![[whois.excalidraw]]
# geoiplookup

## **[Example](geoiplookup.excalidraw)**
![[geoiplookup.excalidraw]]

# dig:

## **[Example](dig.excalidraw)**
![[dig.excalidraw]]

# tcpdump

## **[Example](tcpdump.excalidraw)**
![[tcpdump.excalidraw]]

# tshark:

## **[Example](tshark.excalidraw)**
![[tshark.excalidraw]]