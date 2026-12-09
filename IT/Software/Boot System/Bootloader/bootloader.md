---
tags:
  - Software
  - BootProcess
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fblogger.googleusercontent.com%2Fimg%2Fb%2FR29vZ2xl%2FAVvXsEhat-b_U-R9yFk0mtvd4mHfiUaRWWWmN6-EHhS7lLISPoaLfKU7ahQ5PvQnc7Ye52EdVlBGIEronNOehrEusdmld7Z_gPbfzqdB_N8OLHnL1LqUDu-k5Xl_8FUGCkcH6d9PKBOkSTVo3KY%2Fs1600%2Fgrub-emu.png&f=1&nofb=1&ipt=430dfb6a55b86bedf790b8c3a324a5dfcbe8a41915dca2ab524f59cf2fd555c4&ipo=images
Content:
  - GRUB
  - GRUB 2
Description:
---
***
# Introduction:
Bootloader the first [[Software]] to run when the machine is powered on and it has the propose to run the [[Kernel]] properly and hand over control for it. 


> [!note] 
>The kernel will load the necessary drivers, initialize the hardware and then load the rest of the [[OS]].

# What it is
People normally think that the Bootloader is a program inside the computer, but that's not true, in reality they are **multi-stage systems** that do different things related to Kernel initialization.
# What it does:
1. After the [[Firmware]] calls the bootloader, it runs the Kernel and initramfs.
2. Than the bootloader pas the control to the kernel.
# Where it is:
Historically, hard disks on [[IBM]] PC compatible systems were partitioned using [[MBR]] ==partitioning scheme==, created in [[1982]] for [[IBM]] PC-DOS ([[MS-DOS]])2.0.

In the scheme, the ==first 512-byte== sector of the [[Disk]] is called [[MBR]] (==Master Boot Record==) and contains a table describing the [[Partition]]s on the [[Disk]] ( the partition table) and also bootstrap code, called a [[bootloader]].

When the computer is turned on, this very a minimal (due to size restriction) bootloader code is ==loaded==, ==executed== and ==passes control== to a secondary boot loader on [[Disk]], usually located in a ==32 KB== space between [[MBR]] and the ==first partition==, which in turn will load the [[OS]].

On a [[MBR]]-partitioned [[Disk]], the boot code for GRUB is installed to the [[MBR]]. This ==loads== and ==passes control== to a "core" image installed between the [[MBR]] and the first partition. From this point, GRUB is capable of loading the rest of the needed resources (menu definitions, configuration files and extra modules) from [[Disk]].

However, [[MBR]] has limitations on the number of [[Partition]]s (originally a maximum of ==4 primary partitions==, later a maximum of ==3 primary== partitions with ==1 extended== partition subdivided into a number of ==logical partitions==) and maximum [[Disk]] sizes of ==2 TB==. To overcome these limitations a ==new partitioning scheme== called [[GPT]] (**GUID Partition Table**), part of the [[UEFI]] (**Unified Extensible Firmware Interface**) standard, was created.

[[GPT]]-partitioned [[Disk]]s can be used either with computers with the ==traditional== PC [[BIOS]] or ones with [[UEFI]] firmware. On machines with a BIOS, the second part of GRUB is stored in a special BIOS boot partition.

On systems with UEFI firmware, GRUB is loaded by the firmware from the files grubia32.efi (for 32-Bit systems) or grubx64.efi (for 64-Bit systems) from a partition called the [[ESP]] (**EFI System Partition**).

***
# Bootloader Kernel paramenters:

> [!quote] LPIC1-Reference
>[From the GRUB menu it is possible to choose which one of the installed kernels should be loaded and to pass new parameters to it. Most kernel parameters follow the pattern `option=value`](https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=From%20the%20GRUB%20menu%20it%20is%20possible%20to%20choose%20which%20one%20of%20the%20installed%20kernels%20should%20be%20loaded%20and%20to%20pass%20new%20parameters%20to%20it%2E%20Most%20kernel%20parameters%20follow%20the%20pattern%20option%3Dvalue)


> [!example] Some example of parameters are:
> **acpi**
>- *Enables*/*disables* ACPI support. `acpi-off`.
>
> **init**
> - Sets an *alternative system initiator*. 
>>[!example]  For example:
>> `init=/bin/bash` will set the Bash shell as the initiator. 
>
> - This means that a shell session will start just after the kernel boot process.
> 
> **systemd.unit**
> - Sets the _systemd_ target to be activated. 
>>[!example] For example:
>>`systemd.unit=graphical.target`. 
>
> - Systemd also accepts the numerical *runlevels* as defined for _SysV_. 
> - To activate the *runlevel 1*, for example, it is only necessary to include the number `1` or the letter `S` (short for “single”) as a kernel parameter.
>
>**mem**
> - Set the *amount of available RAM* for the system.
> - Useful for *virtual machines*
>>[!example] For example:
>>`mem=512M`
>
>**maxcpus**
> - *Limits the number of processors* (or processor cores) visible to the system in symmetric multi-processor machines. It is also useful for virtual machines. 
> - A value of `0` turns off the support for multi-processor machines and has the same effect as the kernel parameter `nosmp`. 
> - The parameter `maxcpus=2` will limit the number of processors available to the operating system to two.
> 
>**quiet**
> - *Hides* most boot messages.
> 
>**vga**
> - *Selects a video mode*. 
> - The parameter `vga=ask` will show a list of the available modes to choose from.
>
>**root**
> - *Sets the root partition*, distinct from the one pre-configured in the bootloader. 
>>[!example] For example:
>> `root=/dev/sda3`.
>
>**rootflags**
> - *Mount options* for the root filesystem.
> 
>**ro**
> - Makes the initial mount of the root filesystem *read-only*.
> 
>**rw**
> - *Allows writing* in the root filesystem during initial mount.

The changes made to kernel parameters are saved on the `/etc/default/grub` file, to make it persistent, it's necessary to use the command:
```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

That will save the changes on the `/boot/grub/grub.cfg` file.


> [!quote] LPIC1-Reference
> [Once the operating system is running, the kernel parameters used for loading the current session are available for reading in the file `/proc/cmdline`.](https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=Once%20the%20operating%20system%20is%20running%2C%20the%20kernel%20parameters%20used%20for%20loading%20the%20current%20session%20are%20available%20for%20reading%20in%20the%20file%20%2Fproc%2Fcmdline%2E)
> ```sh
>cat /proc/cmdline
>```

# Boot Directory:
![[boot]]

# Most common [[bootloader]] on [[Linux]]:
The **Grand Unified Bootloader** (GRUB) is the bootloader used on most [[Linux]] [[Distro]]. 
***
It can load the [[Linux]] [[Kernel]] or other [[OS]], such as [[Windows]], and can handle multiple [[Kernel]] images and parameters as separate menu entries. [[Kernel]] selection at boot is done via a keyboard-driven interface, and there is a [[CLI]] for editing boot options and parameters

Most [[Linux]] [[Distro]] install and configure GRUB (actually [[GRUB 2]]) automatically, so a regular user does not need to think about that. However, as system administrator, it is vital to know how to control the boot process so you can recover the system from a boot failure after a failed [[Kernel]] upgrade, for example.

![[Bootloader.base]]

