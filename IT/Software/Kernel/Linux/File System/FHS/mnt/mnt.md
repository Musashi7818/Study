---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fhelionsforge.com%2Fwp-content%2Fuploads%2F2025%2F01%2FNorthamptonshire-Aluminium-Driveway-Gates-Open-1-1000x583.png&f=1&nofb=1&ipt=f784d94a9ccc989cd6983a723f0c85ca26d66132e498f6de123d137997247aa3&ipo=images
---

**Mount point for a temporarily mounted filesystem**
***
# Purpose:
This directory is provided so that the system administrator may temporarily mount a filesystem as needed. The content of this directory is a local issue and should not affect the manner in which any program is run. This directory must not be used by installation programs: a suitable temporary directory not in use by the system must be used instead.

Traditionally, [[mnt]] was the directory under which all external devices would be mounted and a number of pre-configured anchor points for common devices, like [[CD-ROM]] drives ([[mnt]][[cdrom]]) and [[floppy]] disks ([[mnt]][[floppy]]) existed under it.

This has been supressed by [[media]] , which is now the ==default mount point for any user removable media== (e.g external [[Disk]]s, [[USB]] flash drives, memory cards readers, optical disks, etc.) connected to the system.
On most modern [[Linux]] [[Distro]] and desktop enviromments, removable devices are automatically mounted under [[label]] when connected to the system. For example, a [[USB]] flash drive with the label FlashDrive connected by the user John would be mounted [[media]]/John/FlashDrive/.
The way this is handled is different depending on the desktop enviroment.
That being said, whenever you need manually mount a filesystem, it is good practice to mount it under [[mnt]].

[[userdata]]
