# Introduction:
This standard consists of a set of requirements and guidelines for *file* and *directory* placement under [[Unix]]-like [[OS]]. 
***

The FHS is a document that works as a blue print that can be used and modified as the need of the system.

- The guidelines are intended to support interoperability of *applications*, *system administration tools*, *development tools*, and *scripts* as well as greater uniformity of *documentation* for these systems.

Compliance with the standard is not mandatory, but almost distributions follow it.

>[!faq]
>Those interested in the details of filesystem organization can read the FHS 3.0 specification, available in multiple formats at: http://refspecs.linuxfoundation.org/fhs.shtml

[[Linux]] [[Distro]] come in all shapes and sizes, but one thing that almost all of them share is that they follow the **Filesystem Hierarchy Standard (FHS)**, which defines a "standard layout" for the filesystem, making *inter operation* and *system administration* much easier.

# Structure:
## Files:
**It is possible to define two independent distinctions among files:** 

- **Shareable**:
	The ones that can be stored on one host and used on other machines.
	Ex:
		`/usr/share` 
		`/opt`
- **Unshareable:**
	Specific to one particular machine.
	Ex:
		`/etc`
		`/boot`
		`/home`
- **Variable**:
	Files that are expected to change during system operations.
	Ex:
		`/var`
		`/run`
		`/proc`
- **Static**:
	Are the files that don't change during ordinary system operation.
	Ex:
		Application files.
		`/usr`

> [!caution] 
> It's not because the file is Unshareable that you literally can't share it with anyone.
> It means that it's not common or mandatory.

