# System Architecture:
1. Determine and configure hardware settings:
	Device Inspection.
	Information and Device files.
	Storage Devices.
2. Boot the System: 
	BIOS vs UEFI.
	Bootloader.
		MBR vs GPT.
	System Initialization.
	Initialization Inspection.


> [!NOTE] Key knowledge areas
> **1.** Weight 2
> - Enable/disable integrated peripherals.
> - Differ between various types of mass storage devices.
> - Determine hardware resources for devices.
> - Tools and utilities to list various hardware information (e.g *lsusb*, *lspci*, etc...).
> - Tools to manage kernel modules (*lsmod*, *modprobe*, etc...)
> - Tools and multitudes to manipulate USB devices.
> - Conceptual understanding of sysfs, udev and dbus.
> - Hardware related to special files (*/dev/*, */proc/* and */sys*.)
>
>**2.** Weight 3
>- Provide common commands to the *bootloader* and options to the *kernel* at boot time.
>- Demosntrate knowledge of the boot sequence from *BIOS/UEFI* to boot completion.
>- Understanding of *SysVinit* and *systemd*.
>- Awareness of *Upstart*.
>- Check *boot events* in the *log files*.
>- Set default *runlevel* or *boot target*.
>- Change between *runlevels* / *boot targets* including *single user mode*.
>- *Shutdown* and *reboot* from the command line.
>- *Alert users* before switching runlevels / boot target or other major system events.
>- Properly *terminate processes*.
>- Awareness of *acpid*.

# Linux Installation & Package Management:
1. Design hard disk layout.
	Disks Partitions and LVM.
	Mounting Points.
	File Systems.
2. Boot manager.
	GRUB
	`/boot` partition
3. Shared Libraries.
4. Package Managers.
5. Virtualization guest.
# GNU & UNIX command:
1. Terminal Basics
	 System Info.
	 Command History & Info.
	 Variables.
	 Special Characters.
2. Process text streams & filters:
	Redirection and pipes.
	Processing Text Streams.
3. Basic file management:
	Manipulate files.
	Manage Directories.
	File Globbing & Wildcards.
	Search & Archive files.
	File editing.
4. Proceses:
	Job Control.
	Process.
	Terminal Multiplexers.
	GNU Screen.
	tmux.
	Linux Scheduler
	Reading Priorities.
	Process Niceness.
# Devices, Linux Filesystems, FHS:
