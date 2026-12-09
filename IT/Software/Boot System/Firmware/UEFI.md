---
tags:
  - Firmware
ImgUrl: https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTSdItS4zdNx1xjKsPQwFDmzgtJ9AJckOS4ZgUgIRz9o29ix7yOFvz9nwM&s=10
Content:
  - esp
  - secure boot
  - Boot process
---
The UEFI, short for **Unified Extensible Firmware Interface**, is a new and modern [[Firmware]]. 
***
The *UEFI does not rely on the [[MBR]]*, taking into account only the settings stored in its non-volatile memory ([[NVRAM]]) attached to the [[motherboard]].

These definitions indicate the location of the UEFI compatible programs, called _EFI applications_, that will be executed automatically or called from a boot menu. 

**EFI applications** can be *bootloaders*, *OS selectors*, *tools for system diagnostics and repair*, etc. They must be in a conventional storage device partition and in a compatible filesystem. 

The standard compatible filesystems are [[FAT12]], [[FAT16]] and [[FAT32]] for block devices and [[ISO-9660]] for optical media. This approach allows for the implementation of much more sophisticated tools than those possible with [[BIOS]].

It's not stored in a NV memory chip.

***
# ESP:

The partition containing the EFI applications is called the _EFI System Partition_ or just **ESP**. This partition must *not be shared* with other system filesystems, like the root filesystem or user data filesystems. The EFI directory in the [[ESP]] partition contains the applications pointed to by the entries saved in the [[NVRAM]].

***
# Boot process:

>[!example] Generally speaking, the pre-operating system boot steps on a system with UEFI are:
>
>1. The *POST* (power-on self-test) process is executed to identify simple hardware failures as soon as the machine is powered on.
   > 
>2. The *UEFI* activates the basic components to load the system, like video output, keyboard and storage media.
  >  
>3. *UEFI*’s firmware reads the definitions stored in [[NVRAM]] to execute the pre-defined *EFI application* stored in the *ESP* partition’s filesystem. Usually, the pre-defined EFI application is a [[bootloader]].
  >  
>4. If the pre-defined *EFI application* is a [[bootloader]], it will load the [[Kernel]] to start the [[OS]].

***
# Secure Boot:

The *UEFI* standard also supports a feature called **Secure Boot**, which only allows the execution of signed *EFI applications*, that is, EFI applications authorized by the [[hardware]] manufacturer. This feature increases the protection against malicious [[Software]], but can make it difficult to install [[OS]] not covered by the manufacturer’s warranty.
