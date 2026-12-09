---
tags:
  - HDLayout
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fprzutto.github.io%2Fai-server%2Faef70e5%2Fimages%2Flinux-partition-policy.png&f=1&nofb=1&ipt=a2499a5b78c64903d487567d0e6f4a7a45898ceb99757929b8e0391fba9cbace&ipo=images
Description: Logical Subsets of the Disk
Content:
  - esp
  - /boot
  - /home
  - /var
  - GPT
---

A **partition** is a *logical subset of the physical disk*, like a logical "fence". 
***
# Introduction:

Partitioning is a way to *"compartmentalize" information* stored on the [Disk](disk), separating, for example, *OS* from *user data*.

The information about the partition is stored in a **partition table**. This table includes information about the *first and last sectors* of the partition and its *type*, as well as further details on each partition.

Inside each partition there is a [filesystem](Filesystem).

Partitions *cannot span multiple disks.* But using [**Logical Volume Manager** (LVM)](LVM) instead, multiple partitions can be *combined*, even across disks, to form a single *logical volume*.

***
# Partition Tables:
![[Partition Table.base]]
# Partitioning the disks:
![[Partitioning the disk]]


# Partitions:
![[Partitions.base]]