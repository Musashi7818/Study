---
tags:
  - PackageManager
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Farchive.org%2Fdownload%2Fyellow-dog-linux%2FYellow_Dog_Linux_(icon).png&f=1&nofb=1&ipt=36cb547625ec80fdd7eb897d9811902511ebc216429658b68428ca31a486845e&ipo=images
---


***
# Introduction:
yum was originally developed as the *Yellow Dog Updater* (*YUP*), a tool for package management on the [[Yellow Dog]] Linux distro. Over time, it evolved to manage packages on other RPM based systems, such as Fedora, [[CentOS]], [[RHEL]] and [[Oracle]] Linux. Functionally, it is *similar to the apt* utility on [[Debian]]-based systems, being able to *search* for, *install*, *update* and *remove packages* and *automatically handle dependencies*. yum can be used to *install a single package*, or to *upgrade a whole system* at once.

***
# Searching for Packages:
In order to install a package, you need to know its name. For this you can perform a search with `yum search PATTERN`, where *PATTERN* is the name of the *package you are searching* for. The result is a list of packages whose name or summary contain the search pattern specified. 

>[!example] For example, if you need a utility to handle 7Zip compressed files (with the *.7z* extension) you can use:
>```bash
>$ yum search 7zip
>Loaded plugins: fastestmirror, langpacks
>Loading mirror speeds from cached hostfile
>* base: mirror.ufscar.br
>* epel: mirror.globo.com
>* extras: mirror.ufscar.br
>* updates: mirror.ufscar.br
>=========================== N/S matchyutr54ed: 7zip ========================
>p7zip-plugins.x86_64 : Additional plugins for p7zip
>p7zip.x86_64 : Very high compression ratio file archiver
>p7zip-doc.noarch : Manual documentation and contrib directory
>p7zip-gui.x86_64 : 7zG - 7-Zip GUI version
>Name and summary matches only, use "search all" for everything.
>```

***
# Installing, Upgrading and Removing Packages:
To install a package using yum, use the command `yum install PACKAGENAME`, where
*PACKAGENAME* is the name of the package. yum will fetch the package and corresponding dependencies from an online repository, and install everything in your system.


> [!example] 
>  ```bash
$ yum install p7zip
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
>* base: mirror.ufscar.br
>* epel: mirror.globo.com
>* extras: mirror.ufscar.br
>* updates: mirror.ufscar.br
>Resolving Dependencies
>--> Running transaction check
>---> Package p7zip.x86_64 0:16.02-10.el7 will be installed
>--> Finished Dependency Resolution
>Dependencies Resolved
>=================== Package Arch Version Repository Size ===================
>Installing:
>p7zip x86_64 16.02-10.el7 epel 604 k
>Transaction Summary
>==========================================================================
>Install 1 Package
>Total download size: 604 k
>Installed size: 1.7 M
>Is this ok [y/d/N]:
>```

To **upgrade** an installed package, use `yum update PACKAGENAME`, where *PACKAGENAME* is the name of the package you want to upgrade. 

> [!example] For example:
>```bash
>yum update wget
>
>Loaded plugins: fastestmirror, langpacks
>Loading mirror speeds from cached hostfile
>* base: mirror.ufscar.br
>* epel: mirror.globo.com
>* extras: mirror.ufscar.br
>* updates: mirror.ufscar.br
>Resolving Dependencies
>--> Running transaction check
>---> Package wget.x86_64 0:1.14-18.el7 will be updated
>---> Package wget.x86_64 0:1.14-18.el7_6.1 will be an update
>--> Finished Dependency Resolution
>Dependencies Resolved
>==========================================================================
>Package Arch Version Repository Size
>==========================================================================
>Updating:
>wget x86_64 1.14-18.el7_6.1 updates 547 k
>Transaction Summary
>==========================================================================
>Upgrade 1 Package
>Total download size: 547 k
>Is this ok [y/d/N]:
>```
>
>If you *omit the name* of a package, you can *update every package* on the system for which an update is available.
>
>To check if an update is available for a specific package, use `yum check-update PACKAGENAME`.
>
>As before, if you omit the package name, yum will check for updates for every installed package on the system.

To **remove** an installed package, use `yum remove PACKAGENAME`, where *PACKAGENAME* is the name of the package you wish to remove.

***
# Finding Which Package Provides a Specific File:
In a previous example we showed an attempt to install the *gimp* image editor, which failed
because of *unmet* dependencies. However, [[rpm]] shows which files are missing, but does *not list the name of the packages* that provide them.

For example, one of the dependencies missing was *libgimpui-2.0.so.0*. To see what package
provides it, you can use `yum whatprovides`, followed by the name of the file you are searching for.


