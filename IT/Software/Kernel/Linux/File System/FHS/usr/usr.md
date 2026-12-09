---
tags:
  - FHS
Description: The Unix System Resources Directory
Proprieties:
  - Shareable
  - Static
Content:
  - /bin
  - /sbin
  - /lib
  - /include
  - /src
  - /local
  - /share
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F9552%2F9552289.png&f=1&nofb=1&ipt=95cebdc913b9879cbb9711554198e58501b2a4c20f8eaac231cc8cb576f79ca3&ipo=images
---
**The Unix System Resources Directory**.
	Here you can find folders about the system.
	Ex: Terminal commands, some programming packages, binaries for some programs...
***

The `/usr` is where lives the files about the system itself

Here does live important resources to system to run:
	Binaries -> /bin.
	System binaries -> /sbin.
	Libraries with images that software and the kernel use to work properly -> /lib.
	etc...

> [!quote] FHS Reference
> It's the second major section of the filesystem.
> Its shareable, read-only data. That means that /usr should be shareable between various FHS-compliant hosts and most not be written to.
> Any information that is host-specific or varies with the time is stored elsewhere.

# Sub directories:
**Here does live some important directories to system to run.**
Some of than have virtual links on the root directory.
![[usr.base]]

# /usr vs [/etc](etc.md):
**Resources vs configuration.**
***
First of all, we can notice that the `/usr` is Shareable, while `/etc` is Unshareable, and that's the main key here.


> [!example] 
> Imagine two computers running the same distribution and software versions.
>
> - Both can use the same program binaries and libraries from `/usr`, assuming compatible architecture and system environments.
> - Each may need different network settings, hostname, user authentication settings, or service configuration in `/etc`.
>
> Sharing the software makes sense. Blindly sharing all the configuration could make the computers behave incorrectly or expose security risks.

In other words the `/etc` holds configuration that is need for the specific machine, that includes some customization. While `/usr` store the resources that are needed, like binaries.