>[!quote] Rationale:
**Shareable** files can be stored on *one host* and used on *several others*. Typically, however, not all files in the filesystem hierarchy are shareable and so each system has local storage containing at least its **unshareable** files. It is convenient if all the files a system requires that are stored on a foreign host can be made available by mounting one or a few directories from the foreign host.
**Static** and **variable** files should be segregated because static files, unlike variable files, can be *stored on read-only media* and do not need to be backed up on the same schedule as variable files.
Historical [[Unix]]-like [[Filesystem]] hierarchies contained both **static** and **variable** files under both `/usr` and `/etc`. In order to realize the advantages mentioned above, the `/var` hierarchy was created and all **variable** files were transferred from `/usr` to `/var`. Consequently `/usr` can now be mounted *read-only* (if it is a separate [[Filesystem]]). 
**Variable files** have been transferred from `etc` to `var` over a longer period as technology has permitted.
Here is an example of a FHS-compliant system. (Other FHS-compliant layouts are possible.

|    x     | shareable                     | unshareable            |
| :------: | :---------------------------- | :--------------------- |
|  static  | /usr <br>/opt                 | /etc <br>/boot         |
| variable | /var/mail <br>/var/spool/news | /var/run <br>/var/lock |
## Directories:
### /:
This is the **root** directory, the **topmost directory** in the hierarchy. ==Every other directory is located inside it==. 
***
All filesystems works as a tree, where there's a starter point where all other files and directories come from.
On Unix-like systems, this starter point is the **root directory.**

> [!warning] 
 Applications must never create or require special files or sub-directories in the root directory. Other locations in the FHS hierarchy provide more than enough flexibility for any package.

>[!quote] Rationale
There are several reasons why creating a new sub-directory of the root filesystem is prohibited:
• It demands space on a root partition which the system administrator may want kept small and simple for either performance or security reasons.
• It evades whatever discipline the system administrator may have set up for distributing standard file hierarchies across mountable volumes.
Distributions should not create new directories in the root hierarchy without extremely careful consideration of the consequences including for application portability.

#### Requeriments:
The following directories, or symbolic links to directories, are required in /.

| Directory | Type: |                    Description                    |
| :-------: | :---: | :-----------------------------------------------: |
|    bin    |   l   |            Essential command binaries             |
|   boot    |   d   |          Static files of the boot loader          |
|    dev    |   d   |                   Device files                    |
|    etc    |   d   |        Host-specific system configuration         |
|    lib    |   l   |   Essential shared libraries and kernel modules   |
|   media   |   d   |          Mount point for removable media          |
|    mnt    |   d   | Mount point for mounting a filesystem temporarily |
|    opt    |   d   |            Add-on application software            |
|    run    |   d   |        Data relevant to running processes         |
|   sbin    |   l   |             Essential system binaries             |
|    srv    |   d   |     Data for services provided by this system     |
|    tmp    |   d   |                  Temporary files                  |
|    usr    |   d   |                Secondary hierarchy                |
|    var    |   d   |                   Variable data                   |
#### Specific Options:
The following directories, or symbolic links to directories, must be in /, if the corresponding subsystem is installed:

|  Directory  | Type: |                       Description                        |
| :---------: | :---: | :------------------------------------------------------: |
|    home     |   d   |             User home directories (optional)             |
| lib`<qual>` |   l   | Alternative format essential shared libraries (optional) |
|    root     |   d   |       Home directory for the root user (optional)        |
### All directories:
**Each directory listed above is specified in detail in separate subsections below:**
![[FHS.base]]
# OS Specific Annex:
This section is for additional requirements and recommendations that only apply to a specific operating system. The material in this section should never conflict with the base standard.
***
## Linux:
This is the annex for the Linux operating system.
***

### /:
**Root directory**
***
On Linux systems, if the kernel is located in /, we recommend using the names vmlinux or vmlinuz, which have been used in recent Linux kernel source packages.

### /bin:
**Essential user command binaries (for use by all users)**
***
Linux systems which require them place these additional files into /bin:
- setserial

### /dev:
**Devices and special files**
***
The following devices must exist under /dev.

/dev/null    All data written to this device is discarded. A read from this device will return an EOF condition.

/dev/zero    This device is a source of zeroed out data. All data written to this device is discarded. A read from this device will return as many bytes containing the value zero as was requested.

/dev/tty       This device is a synonym for the controlling terminal of a process. Once this device is opened, all reads and writes will behave as if the actual controlling terminal device had been opened.

> [!NOTE] Rationale
> Previous versions of the FHS had stricter requirements for /dev. Other devices may also exist in /dev. Device names may exist as symbolic links to other device nodes located in /dev or subdirectories of /dev. There is no requirement concerning major/minor number values.

### /etc:
**Host-specific system configuration**
***
Linux systems which require them place these additional files into /etc.

- lilo.conf

### /proc:
**Kernel and process information virtual filesystem**
***
The proc filesystem is the de-facto standard Linux method for handling process and system information, rather than /dev/kmem and other similar methods. We strongly encourage this for the storage and retrieval of process information as well as other kernel and memory information.

### /sbin:
**Essential system binaries**
***
Linux systems place commands relating to filesystem maintenance and boot loader management into /sbin.

Optional files for /sbin:

- Static binaries:
	- Idconfig
	- sln
	- ssync
	
	Static ln (sln) and static sync (ssync) are useful when things go wrong. The primary use of sln (to repair incorrect symlinks in /lib after a poorly orchestrated upgrade) is no longer a major concern now that the ldconfig program (usually located in /usr/sbin) exists and can act as a guiding hand in upgrading the dynamic libraries. Static sync is useful in some emergency situations. Note that these need not be statically linked versions of the standard ln and sync, but may be.
	
	The ldconfig binary is optional for /sbin since a site may choose to run ldconfig at boot time, rather than only when upgrading the shared libraries. (It's not clear whether or not it is advantageous to run ldconfig on each boot.) Even so, some people like ldconfig around for the following (all too common) situation:
	
	1. I've just removed /lib/`<file>`. 
	2. I can't find out the name of the library because ls is dynamically linked, I'm using a shell that doesn't have ls built-in, and I don't know about using "echo " as a replacement. 
	3. I have a static sln, but I don't know what to call the link.

- Miscellaneous:
	- ctrlaltdel
	- kbdrate
	So as to cope with the fact that some keyboards come up with such a high repeat rate as to be unusable, kbdrate may be installed in /sbin on some systems.
	
	Since the default action in the kernel for the Ctrl-Alt-Del key combination is an instant hard reboot, it is generally advisable to disable the behavior before mounting the root filesystem in read-write mode. Some init suites are able to disable Ctrl-Alt-Del, but others may require the ctrlaltdel program, which may be installed in /sbin on those systems.

### /sys:
**Kernel and system information virtual filesystem**
***
The sys filesystem is the location where information about devices, drivers, and some kernel features is exposed. Its underlying structure is determined by the particular Linux kernel being used at the moment, and is otherwise unspecified.

### /usr/include:
**Header files included by C programs**
***
These symbolic links are required if a C or C++ compiler is installed and only for systems not based on glibc.

```
/usr/include/asm -> /usr/src/linux/include/asm-<arch>
/usr/include/linux -> /usr/src/linux/include/linux
```

### /usr/src:
**Source code**
***
For systems based on glibc, there are no specific guidelines for this directory. For systems based on Linux libc revisions prior to glibc, the following guidelines and rationale apply:

The only source code that should be placed in a specific location is the Linux kernel source code. It is located in /usr/src/linux.

If a C or C++ compiler is installed, but the complete Linux kernel source code is not installed, then the include files from the kernel source code must be located in these directories:

```
/usr/src/linux/include/asm-<arch>
/usr/src/linux/include/linux
```

`<arch>` is the name of the system architecture.


> [!NOTE] 
> /usr/src/linux may be a symbolic link to a kernel source code tree.


> [!NOTE] Rationale
> It is important that the kernel include files be located in /usr/src/linux and not in /usr/include so there are no problems when system administrators upgrade their kernel version for the first time.

### /var/spool/cron:
**cron and at jobs**
***
This directory contains the variable data for the cron and at programs.

