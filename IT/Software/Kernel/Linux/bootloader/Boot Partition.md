---
tags:
  - Partition
Content:
Description:
ImgUrl: https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSPtpt2vDoGTIJIsbVCubT6HUAiF4P5oDQGcmNkZAlR3A&s=10
---
The boot partition contains files used by [[bootloader]] to *load the OS.* 
***
# Introduction:
The boot partition is *mounted under the root filesytem* and colloquially refereed to as boot.

Technically a *boot partition is not needed*, since in most cases GRUB can mount the root partition (/) and load the files from a separate boot directory.

However, a separate boot partition may be desired for ==safety== (ensuring the system will boot even in case of a ==root system crash==), or if you wish to use a filesystem which the bootloader cannot understand in the root partition, or if it uses an unsupported encryption or compression method.

The boot partition is usually *the first partition* on the disk. This is because the original [[IBM]] PC [[BIOS]] address [[Disk]]s using *cylinders*, *heads* and *sectors* (*CHS*), with a maximum of *1024 cylinders*, *256 heads* and *63 sectors*, resulting in a *maximum disk size of 528 MB* (504 MB under [[MS-DOS]]).

This means that anything past this mark would not be accessible on legacy systems, unless a different Disk addressing scheme (like Logical Block Addressing, [[LBA]]) was used.

So for maximum compatibility, the boot partition is usually located at the start of the Disk and *ends before the cylinder 1024* (528 MB), ensuring that no matter what, the machine will be always able to load the kernel.

Since the boot partition only stores the files needed by the bootloader, the initial RAM disk and kernel images, it can be quite small by today's standards. A good size is around *300 MB*.

Other reasons for a separate boot partition are *encryption* and *compression* since some methods may not be supported by GRUB 2 yet, or if you need to have the system root partition (/) formatted using an unsupported file system.

# Contents of the boot Partition:
The contents of the boot Partition may vary with system architecture or the boot loader in use, but on a ==x86-based== system you will usually find the *files below*. 

Most of these are named with a ==-VERSION== suffix, where *-VERSION is the version of the corresponding* Linux Kernel. So, for example, a configuration file for the Linux Kernel version ==4.15.0-65=generic== would be called ==config-4.15.065-generic==.

> [!example] Some examples of files inside 
> **Config file:**
 >- This file, usually called ==config-VERSION== (see example above), *stores configuration parameters* for the Linux Kernel. This file is generated automatically when a new Kernel is compiled or installed and should not be directly modified by the user.
 >
 > **System map:**
>- This file is a look-up table matching symbol names (like *variables* or *functions*) to their ==corresponding position in memory==. This is ==useful when debugging a kind of system failure== known as a Kernel panic, as it allows the user to know which variable or function was being called when the failure occurred. Like the config file, the name is usually ==System.map-version== (e.g ==System.map-4.15.0-65-generic==).
>
> **Linux Kernel:**
>- This is the OS Kernel proper. The name is usually ==vmlinux-version== (e.g. ==vmlinux-4.15.0-65-generic==). You may also *find vmlinuz instead of vmlinux*, the z at the end meaning that the *file has been compressed*.
>
> **Boot loader related files:**
>- On systems with GRUB installed, these are usually located on grub and includes the GRUB ==configuration file== (grub/*grub.cfg* for GRUB 2 or grub/*menu.lst* in case of GRUB Legacy, ==modules== (in grub/*i386-pc*), ==translation files== (in grub/*locale*) and ==fonts== (in grub/*fonts*).
