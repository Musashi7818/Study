---
tags:
  - PackageManager
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fvelog.velcdn.com%2Fimages%2Fqlgks1%2Fpost%2Fa491ee0e-efee-48b9-b6df-efafd4851200%2Fimage.png&f=1&nofb=1&ipt=d8968cda89a99a774eb0d2ba895fd780aee67e0dc0a84fb479810a1d0c22b63f&ipo=images
---


***
# Introduction:
The **Advanced Package Tool** (apt) is a **package management system**, including a set of tools, that greatly simplifies package *installation*, *upgrade*, *removal and management*. APT provides features like *advanced search capabilities* and *automatic dependency resolution*.
APT is not a “substitute” for [[dpkg]]. You may think of it as a “*front end*”, *streamlining operations* and *filling gaps* in dpkg functionality, like dependency resolution.

apt works in concert with **software repositories** which contain the *packages available to install*. Such repositories may be a *local* or *remote server*, or (less common) even a [[CD-ROM]] disc.

Linux distros, such as [[Debian]] and [[Ubuntu]], maintain their own repositories, and other
repositories may be maintained by developers or user groups to provide software not available from the main distribution repositories.

>[!example] There are many utilities that interact with APT, the main ones being:
>`apt-get`
>- used to *download*, *install*, *upgrade* or *remove* packages from the system
>
>`apt-cache`
>- used to **perform operations**, like *searches*, in the package index.
>
>`apt-file`
>- used for *searching for files inside packages*.
>
>There is also a “*friendlier*” utility named simply `apt`, combining the most used options of `apt-get` and `apt-cache` in one utility. Many of the commands for `apt` are the same as the ones for `apt-get`, so they are in many cases *interchangeable*. 
>
>However, since apt may not be installed on a system, it is recommended to learn how to use `apt-get` and `apt-cache`.

>[!Note:]
>`apt` and `apt-get` may require a *network connection*, because packages and package indexes may need to be *downloaded from a remote server*.

***
# Updating the Package Index:
Before *installing* or *upgrading* software with apt, it is recommended to **update the package index** first in order to retrieve information about *new and updated packages*. 

>[!example] This is done with the `apt-get` command, followed by the `update` parameter:
>```bash
>$ apt-get update
>Ign:1 http://dl.google.com/linux/chrome/deb stable InRelease
>Hit:2 https://repo.skype.com/deb stable InRelease
>Hit:3 http://us.archive.ubuntu.com/ubuntu disco InRelease
>Hit:4 http://repository.spotify.com stable InRelease
>Hit:5 http://dl.google.com/linux/chrome/deb stable Release
>Hit:6 http://apt.pop-os.org/proprietary disco InRelease
>Hit:7 http://ppa.launchpad.net/system76/pop/ubuntu disco InRelease
>Hit:8 http://us.archive.ubuntu.com/ubuntu disco-security InRelease
>Hit:9 http://us.archive.ubuntu.com/ubuntu disco-updates InRelease
>Hit:10 http://us.archive.ubuntu.com/ubuntu disco-backports InRelease
>Reading package lists... Done
>```

> [!tip]
> Instead of `apt-get update`, you can also use `apt update`.

***
# Installing and Removing Packages:
With the *package index updated* you may now **install a package**. 

>[!example] This is done with `apt-get install`, followed by the name of the package you wish to install:
>```bash
>$ apr-get install xournal
>Reading package lists... Done
>Building dependency tree
>Reading state information... Done
>The following NEW packages will be installed:
>xournal
>0 upgraded, 1 newly installed, 0 to remove and 75 not upgraded.
>Need to get 285 kB of archives.
>After this operation, 1041 kB of additional disk space will be used.
>```

