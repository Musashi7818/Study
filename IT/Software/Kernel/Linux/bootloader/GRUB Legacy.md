---
tags:
  - Bootloader
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.dedoimedo.com%2Fimages%2Fcomputers_new_2%2Fgrub2-dual-boot-in-grub2.png&f=1&nofb=1&ipt=2f1d4f352bd3927461e691eccdcf62ca42bc9f5d4e843edb000f1e37ae5f86e1&ipo=images
---
The original version of GRUB (*Grand Unified Bootloader*), now known as GRUB Legacy  was developed in [[1995]] as part of the [[GNU]] Hrud project, and later was adopted as the default boot loader of many Linux distros, replacing earlier alternatives such as [[LILO]]
***
# Introduction:
GRUB Legacy is no **longer under active development** (the latest release was *0.97*, in [[2005]]), and today most major Linux distros install [[GRUB 2]] as the *default bootloader*. 

However, you may still find systems using GRUB Legacy, so it is important to know how to use it and where it  is different from GRUB 2.

***
# Installing GRUB Legacy:
## From a Running System:
To install GRUB Legacy on a *Disk* from a running system we will use the `grub-install` utility, the basic command is `grub-install DEVICE` where *DEVICE* is the Disk where you wish to install GRUB Legacy. 

>[!example] An example would be `/dev/sda`:
>```
>grub-install /dev/sda
>```

Note that you need to *specify the* **device** where GRUB Legacy will be installed, like `/dev/sda/`, ==not the partition== `/dev/sda1`.

By default *GRUB will copy the needed files* to the boot directory on the specified device.

If you wish to copy them to another directory, use the `--boot-directory=` parameter, followed by the *full path to where the files should be copied to*.

***
## From a GRUB Shell:
If you cannot boot the system for some reason and need to reinstall GRUB Legacy, you can do so from the GRUB shell on *GRUB Legacy boot disk*.

From the GRUB shell (type `c` at the boot menu to get to the `grub>` prompt), the first step is to *set the boot device*, which contains the boot directory. 

>[!example] For example, if this directory is in the first partition of the first Disk, the command would be:
>```
>grub > root (hd0,0)
>```

>[!example] If you do not know which device contains the boot directory, you can ask GRUB to search for it with the `find` command, like below:
>```
>grub> find /boot/grub/stage1
>(hd0,0)
>```

>[!example] Then, set the boot Partition as instructed above and use the setup command to install GRUB Legacy to the [[MBR]] and copy the needed files to the Disk:
>```
>grub> setup (hd0)
>```

When finished reboot the system and it should boot normally.

***
# Configuring GRUB Legacy Menu Entries and Settings:
GRUB Legacy menu entries and settings are stored in the file `/boot/grub/menu.lst`.

This is a simple text file with a list of commands and parameters, which *can be edited directly with your favorite text editor*.

Lines starting with *#* are considered *comments*, and *blank lines are ignored*.

>[!example] A menu entry has at least three commands:
>**title:**
>- Sets the title of the OS on the *menu screen*. 
>
>**root:** 
>- Tells GRUB Legacy which *device or Partition to boot from*.
>
>**kernel:**
>- Specifies the *full path to the Kernel image* that should be loaded when the corresponding entry is selected. 
>- Note that this path is relative to the device specified on the root parameter.

>[!example] A simple example follows:
>```
>$ This line is a comment
>title My Linux Distribution
>root (hd0,0)
>kernel /vmlinuz root=/dev/hda1
>```
>Unlike GRUB 2, in GRUB Legacy both disks and Partitions are numbered from zero. So, the command `root (hd0,0)` will set the boot Partition as the first Partition (0) of the first Disk (hd0).

You can omit the `root` statement if you specify the boot device before the path on the Kernel command. 

>[!example] The syntax is the same, so:
>```
>$ kernel (hd0,0)/vmlinuz root-dev/hda1
>```
>
>**is equivalent to:**
>```
>root (hd0,0)
>kernel /vmlinuz root=/dev/hda1
>```

Both will load the file *vmlinuz* from the root directory (/) of the first Partition of the first Disk (hd0,0).

The parameter `root=/dev/hda1` after the `kernel` command tells the Linux Kernel which Partition should be used as the root Filesystem. 

This is a Linux Kernel parameter, not a GRUB Legacy command.

You may need to specify the location of the initial RAM Disk image for the OS with the *initrd* parameter. 

>[!example] The full path to the file can be specified like in the kernel parameter, and you can also specify a device or partition before the path, e.g.:
>```
>$ This line is a comment
>title My Linux Distribution
>root (hd0,0)
>kernel /vmlinuz root=/dev/hda1
>initrd /initrd.img
>```

GRUB Legacy has a modular design, where modules (usually stored as *.mod* files in `/boot/grub/i386-pc`) can be loaded to add extra features, like support for unusual hardware, Filesystems or new compression algorithms.

Modules are loaded using the `module` command, followed by the full path to the corresponding *.mod* file. Keep in mind that, like kernels and *initrd* images, this path is relative to the device specified in the `root` command.

>[!example] The example below will load the module *915resolution*, needed to correctly set the frame buffer resolution on systems with Intel 800 or 900 series video chip sets.
>```
>module /boot/grub/i386-pc/915resolution.mod
>```

***
# Chainloading othe Operating Systems:
GRUB Legacy can be used to load unsupported OS, like Windows, using a process called *chainloading*. 

GRUB Legacy is loaded first, and when the corresponding option is selected the bootloader for the desired system is loaded.

>[!example] A typical entry for chainloading Windows would look like the one below:
>```
>$ Load Windows
>title Windows XP
>root (hd0,1)
>makeactive
>chainload +1
>boot
>```
>Let us walk through each parameter. 
>
>As before, *root (hd0,1)* specifies the device and Partition where the boot loader for the OS we wish to load is located. In this example, the second Partition of the first Disk.
>
> **makeactive:**
>- Will *set a flag indicating* that this is an active Partition. This only works on DOS primary partitions.
>
>**chainload +1:**
>- Tells GRUB to *load the first sector of the boot partition*. This is where bootloaders are usually located.
>
>**boot:**
>- Will *run the bootloader* and load the corresponding operating system.
