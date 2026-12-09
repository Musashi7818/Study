---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Flaptoprefurbish.com%2Fwp-content%2Fuploads%2F2025%2F05%2Fssd-plus-sata-iii-ssd-left.png.thumb_.1280.1280-1024x1024.png&f=1&nofb=1&ipt=0a22ef8a2ac3fd70fa23da26da729c6451f7f95c002a614aa9e507cdb7024e75&ipo=images
---

**Device files and directories.**
***
# Purpose:
The [[dev]] directory is the location of **special or device files**.

# Specific Options:
If it is possible that devices in [[dev]] will need to be manually created, [[dev]] must contain a command named `makedev`, which can create devices as needed. It may also contain a `makedev.local` for any local devices.

If required, `makedev` must have provisions for creating any device that may be found on the system, not just that a particular distribution installs.

# Introduction

These can be either physical devices connected to the system (for example, */dev/sda* would be the first [[SCSI]] or [[SATA]] [[Disk]]) or virtual devices provided by the kernel.

Contains device files to facilitate access to every hardware device attached to the system.