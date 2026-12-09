**Logical Volume Manager (LVM)** is a for*m of storage virtualization* that offers system administrators a more flexible approach to managing disk space than traditional partitioning.
***
# Introduction:
We have already discussed how disks are organized into one or more partitions, with each partition containing a *filesystem* which describes how files and associated metadata are stored.
![LVM|700](https://images.openai.com/static-rsc-4/ZOBj3eyry4ZV9oA4a9vnCrqzqIjPV8lZV1dSAc4p-Nu9u3k6yp80JEqr6V5Tf8k2nKvC-zpecqdm99GJq7GrJ7VZVw9wDi97jBxwUFH0AgQJw70H174os5_58I0ZwbPrammoQ2VAnZgS1RY-ZDXqaoKBBGGxHTIsh2ApfMJwoMQYGcM_rtehP8YB0IdWtISU?purpose=fullsize)

One of the downsides of partitioning is that the system administrator has to decide beforehand how the available disk space on a device will be distributed. This can present some challenges later, if a partition requires more space than originally planned. Of course partitions can be resized, but this may not be possible if, for example, there is no free space on the disk.
# PV
**PVs** are grouped into *Volume Groups (VG)* which abstract the underlying devices and are seen as a single logical device, with the combined storage capacity of the component PVs.

## PE:

# VG:
**VGs** can be subdivided into fixed-sized pieces called extents. 
- **Extentes** on a PV are called *Physical Extents (PE)*, while those on a Logical Volume are *Logical Extents (LE)*. Generally, each LE is mapped to a PE, but this can change if features like Disk mirroring are used.

**VG** can be subdivided into *Logical Volumes (LVs)*, which functionally work in a similar way to partitions, but with more flexibility.

***
# LV:
The size of a **LV**, as specified during its creation, is in fact defined by the size of *PEs* (4 MB by default) multiplied by the *number of extents* on the volume. From this it is easy to understand that to grow a *LV*, for example, all that the system administrator has to do is add more extents form the pool available in *VG*. Likewise, extents can be removed to shrink the *LV*.

After a *LV* is created it is seen by the operating system as a normal block device. A device will be created in dev, named as `/dev/VGNAME/LVNAME`, WHERE VGNAME is the name of the VG, and LVNAME is the name of the LV.

## LE:

***

The goal of *LVM* is to facilitate managing the storage needs of your end users. The basic unit is the *Physical Volume (PV)*, which is a block device on your system like a disk partition or a RAID array.

These devices can be formatted with a desired *filesystem* using standard utilities (like `mkfs.ext4P`, for example) and mounted using the usual method, either manually with the mount command or automatically by adding them to the `/etc/fstab` file.

*LVM* is useful in situations where you would need to add more space to a partition without having to migrate the data to a larger device.