>[!example] Similarly, to **remove** a package use `apt-get remove`, followed by the package name:
>```bash
>$ apt-get remove xournal
>Reading package lists... Done
>Building dependency tree
>Reading state information... Done
>The following packages will be REMOVED:
>xournal
>0 upgraded, 0 newly installed, 1 to remove and 75 not upgraded.
>After this operation, 1041 kB disk space will be freed.
>Do you want to continue? [Y/n]
>```

Be aware that when *installing* or *removing* packages, apt will do *automatic dependency resolution*. This means that any *additional packages needed* by the package you are installing will also *be installed*, and that packages that depend on the package you are removing *will also be removed*. 

>[!example] apt will *always show* what will be *installed* or *removed* before *asking* if you want to continue:
>```bash
>$ apt-get remove p7zip
>Reading package lists... Done
>Building dependency tree
>The following packages will be REMOVED:
>android-libbacktrace android-libunwind android-libutils
>android-libziparchive android-sdk-platform-tools fastboot p7zip p7zip-full
>0 upgraded, 0 newly installed, 8 to remove and 75 not upgraded.
>After this operation, 6545 kB disk space will be freed.
>Do you want to continue? [Y/n]
>```
Note that when a package is removed the corresponding *configuration files are left* on the system.

>[!example] To **remove** the package and any configuration files, use the `purge` parameter instead of `remove` or the `remove` parameter with the `--purge` option:
>```bash
>$ apt-get purge p7zip
>```
>or
>```bash
>$ apt-get remove --purge p7zip
>```

>[!tip]
>You can also use `apt install` and `apt remove`.

***
# Fixing Broken Dependencies:
It is possible to have “*broken dependencies*” on a system. This means that one or more of the installed packages depend on other packages that have not been installed, or are not present anymore. This may happen due to an apt error, or because of a manually installed package.

To solve this, use the `apt-get install -f` command. This will try to “*fix*” the broken packages by *installing the missing dependencies*, ensuring that all packages are consistent again.

> [!tip]
> You can also use `apt install -f`.

***
# Upgrading Packages
apt can be used to automatically **upgrade** any installed packages to the latest versions available from the repositories. This is done with the `apt-get upgrade` command. 

>[!example] Before running it, first *update* the package index with `apt-get update`:
>```bash
>apt-get update
>
>Hit:1 http://us.archive.ubuntu.com/ubuntu disco InRelease
>Hit:2 http://us.archive.ubuntu.com/ubuntu disco-security InRelease
>Hit:3 http://us.archive.ubuntu.com/ubuntu disco-updates InRelease
>Hit:4 http://us.archive.ubuntu.com/ubuntu disco-backports InRelease
>Reading package lists... Done
>```
>
>Than upgrade the files with `apt-get upgrade`:
>```sh
>apt-get upgrade
>
>Reading package lists... Done
>Building dependency tree
>Reading state information... Done
>Calculating upgrade... Done
>The following packages have been kept back:
>	gnome-control-center
>The following packages will be upgraded:
>	cups cups-bsd cups-client cups-common cups-core-drivers cups-daemon
>	cups-ipp-utils cups-ppdc cups-server-common firefox-locale-ar (...)
>74 upgraded, 0 newly installed, 0 to remove and 1 not upgraded.
>Need to get 243 MB of archives.
>After this operation, 30.7 kB of additional disk space will be used.
>Do you want to continue? [Y/n]
>```

The summary at the bottom of the output shows how many packages will be *upgraded*, how many will be *installed*, *removed* or *kept back*, the total download size and how much extra disk space will be needed to complete the operation. To complete the upgrade, just answer `Y` and wait for `apt-get` to finish the task.

To upgrade a single package, just run `apt-get upgrade` followed by the package name. As in dpkg, `apt-get` will first check if a previous version of a package is installed. If so, the package will be *upgraded* to the newest version available in the repository. If not, a fresh copy will be installed.

> [!tip]
> You can also use `apt upgrade` and `apt update`.