> [!example]
>  ```bash
>yum whatprovides libgimpui-2.0.so.0
>
>Loaded plugins: fastestmirror, langpacks
>Loading mirror speeds from cached hostfile
>* base: mirror.ufscar.br
>* epel: mirror.globo.com
>* extras: mirror.ufscar.br
>  * updates: mirror.ufscar.br
>2:gimp-libs-2.8.22-1.el7.i686 : GIMP libraries
>Repo : base
>Matched from:
>Provides : libgimpui-2.0.so.0
>```

The answer is *gimp-libs-2.8.22-1.el7.i686*. You can then install the package with the command `yum install gimp-libs`.

This also works for files already in your system. 


> [!example] For example, if you wish to know where the file `etc/hosts` came from, you can use:
>```bash
>yum whatprovides /etc/hosts
>
>Loaded plugins: fastestmirror, langpacks
>Loading mirror speeds from cached hostfile
>* base: mirror.ufscar.br
>* epel: mirror.globo.com
>* extras: mirror.ufscar.br
>* updates: mirror.ufscar.br
>setup-2.8.71-10.el7.noarch : A set of system configuration and setup files
>Repo : base
>Matched from:
>Filename : /etc/hosts
>```
>
>The answer is *setup-2.8.71-10.el7.noarch*.

***
# Getting Information About a Package:
To get information about a package, such as its *version*, *architecture*, *description*, *size* and *more*,
use `yum info PACKAGENAME` where *PACKAGENAME* is the name of the package you want information for:
```bash
$ yum info firefox
Last metadata expiration check: 0:24:16 ago on Sat 21 Sep 2019 02:39:43 PM -03.
Installed Packages
Name : firefox
Version : 69.0.1
Release : 3.fc30
Architecture : x86_64
Size : 268 M
Source : firefox-69.0.1-3.fc30.src.rpm
Repository : @System
From repo : updates
Summary : Mozilla Firefox Web browser
URL : https://www.mozilla.org/firefox/
License : MPLv1.1 or GPLv2+ or LGPLv2+
Description : Mozilla Firefox is an open-source web browser, designed
: for standards compliance, performance and portability.
```

***
# Managing Software Repositories:
For yum the “*repos*” are listed in the directory [[etc]]/*yum.repos.d*/. Each repository is represented by a *.repo* file, like *CentOS-Base.repo*.

Additional, extra repositories can be added by the user by adding a *.repo* file in the directory
mentioned above, or at the end of `etc/yum.conf`. 

However, the recommended way to add or manage repositories is with the `yum-config-manager` tool.

To add a repository, use the `--add-repo` parameter, followed by the URL to a *.repo* file.

> [!example] 
> ```bash
>yum-config-manager --add-repo https://rpms.remirepo.net/enterprise/remi.repo
>
>Loaded plugins: fastestmirror, langpacks
>adding repo from: https://rpms.remirepo.net/enterprise/remi.repo
>grabbing file https://rpms.remirepo.net/enterprise/remi.repo to /etc/yum.repos.d/remi.repo
>repo saved to /etc/yum.repos.d/remi.repo
>```

>[!example] To get a list of all available repositories use `yum repolist all`. You will get an output similar to this:
>```bash
>yum repolist all
>
>Loaded plugins: fastestmirror, langpacks
>Loading mirror speeds from cached hostfile
>* base: mirror.ufscar.br
>* epel: mirror.globo.com
>* extras: mirror.ufscar.br
>* updates: mirror.ufscar.br
>repo id repo name status
>updates/7/x86_64 CentOS-7 - Updates enabled: 2,500
>updates-source/7 CentOS-7 - Updates Sources disabled
>```
>
>Disabled repositories will be ignored when installing or upgrading software. 

To **enable** or **disable** a repository, use the `yum-config-manager` utility, followed by the repository id.

In the output above, the repository id is shown on the first column (repo id) of each line. Use
only the part before the first */*, so the id for the *CentOS-7 - Updates* repo is *updates*, and not
*updates/7/x86_64*.

>[!example]
>```bash
>yum-config-manager --disable updates
>```
>The command above will **disable** the updates *repo*. 
>
>**To re-enable it use:**
>```bash
>$ yum-config-manager --enable updates
>```

>[!note:]
>Yum stores downloaded packages and associated metadata in a cache directory (usually `var/ache/yum`). As the system gets *upgraded* and *new packages* are installed, this cache can get quite large. To **clean the cache** and reclaim disk space you can use the `yum clean` command, followed by what to clean. The most useful parameters are packages (`yum clean packages`) to *delete downloaded packages and metadata* (`yum clean metadata`) to *delete associated metadata*. See the manual page for yum (type man yum) for more information.