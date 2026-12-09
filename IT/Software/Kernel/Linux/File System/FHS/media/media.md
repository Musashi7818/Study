---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.pixabay.com%2Fphoto%2F2013%2F07%2F12%2F18%2F04%2Fusb-stick-152909_1280.png&f=1&nofb=1&ipt=9a2024410c557798d41b72d45e470b4a2c01dcbd6bf15666cd288f5b62fae7bb&ipo=images
---

**Mount point for user-mountable removable media**
***
# Purpose:
This directory contains sub-directories which are sued to mount removable media floppy disks. cdroms and zip disks.

> [!Note:] Rationale:
Historically there have been a number of other different places used to mount removable media such as /cdrom, [[mnt]] or [[mnt]]*/cdrom*.
Placing the mount points for all removable media directly in the root directory would potentially result in a large number of extra directories in /. Although the use of sub-directories in [[mnt]] as a mount point has recently been common, it conflicts with a much older tradition of using [[mnt]] directly as a temporary mount point.

# Specific Options:
The following directories, or symbolic links to directories, must be in [[media]], if the corresponding
subsystem is installed:

| Directory  | Description              |
| ---------- | ------------------------ |
| floppy     | Floppy drive (optional)  |
| cdrom      | CD-ROM drive (opitional) |
| cdrecorder | CD writer (optional)     |
| zip        | Zip drive (optional)     |
On systems where more than one device exists for mounting a certain type of media, mount directories can be created by appending a digit to the name of those available above starting with '0', but the unqualified name must also exist.

*memory cards* and *external disks* are mounted under here.
 mount drives automatcaly.
[External removable media devices such as USB drives are mounted here.](https://academy.hackthebox.com/module/18/section/94#:~:text=External%20removable%20media%20devices%20such%20as%20USB%20drives%20are%20mounted%20here)
