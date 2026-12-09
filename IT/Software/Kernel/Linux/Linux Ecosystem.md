---
tags:
  - Linux
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fembeddedlinuxlearningpoint.files.wordpress.com%2F2022%2F10%2Flinux-shell.png&f=1&nofb=1&ipt=770009454dc877728fcf5294442dc2d11b062beca951784f1ed69c7581532f72
Content:
  - Terminal
  - Shell
  - Kernel modules
  - Modules
  - Hardware
  - GUI
  - HD_Layout
  - BootProcess
Description: All system layers
---

On [[Linux]] systems, everything is a file, and is built to work together with other files.
***


When we are "talking" with the PC (by using CLI or GUI) we follow a layers system, like the down bellow:

![shell|289](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fembeddedlinuxlearningpoint.files.wordpress.com%2F2022%2F10%2Flinux-shell.png&f=1&nofb=1&ipt=770009454dc877728fcf5294442dc2d11b062beca951784f1ed69c7581532f72)

Here we can the layers of the communication with the system on [[Linux]].
![[Linux Architecture.base]]
## [[Hardware]]

## [[Modules]]:
Also called **drivers**, are pieces of codes that can be loaded or unloaded until the [[Kernel]] upon the man to extend the functionality of the [[Kernel]] without need to reboot the system.


> [!example] 
>```sh
>lsmod
>```

All computer programs follow the same general principle: ==data received from some source is transformed to generate an intelligible outcome==. In Linux Shell context, data source can be a ==local file==, a ==remote file==, a ==device==, etc. As we saw in terminal lessons, the *output* is normally rendered on the screen, but is also common to store it in a local filesystem, send it to a remote device, play it through audio speakers, etc.

Standard Linux processes have three communication channels opened by default: **standard input** (*stdin*), **standard output** (*stdout*) and the **standard error** (*stderr*). The numerical file description for those channels are respectively 0, 1 and 2. They also have device files with respective names in /dev.

These three standard communication channels allow programmers to write code that reads and writes data without worrying about the kind of media it's coming from or going to. For example, if a program needs a set of data as its input, it can just ask for data from the standard input and whatever is being used as the standard input will provide that data.

# Device Inspection:
It's important to understand how the Linux system connects *physical hardware*, *the kernel*, *device drivers*, and the *filesystems* that expose information about them.

> [!quote] LPIC1-Reference
> One of the first steps when dealing with hardware-related issues is to check if the operating system is properly detecting the device.

***
## Commands:

You can verify the disk space by using the command `df`.
>[!example]
>```sh
>df
>```

You can verify the memory in use with the command `free`.
>[!example]
>```sh
>free
>```

You can see information about the kernel and the system architecture.
> [!example] 
>```sh
>uname -a
>```

You can see runtime info with
> [!example] 
> ```sh
>uptime
>```

***

The *lspci* (list peripheral component interconnect) show all devices connected to the PCI bus (disk controller, expansion card fitted into a PCI slot, audio devices, etc...). 
>[!example]
>```sh
>lspci
>```
>The hexadecimal numbers at the beginning of each line are the unique addresses of the corresponding PCI device.
> [Img:](lspci.excalidraw)
> ![[lspci.excalidraw]]
> With the options `-s` and `-v` it's possible to see more information, including the *kernel module* on the `kernel driver in use` section.
>```sh
> lspci -s 00:00.0 -v
>```

The `lspci` belongs to the `pciutils` package.
It reads the files inside `/sys/bus/pci/` and `/sys/devices/`.
It's database is inside `/usr/share/hwdata/pci.ids`.

For more details of `lspic` check out the [terminal section.](Terminal)

***

The *lsusb* (list usb devices) show all devices connected to the machine via usb.
>[!example]
>```sh
> lsusb
>```
>The option `-t` display information in a tree map:
>```sh
> lsusb -t
>```

For more details of `lsusb` check out the [terminal section.](Terminal)

***

Both `lscpi` and `lsusb` list all PCI and USB devices identified by the OS. However, the device take some time to start operating, because every hardware part requires a software component to control the corresponding device. Those software components are called *kernel modules* and it can be part of the official Linux kernel or added separately from other sources.

- Kernel modules = drivers

Because most of manufacturers provide their own binary drivers to be installed, and they work majority for windows, they may not have a counterpart kernel module for Linux.

To interact with the kernel modules, it's preferable to use the `kmod` package.


> [!example] Example of commands from `kmod` package:
>First of all, we have the `lsmod` command, which displays all currently loaded modules:
> ```sh
> lsmod
> ```
> It output is divided into three columns:
> - *Module*
> 	Module name.
> - *Size*
> 	Amount of RAM occupied by the module, in bytes.
> - *Used by*
> 	Depending Modules.
> The command `modprobe` is used to load and unload modules:
> ```sh
>modprobe -r snd-hda-intel
>```
>The command `modinfo` shows the description about the module:
>```sh
>modinfo -p snd-hda-intel
>```

>[!quote]
[A kernel module (or loadable kernel mode) is an object file that contains code that can extend the kernel functionality at runtime (it is loaded as needed);](https://linux-kernel-labs.github.io/refs/heads/master/labs/kernel_modules.html#:~:text=A%20kernel%20module%20%28or%20loadable%20kernel%20mode%29%20is%20an%20object%20file%20that%20contains%20code%20that%20can%20extend%20the%20kernel%20functionality%20at%20runtime%20%28it%20is%20loaded%20as%20needed%29%3B)

***
## Files:

There are some files that store information about the system. 

***
## `/proc`:

First of all, we have the `/proc` directory, which store *information about running processes* and *hardware resources*. Because of that, it's really clever to check this directory when trouble shooting.


> [!example] Some examples of files with important information:
> `/proc/cpuinfo` Contains Lists detailed information about the CPU(s) found by the operating system.
>```sh
> cat /proc/cpuinfo
>```
> `/proc/interrupts` Contains a list of numbers of the interrupts per IO device for each CPU
>```sh
>cat /proc/interrupts
>```
> `/proc/ioports` contains lists currently registered Input/Output port regions in use.
>```sh
>cat /proc/ioports
>```
> `/proc/dma` lists the registered DMA (direct memory access) channels in use. 
>```sh
>cat /proc/dma
>```

This directory don't really exists on the HD, only in the RAM, because of that, it only live during system runs, because of that, it's called *pseudo-filesystem*.

***
## `/var`:

Than we have the `/sys` directory, that's similar to `/proc`, but store only device information and kernel data related to hardware. No running process here.

> [!example] Here are some examples of files and folders inside `/var` for troubleshooting.
>```sh
>tail -10 /var/log/pacman.log 
>```

***
## `/dev`:

The `/dev` directory is related to system devices. 

/dev/hda and /dev/hdb are reserved for the master and slave devices on the first IDE channel).

***
## `/etc`:

> [!example] 
> ```sh
>cat /etc/hosts
>```
>```sh
>cat /etc/hostname
>```
>```sh
>cat /etc/resolv.conf
>```
>```sh
>cat /etc/host.conf
>```
>```sh
>tail -10 /etc/services
>```
>```sh
>cat /etc/ssh/ssh_config
>```

Customized parameters for a module can be stored inside `/etc/modprobe.conf` or any other individual file with `.conf`. They can live inside `/etc/modprobe.d/` or in other directories inside `/etc`.

If a module is causing problems, you can add its name inside `/etc/modprobe.d/blacklist.conf`.