***
# The Local Cache:
When you install or update a package, the corresponding *.deb* file is downloaded to a local cache directory before the package is installed. By default, this directory is var/*cache*/*apt*/*archives*.
Partially downloaded files are copied to var/*cache*/*apt*/*archives*/*partial*/.

As you *install* and *upgrade* packages, the cache directory can *get quite large*. To reclaim space, you can **empty** the cache by using the `apt-get clean` command. This will remove the contents of the var/*cache*/*apt*/*archives* and var/*cache*/*apt*/*archives*/*partial*/ directories.

>[!tip]
>You can also use `apt clean`.

***
# Searching for Packages:
The `apt-cache` utility can be used to perform operations on the package index, such as *searching* for a specific package or listing which packages contain a specific file.
To conduct a search, use `apt-cache search` followed by a *search pattern*. 

>[!example] The output will be a list of every package that contains the *pattern*, either in its *package name*, *description* or *files provided*.
>```bash
>apt-cache search p7zip
>
>liblzma-dev - XZ-format compression library - development files
>liblzma5 - XZ-format compression library
>forensics-extra - Forensics Environment - extra console components (metapackage)
>p7zip - 7zr file archiver with high compression ratio
>p7zip-full - 7z and 7za file archivers with high compression ratio
>p7zip-rar - non-free rar module for p7zip
>```

In the example above, the entry *liblzma5 - XZ-format* compression library does not seem to match the pattern. 

>[!example] However, if we show the full information, including description, for the package using the `show` parameter, we will find the pattern there:
>```bash
>apt-cache show liblzma5
>
>Package: liblzma5
>Architecture: amd64
>Version: 5.2.4-1
>Multi-Arch: same
>Priority: required
>Section: libs
>Source: xz-utils
>Origin: Ubuntu
>Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
>Original-Maintainer: Jonathan Nieder <jrnieder@gmail.com>
>Bugs: https://bugs.launchpad.net/ubuntu/+filebug
>Installed-Size: 259
>Depends: libc6 (>= 2.17)
>Breaks: liblzma2 (<< 5.1.1alpha+20110809-3~)
>Filename: pool/main/x/xz-utils/liblzma5_5.2.4-1_amd64.deb
>Size: 92352
>MD5sum: 223533a347dc76a8cc9445cfc6146ec3
>SHA1: 8ed14092fb1caecfebc556fda0745e1e74ba5a67
>SHA256: 01020b5a0515dbc9a7c00b464a65450f788b0258c3fbb733ecad0438f5124800
>Homepage: https://tukaani.org/xz/
>Description-en: XZ-format compression library XZ is the successor to the Lempel-Ziv/Markov-chain Algorithm compression format, which provides memory-hungry but powerful compression (often better than bzip2) and fast, easy decompression.
>.
>The native format of liblzma is XZ; it also supports raw (headerless) streams and the older LZMA format used by lzma. (For 7-Zip's related format, use the p7zip package instead.)
>```
You can use regular expressions with the search pattern, allowing for very complex (and precise) searches.

>[!tip]
>You can also use `apt search` instead of `apt-cache search` and `apt show` instead of `apt-cache show`.

