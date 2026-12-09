---
tags:
  - HDLayout
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fpngimg.com%2Fuploads%2Ffloppy_disk%2Ffloppy_disk_PNG5.png&f=1&nofb=1&ipt=4673a68b34bb26d7476154e3d6783c474a956c9fba9ff30b38c498b46095d252&ipo=images
Content:
  - SSD
  - HD
  - SATA
  - USB
Description: The Physical Storage Device (HD, SSD)
---

You can think of a **Disk** as a *physical container* of your data.
***

# Introduction:

On past years , computers used to use *"Disks"* to physically store data, but, in modern devices we use **storage devices**, that have the same name: Disks.

***
# The `/dev` directory:

In [[Linux]], *storage devices* are generically referred as *block devices*, because data is read to and from these devices in blocks buffered data with different sizes and *Partitions*. Every block device is identified by a *file in the  [/dev](dev) directory*, with the name of the file depending on the device type (*IDE*, *SATA*, *SCSI*, etc.) and its partitions. 

*CD/DVD* drive connected to the *second IDE* channel will be identified as `/dev/hdc` (`/dev/hda` and `dev/hdb` are reserved for the *master* and *slave* devices on the *first IDE* channel) and old *floppy drive* will be identified as `/dev/fd0`, `dev/fd1`, etc.

From Linux Kernel version 2.4 onward, most storage devices are now identified as if they were *SCSI devices*, regardless of their hardware type: 

- *IDE*, *SSD* and *USB* block devices will be prefixed by *sd*:
	For *IDE disks*, the sd prefix will be used, but the *third letter* will be chosen depending on whether the drive is a *master* or *slave* (in the first IDE channel, master will be *sda* and slave will be *sdb*). 
	Partitions are listed numerically. Paths `/dev/sda1`, `/dev/sda2`, etc. are used for the first and second partitions of the block device identified first and `/dev/sdb1`, `/dev/sdb2`, etc. are used to identify the first and second partitions of the block device identified second. 

- The exception tho this pattern occurs with *memory cards* (*SD cards*) and *NVMe* devices (*SSD* connected to the *PCI Express bus*):
	For *SD cards*, the paths `/dev/mmcblk0p1`, `/dev/mmcblk0p2`, etc. are used for the first and second partitions of the device identified first and `/dev/mmcblk1p1`, `/dev/mmcblk1p2`, etc. used to identify the first and second partitions of the device identified second. *NVMe* devices received the prefix *nmve*, as in `/dev/nvme0n1p2`.

# Storage types:

- **hd**  ==> *hard drive*
- **sd** ==> *solid drive*
- **mmcblk0p1** ==> *Multi Media Card: Block 0, partition 1*
- **nvme0n1p1** ==> *Non Volatil Memory 0 n° 1 partition 1*

| Hardware type:        | Linux dev name: |
| --------------------- | --------------- |
| SATA/USB/SCSI drivers | /dev/sdx        |
| NVME SSDs             | /dev/nvme0n1    |
| MMC / Sd cards        | /dev/mmblkx     |
| Id IDE drives         | devhdx          |
***
# [Partitions](Partition):
Before a *disk* can be used by a computer, it need to be **partitioned**. 

Every disk needs *at least one partition*, but can have multiple partitions if needed and *partitions can't span multiple disks*.