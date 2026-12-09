---
tags:
  - HDLayout
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.pnggallery.com%2Fwp-content%2Fuploads%2Flibrary-04.png&f=1&nofb=1&ipt=6c9aa5fb2ab16310b15e884169fff749a14518d36b1193cb54a34e43f440eee3&ipo=images
Content:
  - Shared Objects
  - Static Linking
  - Shared (dynamic) linking
  - /lib
  - ldd
  - ldconfig
Description: Pieces of compiled reusable code that are recurrently used by various programs.
---
Also known as **shared objects**, they are *pieces of compiled reusable code*, like *function* or *classes*, that are recurrently *used by various programs*.
***
# Introduction:
Similar to their *physical counterparts*, software libraries are **collections of code that intended to be used by many different programs**; just as physical libraries keep books and other resources to be used by many different people.

To build an executable file from a programs's source code, two important steps are necessary:

- **First:** The *compiler* turns the *source code* into a *machine code* that is stored in so-called *object files*.

- **Secondly:** The *linker* combines the object file and *links* then to libraries in order to generate the final executable file. This *linking* can be done *statically* or *dynamically*. Depending on which method we go for.

***
# Linking Types:

***
## Static linking:
Is when you add this library to your executable program. 

In this method, your program size is big because it has all the needed libraries. 
One good advantage is your program can be run without being dependent on other programs/libraries.

A static library is merged with the program at *linker* time. 
A copy of the *library code* is embedded into the program and becomes part of it. [^1]Thus, the program has no dependencies on the *library* at run time because the program already contains the *libraries code*. 

Having no dependencies can be seen as an advantage since you do not have to worry about making sure the used *libraries* are always available. 

On the downside, statically linked programs are heavier.

***
## Shared (or dynamic) linking:
Is when you just say in your program *"We need this and that library to run this program"*. This way your program is smaller but you need to *install those libraries separately*. This makes programs more secure (Because libraries can be updated centrally, and more advanced any improvement in library will improve the whole program), and smaller.

In the case of *shared libraries*, the *linker* simply takes care that the *program references libraries* correctly. The *linker* does, however, not copy any *library code* into the *program file*. At run time, though, the *shared library* must be available to satisfy the program's dependencies.

This is an economical approach to managing system resources as it helps *reduce the size* of *program files* and only *one copy of the library is loaded in memory*, even when it is used by multiple programs.

***
# File Naming conventions:
On [[Linux]], dynamic libraries like *libLIBNAME.so.VERSION* and are located in places like `/lib/*` and `/usr/lib/`. On [[Windows]], we call them Dynamic Linked Libraries DLLs.
***
>[!example] The name of a **shared library**, also known as *soname*, follows a pattern which is made up of three elements:
>- **Library name** (normally prefixed by *lib*)
>- **so** (which stands for "*shared object*")
>- **Version number** of the *library*
>
>Here an example: *libpthread.os.0*

By contrast, **static library** names end in *.a*, [^2]eg. *libpthread.a*.

> [!Note:]
> Because the files containing *shared libraries* must be available when the program is executed, most [[Linux]] systems contain *shared libraries*. Since *static libraries* are only required in a *dedicated file* when a program is *linked*, they might not be present on an end user system.

***
# Examples of shared libraries: 
*glibc* ([[GNU]] [[C]] *library*) is a good example of a *shared library*. On a [[Debian]] [[GNU]]/Linux 9.9 system, its file is named *libc.so.6*. Such rather general file names are normally *symbolic links* that point to the  actual file containing a library, whose name contains the exact version number.

>[!example] In case of *glibc*, this symbolic link looks like this:
>```
> ls -l /lib/x86_64-linux-gnu/libc.so.6
>lrwxrwxrwx 1 root root 12 feb 6 22:17 /lib/x86_64-linux-gnu/libc.so.6 -> libc-2.24.so
>```
This pattern of referencing share library files named by a specific version by more general file names is common practice.

