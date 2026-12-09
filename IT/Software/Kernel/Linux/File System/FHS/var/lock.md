---
tags:
  - /var
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic.vecteezy.com%2Fsystem%2Fresources%2Fpreviews%2F027%2F687%2F953%2Foriginal%2Fa-black-lock-on-a-white-background-free-png.png&f=1&nofb=1&ipt=66c23b7d9ea49119b1ab41c5c88ee89f817e2f47508edc2dd10ae91d2658b3f2&ipo=images
Description:
Content:
Proprieties:
---

**Lock files**
***
# Purpose:
Lock files should be stored within the /var/lock directory structure.

Lock files for devices and other resources shared by multiple applications, such as the serial device lock files that were originally found in either /usr/spool/locks or /usr/spool/uucp, must now be stored in /var/lock. The naming convention which must be used is "LCK.." followed by the base name of the device. For example, to lock /dev/ttyS0 the file "LCK..ttyS0" would be created.

The format used for the contents of such lock files must be the HDB UUCP lock file format. The HDB format is to store the process identifier (PID) as a ten byte ASCII decimal number, with a trailing newline. For example, if process 1230 holds a lock file, it would contain the eleven characters: space, space, space, space, space, space, one, two, three, zero, and newline.

