---
tags:
  - PackageManager
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Flimirai.com%2Fwp-content%2Fuploads%2F2024%2F07%2Fimagen-22-1.jpg&f=1&nofb=1&ipt=4e40e3b6670f2ace67e7df7bad2561d22fd599d26daf5f799be8714ec114e652&ipo=images
---

***
# Introduction:
Developed by [[RedHat]], is widely used on RHEL itself and also on its decedents, like [[Fedora]], [[CentOs]] and [[Oracle]], other distros like [[openSUSE]] and even other operating systems, like IBM's [[AIX]].

The **RPM Package Manager** (*rpm*) is the essential tool for managing software packages on [[RedHat]]-based (or derived) systems.

***
# Installing, Upgrading and Removing Packages:
>[!example] The most basic operation is to **install** a package, which can be done with:
>```bash
rpm -i PACKAGENAME
>```
>Where *PACKAGENAME* is the name of the *.rpm* package you wish to install.
>
>**If there is a previous version of a package on the system, you can upgrade to a newer version using the `-U` parameter:**
>```bash
>rpm -U PACKAGENAME
>```
If there is no previous version of *PACKAGENAME* installed, then a fresh copy will be installed. To avoid this and *only upgrade an installed package*, use the `-F` option.

In both operations you can add the `-v` parameter to get a *verbose output* (*more information is shown during the installation*) and `-h` to get *hash signs* (*#*) printed as a visual aid to track installation progress. Multiple parameters can be combined into one, so `rpm -i -v -h` is the same as `rpm -ivh`.

>[!example] To **remove** an installed package, pass the `-e` parameter (as in “*erase*”) to rpm, followed by the name of the package you wish to remove:
>```bash
>rpm -e wget
>```
>
>**If an installed package depends on the package being removed, you will get an error message:**
>```bash
>rpm -e unzip
>
>error: Failed dependencies:
>/usr/bin/unzip is needed by (installed) file-roller-3.28.1-2.el7.x86_64
>```
To complete the operation, first you will need to *remove the packages* that depend on the one you wish to remove (in the example above, *file-roller*). You can pass *multiple package names* to `rpm -e` to remove multiple packages at once.

***
# Dealing with Dependencies:
More often than not, a package may depend on others to work as intended. For example, an image editor may need libraries to open *JPG* files, or a utility may need a *widget toolkit* like *Qt* or *GTK* for its user interface.

rpm will check if those dependencies are installed on your system, and will fail to install the package if they are not. In this case, rpm will list what is missing. However it cannot solve dependencies by itself.

>[!example] In the example below, the user tried to *install a package* for the *GIMP* image editor, but some dependencies were missing:
>```bash
rpm -i gimp-2.8.22-1.el7.x86_64.rpm
>
>error: Failed dependencies:
>babl(x86-64) >= 0.1.10 is needed by gimp-2:2.8.22-1.el7.x86_64
>gegl(x86-64) >= 0.2.0 is needed by gimp-2:2.8.22-1.el7.x86_64
>gimp-libs(x86-64) = 2:2.8.22-1.el7 is needed by gimp-2:2.8.22-1.el7.x86_64
>libbabl-0.1.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgegl-0.2.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimp-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpbase-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpcolor-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpconfig-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpmath-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpmodule-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpthumb-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpui-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libgimpwidgets-2.0.so.0()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libmng.so.1()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libwmf-0.2.so.7()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>libwmflite-0.2.so.7()(64bit) is needed by gimp-2:2.8.22-1.el7.x86_64
>```
It is up to the user to find the *.rpm* packages with the corresponding dependencies and install them. Package managers such as [[yum]], [[zypper]] and [[dnf]] have tools that can tell which package provides a specific file. Those will be discussed later in this lesson.


***
# Listing Installed Packages:
>[!example] To get a **list of all installed packages** on your system, use the `rpm -qa` (think of “*query all*”).
>```bash
rpm -qa
>
>selinux-policy-3.13.1-229.el7.noarch
>pciutils-libs-3.5.1-3.el7.x86_64
>redhat-menus-12.0.2-8.el7.noarch
>grubby-8.28-25.el7.x86_64
>hunspell-en-0.20121024-6.el7.noarch
>dejavu-fonts-common-2.33-6.el7.noarch
>xorg-x11-drv-dummy-0.3.7-1.el7.1.x86_64
>libevdev-1.5.6-1.el7.x86_64
>[...]
>```


***
# Getting Package Information:
To get information about an installed package, such as its *version number*, *architecture*, 
*install date*, *packager*, *summary*, *etc*., use `rpm` with the `-qi` (think of “*query info*”) parameters, followed by the package name. 

>[!example] For example:
>```bash
>rpm -qi unzip
>
>Name : unzip
>Version : 6.0
>Release : 19.el7
>Architecture: x86_64
>Install Date: Sun 25 Aug 2019 05:14:39 PM EDT
>Group : Applications/Archiving
>Size : 373986
>License : BSD
>Signature : RSA/SHA256, Wed 25 Apr 2018 07:50:02 AM EDT, Key ID 24c6a8a7f4a80eb5
>Source RPM : unzip-6.0-19.el7.src.rpm
>Build Date : Wed 11 Apr 2018 01:24:53 AM EDT
>Build Host : x86-01.bsys.centos.org
>Relocations : (not relocatable)
>Packager : CentOS BuildSystem <http://bugs.centos.org>
>Vendor : CentOS
>URL : http://www.info-zip.org/UnZip.html
>Summary : A utility for unpacking zip files
>Description : The unzip utility is used to list, test, or extract files from a zip archive. Zip archives are commonly found on MS-DOS systems. The zip utility, included in the zip package, creates zip archives. Zip and unzip are both compatible with archives created by PKWARE(R)'s PKZIP for MS-DOS, but the programs' options and default behaviors do differ in some respects.
>Install the unzip package if you need to list, test or extract files from a zip archive.
>```
>
>To get a **list of what files are inside an installed package** use the `-ql` parameters (think of “*query list*”) followed by the package name:
>```bash
$ rpm -ql unzip
>/usr/bin/funzip
>/usr/bin/unzip
>/usr/bin/unzipsfx
>/usr/bin/zipgrep
>/usr/bin/zipinfo
>/usr/share/doc/unzip-6.0
>/usr/share/doc/unzip-6.0/BUGS
>/usr/share/doc/unzip-6.0/LICENSE
>/usr/share/doc/unzip-6.0/README
>/usr/share/man/man1/funzip.1.gz
>/usr/share/man/man1/unzip.1.gz
>/usr/share/man/man1/unzipsfx.1.gz
>/usr/share/man/man1/zipgrep.1.gz
>/usr/share/man/man1/zipinfo.1.gz
>```
>
>If you wish to **get information or a file listing from a package that has not been installed yet**, just add the `-p` parameter to the commands above, followed by the name of the RPM file (*FILENAME*).
>
>So `rpm -qi PACKAGENAME` becomes `rpm -qip FILENAME`, and `rpm -ql PACKAGENAME` becomes `rpm -qlp FILENAME`, as shown below.
>```bash
>rpm -qip atom.x86_64.rpm
>
>Name : atom
>Version : 1.40.0
>Release : 0.1
>Architecture: x86_64
>Install Date: (not installed)
>Group : Unspecified
>Size : 570783704
>License : MIT
>Signature : (none)
>Source RPM : atom-1.40.0-0.1.src.rpm
>Build Date : sex 09 ago 2019 12:36:31 -03
>Build Host : b01bbeaf3a88
>Relocations : /usr
>URL : https://atom.io/
>Summary : A hackable text editor for the 21st Century.
>Description : A hackable text editor for the 21st Century.
>```
>
>```bash
>rpm -qlp atom.x86_64.rpm
>
>/usr/bin/apm
>/usr/bin/atom
>/usr/share/applications/atom.desktop
>/usr/share/atom
>/usr/share/atom/LICENSE
>/usr/share/atom/LICENSES.chromium.html
>/usr/share/atom/atom
>/usr/share/atom/atom.png
>/usr/share/atom/blink_image_resources_200_percent.pak
>/usr/share/atom/content_resources_200_percent.pak
>/usr/share/atom/content_shell.pak
>(listing goes on)
>```

***
# Finding Out Which Package Owns a Specific File:
To find out which **installed package owns a file**, use the `-qf` (think “*query file*”) followed by the full path to the file.

> [!example] 
>  ```bash
>rpm -qf /usr/bin/unzip
>
>unzip-6.0-19.el7.x86_64
>```
>In the example above, the file *bin unzip* belongs to the *unzip-6.0-19.el7.x86_64* package.