***
# The Sources List:
apt uses a list of sources to know where to get packages from. This list is stored in the file *sources.list*, located inside the etc/*apt* directory. This file can be edited directly with a text
editor, like *vi*, *pico* or *nano*, or with graphical utilities like *aptitude* or *synaptic*.

>[!example] A typical line inside sources.list looks like this:
>```bash
>deb http://us.archive.ubuntu.com/ubuntu/ disco main restricted universe multiverse
>```
>
>==🟣The syntax is archive type, URL, distribution and one or more components, where:==
>
>**Archive type**:
>- A repository may contain packages with *ready-to-run* software (binary packages, type *deb*) or with the source code to this software (source packages, type *deb-src*). The example above provides binary packages.
>
>**URL:**
>- The URL for the repository.
>
>**Distribution:**
>- The *name* (or *code name*) for the distros for which packages are provided. One repository may host packages for multiple distros. In the example above, *disco* is the ==code name== for *Ubuntu 19.04 Disco Dingo*.
>
>**Components:**
>- Each component represents a set of packages. These components may be different on different Linux distros. For example, on Ubuntu and *derivatives*, they are:
>
>**main:**
>- Contains *officially supported*, *open-source* packages.
>
>**restricted:**
>- Contains *officially supported*, *closed-source* software, like *device drivers* for *graphic cards*, for example.
>
>**universe:**
>- Contains *community maintained open-source* software.
>
>**multiverse:**
>- Contains *unsupported*, *closed-source* or *patent-encumbered* software.
>
>==🟣On Debian, the main components are:==
>
>**main:**
>- consists of packages compliant with the *Debian Free Software Guidelines* ([[DFSG]]), which *don't rely on software outside this area* to operate. Packages included here are considered to be part of the Debian distros.
>
>**contrib:**
>- contains *DFSG-compliant packages*, but which depend on other packages that are not in main.
>
>**non-free:**
>- contains packages that are not compliant with the [[DFSG]].
>
>**security:**
>- contains *security updates*.
>
>**backports:**
>- contains more *recent versions* of packages that are in main. The development cycle of the stable versions of Debian is quite long (around two years), and this ensures that users can get the *most up-to-date packages* without having to modify the main core repository.

>[!Note:]
>You can learn more about the Debian Free Software Guidelines at: https://www.debian.org/social_contract#guidelines

To add a new repository to get packages from, you can simply add the corresponding line (usually provided by the repository maintainer) to the end of *sources.list*, save the file and reload the package index with `apt-get update`. After that, the packages in the new repository will be available for installation using apt-get install.

Keep in mind that lines starting with the *#* character are considered comments, and are ignored.

***
# The /etc/apt/sources.list.d Directory:
Inside the etc/*apt*/*sources.list.d* directory you can add files with additional repositories to
be used by apt, without the need to modify the main etc/*apt*/*sources.list* file. These are simple text files, with the same syntax described above and the *.list* file extension.

Below you see the contents of a file called etc/*apt*/*sources.list.d*/*buster-backports.list*:
```bash
deb http://deb.debian.org/debian buster-backports main contrib non-free
deb-src http://deb.debian.org/debian buster-backports main contrib non-free
```

***
# Listing Package Contents and Finding Files:
A utility called `apt-file` can be used to perform **more operations** in the package index, like *listing* the contents of a package or *finding* a package that contains a specific file. This utility may not be installed by default in your system. 

>[!example] In this case, you can usually install it using `apt-get`:
>```bash
>apt-get install apt-file
>```
>
>**After installation, you will need to *update* the package cache used for `apt-file`:**
>```bash
>apt-file update
>```
This usually takes only a few seconds. After that, you are ready to use `apt-file`.
>
>**To list the contents of a package, use the list parameter followed by the package name:**
>```bash
>$ apt-file list unrar
>unrar: /usr/bin/unrar-nonfree
>unrar: /usr/share/doc/unrar/changelog.Debian.gz
>unrar: /usr/share/doc/unrar/copyright
>unrar: /usr/share/man/man1/unrar-nonfree.1.gz
>```

>[!tip]
>You can also use `apt list` instead of `apt-file list`.

You can search all packages for a file using the search parameter, followed by the file name. For example, if you wish to know which package provides a file called *libSDL2.so*, you can use:

```bash
$ apt-file search libSDL2.so
libsdl2-dev: /usr/lib/x86_64-linux-gnu/libSDL2.so
```

The answer is the package *libsdl2-dev*, which provides the file `/usr/lib/x86_64-linux-gnu/libSDL2.so`.

The difference between `apt-file search` and `dpkg-query` is that `apt-file search` will also search *uninstalled packages*, while `dpkg-query` can only show files that belong to an *installed package*.