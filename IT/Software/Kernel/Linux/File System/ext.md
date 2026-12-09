---
tags:
  - FileSystemTypes
---

The **Extended Filesystem** ([[ext]]) was the first [[Filesystem]] to [[Linux]], and though the years was replaces by new versions called [[ext2]], [[ext3]] and [[ext4]], which is currently the default filesystem for many [[Linux]] [[Distro]].

The utilities `mkfs.ext2`, `mkfs.ext3` and `mkfs.ext4` are used to create [[ext2]],[[ext3]] and [[ext4]] filesystems. In fact, all of these "utilities" exist only as [[symbolic links]] to another utility called `mke2fs`. This utility alters its defaults according to the name it's called by. As such, they all have the same behavior and command line parameters.

The most simple form of usage is:
```bash
$ mkfs.ext2 TARGET
```

Where `TARGET` is the name of the [[Partition]] where the filesystem should be created. For example, to create an [[ext3]] filesystem on /dev/sdb1, the command would be:
```bash
$ mkfs.ext3 /dev/sdb1
```

Instead of using the command corresponding to the filesystem you wish to create, you can pass the `-t` parameter to `mke2fs` followed by the filesystem name. For example, the following commands are equivalent, and will create an [[ext4]] filesystem on /dev/sdb1.
```bash
$ mkfs.ext4 /dev/sdb1
$ mke2fs -t ext4 /dev/sdb1
```

## Command Line Parameters
`mke2fs` supports a wide range of command line parameters and options. Here are some of the most significant ones. All of them also apply to `mkfs.ext2`, `mkfs.ext3` and `mkfs.ext4`:

- -b SIZE
	Sets the size of the data blocks in the device to SIZE, which can be 1024, 2048 or 4096 bytes per block.

- -c
	Checks the target device for bad blocks before creating the filesystem. You can run a thorough, but much slower check by passing this parameter twice, as in mkfs.ext4 -c -c TARGET.

- -d DIRECTORY
	Copies the contents of the specified directory to the root of the new filesystem. Useful if you need to “pre-populate” the disk with a predefined set of files.

- -F
	Danger, Will Robinson! This option will force mke2fs to create a filesystem, even if the other options passed to it or the target are dangerous or make no sense at all. If specified twice (as in -F -F) it can even be used to create a filesystem on a device which is mounted or in use, which is a very, very bad thing to do.

- -L VOLUME_LABEL
	Will set the volume label to the one specified in VOLUME_LABEL. This label must be at most 16 characters long.

- -n
	This is a truly useful option that simulates the creation of the filesystem, and displays what would be done if executed without the n option. Think of it as a “trial” mode. Good to check things out before actually committing any changes to disk.

- -q
	Quiet mode. mke2fs will run normally, but will not produce any output to the terminal. Useful when running mke2fs from a script.

- -U ID
	This will set the UUID (Universally Unique Identifier) of a partition to the value specified as ID. UUIDs are 128 bit numbers in hexadecimal notation that serve to uniquely identify a partition to the operating system. This number is specified as a 32-digit string in the format 8-4-4-4-12, meaning 8 digits, hyphen, 4 digits, hyphen, 4 digits, hyphen, 4 digits, hyphen, 12 digits, like D249E380-7719-45A1-813C-35186883987E. Instead of an ID you can also specify parameters like clear to clear the filesystem UUID, random, to use a randomly generated UUID, or time to create a time-based UUID.

- -V
	Verbose mode, prints much more information during operation than usual. Useful for debugging purposes.