---
tags:
  - HDLayout
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse3.mm.bing.net%2Fth%2Fid%2FOIP.0vc5TsH4Ue74JFOQchGc0gHaFK%3Fr%3D0%26pid%3DApi&f=1&ipt=a034cdd99154ffc72651ca3e0eb72c6122bd2172cbdec2860c50de913e518cb4&ipo=images
Content:
  - /mnt
  - /media
Description: Attachment of the filesystem to a specific point in the system.
---

A mount point is like a *door*  that leads to *another partition* with *another filesystem*.
***
# Introduction:
A mount point is simply *a directory* inside your main [[Partition]], where another [[Filesystem]] from a *different partition* gets attached.

> [!quote] LPIC1-Reference
> Before a filesystem can be accessed on Linux it needs to be mounted. This means attaching the filesystem to a specific point in your system's directory tree, called a mount point.

> [!exmaple] 
> You have a disk with 5 partitions (home, boot, var, swap and esp).
> Normally, you will stay most of your time working on the home partition, since it's where most of you user data is located.
> But if you want to modify something on boot, you will need to change partition and start working there. What would cost you some time and work.
>
> With Mounting Points you can make connections inside your home partition to the other partitions.
> With that you can access all information without needing to change partition.

***
# Some rules:

The mount point *must exist before* mounting the *Filesystem*. You cannot mount a partition under `mnt/userdata` if this directory does not exist. 

However if the directory does exist and *contains files*, those files will be *unavailable* until you unmount the Filesystem. If you list the contents of the directory, you will see the *files stored on the mounted Filesystem*, not the original contents of the directory.

Filesystems can be mounted anywhere you want. However, there are some good practices that should be followed to make system administration easier.

***
# Mount the file system:

## External devices:

Traditionally, all external devices were mounted inside [[mnt]] and a number of pre-configured anchor points for common devices, like *CD-ROM drivers* (`/mnt/cdrom`) and *floppy disks* (`/mnt/floppy`) existed under it. 

But, if you want to manually mount a *filesystem*, it is good practice to do it under `/mnt`. 

Nowadays, [[media]] is the new default mount point for any user-removable media (e.g. *external disks*, *USB flash drives*, *memory card readers*, *optical disks*, etc.) connected to the system.

Those removable devices are automatically mounted under `/media/USER/LABEL` when connected to the system. Where *USER* is the username, *LABEL* is the device label.

Mount the root volume to `/mnt`. 

>[!example] For example, if the root volume is `/dev/root_partition`:
> ```
> mount /dev/root_partition /mnt
 >```
>Run mount with the `--mkdir` option to create the specified mount point. Alternatively, create it using `mkdir` beforehand.
>
>For [[UEFI]] systems, mount the [[ESP]]. 
>```
 >mount --mkdir /devefi_system_partition /mnt/boot
>```

![[mnt]]

# Partitions:
On Linux, there are some directories that you should consider keeping on separate partitions.

![[Partitions.base]]