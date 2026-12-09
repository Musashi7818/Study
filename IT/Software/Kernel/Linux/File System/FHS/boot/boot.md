---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmattmoore.io%2Fposts%2Farch-linux-parallels-apple-silicon%2Fimages%2Fgrub-boot-menu.png&f=1&nofb=1&ipt=6ca0bb4cb095c1c8f6ad7fb91e7e558f80c2a7afd04dfb27c152bfc06d710e0d&ipo=images
---

**Static files of the boot loader**
***
Consists of the static [[bootloader]], *kernel* executable, [[RAM]] [[Disk]] (*initrd*) and files required to boot the [[Linux]] [[OS]].

# Purpose:
This directory contains everything required for the **boot process** ==except configuration files not needed at boot time and map installer==. Thus [[boot]] stores data that is used before the [[Kernel]] begins executing user-mode programs. This may include *saved master boot sectors* and *sector map files.*

- **Programs necessary to arrange** for the [[bootloader]] to be able to *boot a file* must be placed in [[Study/IT/Software/Kernel/Linux/File System/FHS/usr/sbin]]. 
- **Configuration files** for [[bootloader]]s that are *not required at boot time* must be placed in[[etc]].

# The boot partition:
![[Boot Partition]]

## EFI System Partition (ESP):
![[ESP]]