>[!example] Other examples of shared libraries include:
>- **libreadline:** which allows users to *edit command lines* as they are typed in and includes support for both *Emacs* and *vi* editing modes.
>```sh
>ls -l /lib/libreadline.so
>```
>
>- **libcrypt:** which contains functions related to *encryption*, *hashing*, and *encoding*.
>```sh
>ls -l /lib/libcrypt.so
>```
>
>- **libcurl:** which is a *multiprotocol file transfer library*.
>```sh
>ls -l /lib/libcurl.so
>````

***
# Locations of shared libraries:
Libraries related to system utilities are installed in `/lib` and `/lib64` (for 32bit and 64bit libraries) and libraries installed by other software will be located at `/usr/lib/` and `/usr/lib64`.
***
Common locations for shared libraries in a Linux system are:
• `/lib`
• `/lib32`
• `/lib64`
• `/usr/lib`
• `/usr/local/lib`

>[!NOTE:]
>The concept of *shared libraries* is not exclusive on [[Linux]]. In [[Windows]], for wxample, they are called *DLL* which stands for *dynamic linked libraries*.

***
# Commands:
## The ldd command:
The `ldd` command helps you find:
- If a program is *dynamical*y or *statically* linked.
- What libraries a program needs.
>[!example] Lets have a look at two files:
>```sh
 >ldd /sbin/ldconfig     
>```
>
>```sh
>ldd /bin/ls
>```
as you can see, `ldd` tells us that the `/sbin/idconfig` is not dynamically linked but shows us the libraries needed by `/bin/ls`.

You can see more `ldd` options in [[Terminal display information commands]].

***
## The ldconfig command:
The `ldconfig` command takes care of *reading these config files*, *creating the aforementioned set of symbolic links* that help to locate the individual libraries and finally of *updating the cache file* `/etc/ls.so.cache`. [^1]Thus, `ldconfig` must be run every time configuration files are added or updated.


> [!example] 
>```sh
>$ sudoldconfig -v
>/usr/local/lib:
/lib/x86_64-linux-gnu:
libnss_myhostname.so.2 -> libnss_myhostname.so.2
libfuse.so.2 -> libfuse.so.2.9.7
libidn.so.11 -> libidn.so.11.6.16
libnss_mdns4.so.2 -> libnss_mdns4.so.2
libparted.so.2 -> libparted.so.2.0.1
(...)
>```
>```sh
># sudo ldconfig -p
>1094 libs found in the cache `/etc/ld.so.cache'
libzvbi.so.0 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzvbi.so.0
libzvbi-chains.so.0 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzvbi-chains.so.0
>libzmq.so.5 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzmq.so.5
libzeitgeist-2.0.so.0 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzeitgeist-2.0.so.0
(...)
>```


You can see options of `ldconfig` int [[Terminal File Manipulation commands]].

***
# Configuration of Shared Library Paths:
The references contained in *dynamically linked programs* are resolved by the *dynamic linker* (*ld.so* or *ld-linux.so*) when the program is run. 

The *dynamic linker* search for libraries in a number of directories. These directories are specified by the *library path*. The library path is configured in the `/etc/ld.so.conf` and, more common nowadays, in file residing in the `/etc/ls.so.conf.d` directory. 

Normally, the former includes just a single *include* line for _*.conf_ files in the latter:
```sh
cat /etc/ld.so.conf
```

The `/etc/ld.so.conf.d` directory contains _*conf_ files:
```sh
cat /etc/ls.so.conf.d/x86_64-linux-gnu.conf
# Miltiarch support
/lib/x86_64-linux-gnu
/usr/lib/x86-64-linux-gnu
```

***
# Searching for the Dependencies of a particular Executable:
To Look up the shared libraries required by a specific program. The output shows the path of the shared library file as well as the hexadecimal memory address at which is loaded:
```sh
 ldd /usr/bin/git
```

>[!example] Likewise, we use `lld` to search for dependencies of a shared object:
>```sh
>$ ldd /lib/x86_64-linux-gnu/libc.so.6
>/lib64/ld-linux-x86-64.so.2 (0x00007fbfed578000)
>linux-vdso.so.1 (0x00007fffb7bf5000)
>```

>[!example] With the `-u` (or `--unused`) option `ldd` prints the unused dependencies (if they exist):
>```sh
>ldd -u /usr/bin/git
>```

The reason for *unused dependencies* is related to the options used by the *linker* when building the binary. Although the program does not need an *unused library*, it was still linked and labelled as NEEDED in the information about the object file. 
You can investigate this using commands such as `readelf` or `objdump`.

***
# Footnote
[^1]: Because of it
[^2]: Example