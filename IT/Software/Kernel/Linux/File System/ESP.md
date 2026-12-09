---
tags:
  - Partition
ImgUrl: https://images.openai.com/static-rsc-4/9Cncfvj_oLYOv9pLzrhJ7ohlTx0DwqT4PhT2PRTMuVFJT6yEVXhJPD2RPOeoHmT76cqw7-UXm8dVaz61syVzmtVKMYOgKSJwXztZ_VWAJhbffNElynTXrlbxAxU7mMbtS5zIPLGP1ccmOPA7v6KCuW1vz4f6rkfwW-CMzMOzZ-pNdba_2rIxxesNe9CgtGIW?purpose=fullsize
---

The EFI System Partition (ESP) is used by machines based on the [[UEFI]]   to store the boot loaders and kernel images for the operating systems installed.
***
# Introduction:
This partition is formatted in a FAT-based filesystem. On a disk partition with a [[GUID]] Partition Table it has a globally unique identifier of C12A7328-F81F-11D2-BA4B-00A0C9EC93B. If the disk was formatted under the [[MBR]] partition scheme the partition ID is 0xEF.

On machines running Microsoft [[Windows]] this partition is usually the first on on the disk, although this is not required. The ESP is created (or populated) by the operating system upon installation, and on a [[Linux]] system is mounted under `/boot/EFI`.