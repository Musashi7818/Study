---
tags:
  - FileSystemTypes
---

XFS is a high-performance [[Filesystem]] originally developed by [[Silicon Graphics]] in [[1993]] for its [[IRIX]] [[OS]]. Doe to its performance and reliability features, it is commonly used for servers and other environments that require high (or guaranteed) [[Filesystem]] bandwith.

Tools for managing XFS filesystem are part of the `xfsprogs`package. This package may need to be installed manually as it is not included by default in some [[Linux]] [[Distro]]. Others, like [[RHEL]]7, use XFS as the default filesystem.

XFS filesystems are divided into at least 2 parts, a log section where a log of all filesystem operations (commonly called a journal) are maintained, and the data section. The log scion may be located inside the data section (the default behavior), or even on a separate disk altogether, for better performance and reliability.

The most basic command to create an XFS filesystem is `mkfs.xfs TARGET`, where `TARGET` is the [[Partition]] you want the filesystem to be created in. For example `mkfs.xfs /dev/sda1`.

As in `mke2fs`, `mkfs.xfs` supports a number of command line options. Here are some of the most common ones:

- -b size=VALUE
	Sets the block size on the filesystem, in bytes, to the one specified in VALUE. The default value is 4096 bytes (4 KiB), the minimum is 512, and the maximum is 65536 (64 KiB).
- -m crc=VALUE
	Parameters starting with -m are metadata options. This one enables (if VALUE is 1) or disables (if VALUE is 0) the use of CRC32c checks to verify the integrity of all metadata on the disk. This enables better error detection and recovery from crashes related to hardware issues, so it is enabled by default. The performance impact of this check should be minimal, so normally there is no reason to disable it.
- -m uuid=VALUE
	Sets the partition UUID to the one specified as VALUE. Remember that UUIDs are 32-character (128 bits) numbers in hexadecimal base, specified in groups of 8, 4, 4, 4 and 12 digits separated by dashes, like 1E83E3A3-3AE9-4AAC-BF7E-29DFFECD36C0.
- -f
	Force the creation of a filesystem on the target device even if a filesystem is detected on it.
- -l logdev=DEVICE
	This will put the log section of the filesystem on the specified device, instead of inside the data section.
- -l size=VALUE
	This will set the size of the log section to the one specified in VALUE. The size can be specified in bytes, and suffixes like m or g can be used. -l size=10m, for example, will limit the log section to 10 Megabytes.
- -q
	Quiet mode. In this mode, mkfs.xfs will not print the parameters of the file system being created.
- -L LABEL
	Sets the filesystem label, which can be at most 12 characters long.
- -N
	Similar to the -n parameter of mke2fs, will make mkfs.xfs print all the parameters for the creation of the file system, without actually creating it.