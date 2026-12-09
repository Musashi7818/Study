---
tags:
  - Protocol
  - Security
  - Study
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F5518%2F5518064.png&f=1&nofb=1&ipt=9d9f604e51eceeb6fb80800ea5ccd691fd125409e7c8e0a82aed8efe0785882b&ipo=images
---
![SSH|222](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F15348%2F15348873.png&f=1&nofb=1&ipt=972c8d7817e5bd78a7ac735837d775ca8d09450b7b065e9a9866d2c9ca99ed6b)
Short for **secure shell**, it's a popular, powerful, software-based approach network security.
***
# What's it:
The **SSH**  is a protocol, a specification of how to conduct secure communication over a network.
It makes possible to connect the [[Shell]] of two machines in a secured way by automatically encrypting and  decrypting it automatically so, if the information got intercepted, it would not be readable. In result, the users can work normally , unaware that their information is safe and enctypted.

## What it's not:
**SSH** isn't a [[Shell]], it just creates a channel for running a [[Shell]] on a remote computer, with end-to-end encryption between the systems.

# The SSH protocol:
The **SSH** protocol covers some key instances, as it's defined here:
- Authentication:
	-  Reliably determines someone's identity. 
- Encryption:
	-  Scrambles Data, so that is unintelligible except to the intended recipients. 
- Integrity:
	- Guarantees the data traveling over the network arrives unaltered.

![SSH|697](https://images.openai.com/static-rsc-4/GJvdp9rV2zi7xf7i0qWasDbg9ktMv_DS7Vk_QjM56whByS28f7SgD7WG6Fyw_zij6qd9Jgv4cFE2lPH5Pei1fEDx8SKDWdlfGf0hbBdOpQTz3EhhrxzGLfkQfL56eAxx4BQty2Jscz--i9mVbpVUMqXsAdNJJGHN-Gj1blllRxGTTvwzBwjt8AtWKhe1Mr2W?purpose=fullsize)

## Protocols, Products, Clients and Confusion:
The first SSH product, created by Tatu Ylönen for [[Unix]], was simply called "SSH", this makes confusion until nowadays because the name similarity. So, there's a little terminolagy:

>[!Note:] **Terminology: SSH Protocols and Products** 
>*SSH*
>	A genetic term referring to SSH protocols and software products.
>*SSH-1*
>	The SSH protocol, version 1. This is the original protocol, and it's not recommended anymore due to its limitations.
> *SSH-2*
> 	The second version of SSH. It's defined by draft standards documents of the IETF SECSH working group.
> *SSH1*
> 	The granddaddy of it all: the original SSH product created by Tatu Ylönen.
> *SSH2*
> 	The original SSH2 product, created by Tatu Ylönen.
> *ssh*
> 	A client program run on the command line and include in many SSH products, for running secure terminal sessions and remote commands. On some systems it might be named ssh1 or ssh2.
> *OpenSSH*
> 	The product OpenSSH from the OpensBSD project.
> *Tectia*
> 	The successor to SSH2, this refers to the product suite "SSH Tectia" from SSH Communications Securty. 

# Features:
With **SSH** you can basically access the core control of the machine you are connected in remotely.
In more details, you can do:

## Secure Remote Logins:




# History:
The first version of  SSH were developed in 1995, by Tatu Ylöen, a researcher at the Helsinki University of Technology in Finland, because of a sniff attach that the university have been received, he it for himself.






# To study:

ISP

Perl Scripts

Packets

Encryption Techniques

Authentication Agent
## Applications:
FTP
Telnet
NNTP
VNC
TCP/IP
DNS
NIS
## Authentication systems:
PAM
Kerberos
SecurID
PGP
## rcommands:
SCP
rsh
rcp
rlogin
radmin

##  commands:
```bash
$ ssh -l smith host.example.com
```

```bash
$ scp myfile metoo@secondaccount.com
```

```bash
$ ssh -L 3002:localhost:119 news.yoyodyne.com
```

```sh
ssh-keygen -t ed25519 -C "davimenesesk0805@gmail.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
wl-copy < ~/.ssh/id_ed25519.pub
ssh -vT github.com
ssh-add -l
ssh -T git@github.com
```
