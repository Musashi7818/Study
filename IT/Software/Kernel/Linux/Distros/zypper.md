---
tags:
  - PackageManager
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fupload.wikimedia.org%2Fwikipedia%2Fcommons%2Fthumb%2F8%2F8c%2FOpenSUSE_Geeko_button_bling3.svg%2F500px-OpenSUSE_Geeko_button_bling3.svg.png&f=1&nofb=1&ipt=76d0fd46ecd7e84824826892580193916577d35badd3182c0e8a3aa4cd750bb4&ipo=images
---

***
# Introduction:
zypper is the **package management tool** used on [[SUSE]] [[Linux]] and [[OpenSUSE]]. 
Feature-wise it is *similar* to [[apt]] and [[yum]], being able to *install*, *update* and *remove packages* from a system, with *automated dependency resolution*.

***
# Updating the Package Index:
Like other **package management tools**, `zypper` works with *repositories* containing packages and metadata. This metadata needs to be refreshed from time to time, so that the utility will know about the latest packages available. 

>[!example] To do a refresh, simply type `refresh`:
>```bash
zypper refresh
>
>Repository 'Non-OSS Repository' is up to date.
>Repository 'Main Repository' is up to date.
>Repository 'Main Update Repository' is up to date.
>Repository 'Update Repository (Non-Oss)' is up to date.
>All repositories have been refreshed.
>```

zypper has an *auto-refresh feature* that can be enabled on a per-repository basis, meaning that some *repos* may be refreshed *automatically* before a query or package installation, and others may need to be refreshed *manually*.

***
# Searching for Packages
>[!example] To search for a package, use the `search` (or `se`) operator, followed by the package name:
>```bash
>zypper se gnumeric
>
>Loading repository data...
>Reading installed packages...
>S | Name | Summary | Type
>--+----------------+-----------------------------------+--------
>| gnumeric | Spreadsheet Application | package
>| gnumeric-devel | Spreadsheet Application | package
>| gnumeric-doc | Documentation files for Gnumeric | package
>| gnumeric-lang | Translations for package gnumeric | package
>```
>
>The *search* operator can also be used to obtain a list of all the *installed* packages in the system. To do so, use the `-i` parameter *without a package* name, as in `zypper se -i`.

To see if a *specific package is installed*, add the *package name* to the command above. 

>[!example] For example, the following command will search among the installed packages for any containing “firefox” in the name:
>```bash
>zypper se -i firefox
>
>Loading repository data...
>Reading installed packages...
>S | Name | Summary | Type
>--+------------------------------------+-------------------------+--------
>i | MozillaFirefox | Mozilla Firefox Web B-> | package
>i | MozillaFirefox-branding-openSUSE | openSUSE branding of -> | package
>i | MozillaFirefox-translations-common | Common translations f-> | package
>```
>To search only among non-installed packages, add the `-u` parameter to the `se` operator.

***
# Installing, Upgrading and Removing Packages:
To install a software package, use the install (or `in`) operator, followed by the *package name*.

>[!example] Like so:
>```bash
>zypper in unrar
>
>zypper in unrar
>Loading repository data...
>Reading installed packages...
>Resolving package dependencies...
>The following NEW package is going to be installed:
>unrar
>1 new package to install.
>Overall download size: 141.2 KiB. Already cached: 0 B. After the operation, additional 301.6
>KiB will be used.
>Continue? [y/n/v/...? shows all options] (y): y
>Retrieving package unrar-5.7.5-lp151.1.1.x86_64
>(1/1), 141.2 KiB (301.6 KiB unpacked)
>Retrieving: unrar-5.7.5-lp151.1.1.x86_64.rpm .......................[done]
>Checking for file conflicts: .......................................[done]
>(1/1) Installing: unrar-5.7.5-lp151.1.1.x86_64 .....................[done]
>```
>zypper can also be used to install an [[rpm]] package on [[Disk]], while trying to satisfy its dependencies using packages from the repositories. To do so, just provide the *full path* to the package instead of a *package name*, like [[zypper]] in `/Home/john/newpackage.rpm`.

To *update packages* installed on the system, use `zypper update`. As in the installation process, this will show a *list of packages* to be *installed/upgraded* before asking if you want to proceed.

If you wish to only *list the available updates*, *without installing anything*, you can use `zypper list-updates`.

>[!example] To remove a package, use the *remove* (or `rm`) operator, followed by the package name:
>```bash
>$ zypper rm unrar
>Loading repository data...
>Reading installed packages...
>Resolving package dependencies...
>The following package is going to be REMOVED:
>unrar
>1 package to remove.
>After the operation, 301.6 KiB will be freed.
>Continue? [y/n/v/...? shows all options] (y): y
>(1/1) Removing unrar-5.7.5-lp151.1.1.x86_64 ........................[done]
>```

Keep in mind that removing a package also *removes any other packages that depend on it*. 

>[!example] For example:
>```bash
>zypper rm libgimp-2_0-0
>
>Loading repository data...
>Warning: No repositories defined. Operating only with the installed resolvables. Nothing can
>be installed.
>Reading installed packages...
>Resolving package dependencies...
>The following 6 packages are going to be REMOVED:
>gimp gimp-help gimp-lang gimp-plugins-python libgimp-2_0-0
>libgimpui-2_0-0
>6 packages to remove.
>After the operation, 98.0 MiB will be freed.
>Continue? [y/n/v/...? shows all options] (y):
>```

***
# Finding Which Packages Contain a Specific File
To see which packages contain a specific file, use the `search` operator followed by the 
`--provides` parameter and the name of the file (or full path to it). 

>[!example] For example, if you want to know which packages contain the file *libgimpmodule-2.0.so.0* in `/usr/lib64/` you would use:
>```bash
>zypper se --provides /usr/lib64/libgimpmodule-2.0.so.0
>
>Loading repository data...
>Reading installed packages...
>S | Name | Summary | Type
>--+---------------+----------------------------------------------+--------
>i | libgimp-2_0-0 | The GNU Image Manipulation Program - Libra-> | package
>```

***
# Getting Package Information
To see the *metadata associated* with a package, use the `info` operator followed by the *package name*. 

This will provide you with the *origin repository*, *package name*, *version*, *architecture*, *vendor*, *installed size*, if it is *installed or not*, the *status* (if it is up-to-date), the *source package* and a *description*.

>[!example]
>```bash
>zypper info gimp
>
>Loading repository data...
>Reading installed packages...
>Information for package gimp:
>-----------------------------
>Repository : Main Repository
>Name : gimp
>Version : 2.8.22-lp151.4.6
>Arch : x86_64
>Vendor : openSUSE
>Installed Size : 29.1 MiB
>Installed : Yes (automatically)
>Status : up-to-date
>Source package : gimp-2.8.22-lp151.4.6.src
>Summary : The GNU Image Manipulation Program
>Description :
>The GIMP is an image composition and editing program, which can be
>used for creating logos and other graphics for Web pages. The GIMP
>offers many tools and filters, and provides a large image
>manipulation toolbox, including channel operations and layers, effects, subpixel imaging and antialiasing, and conversions, together
>with multilevel undo. The GIMP offers a scripting facility, but many
>of the included scripts rely on fonts that we cannot distribute.
>```


***
# Managing Software Repositories:
zypper can also be used to manage software repositories. To see a list of all the repositories currently registered in your system, use `zypper repos`:

>[!example]
>```bash
>zypper repos
>
>Repository priorities are without effect. All enabled repositories share the same priority.
># | Alias | Name | Enabled | GPG Check |
>Refresh
>---+---------------------------+------------------------------------+-------
>1 | openSUSE-Leap-15.1-1 | openSUSE-Leap-15.1-1 | No | ---- | ----
>2 | repo-debug | Debug Repository | No | ---- | ----
>3 | repo-debug-non-oss | Debug Repository (Non-OSS) | No | ---- | ----
>4 | repo-debug-update | Update Repository (Debug) | No | ---- | ----
>5 | repo-debug-update-non-oss | Update Repository (Debug, Non-OSS) | No | --
>6 | repo-non-oss | Non-OSS Repository | Yes | (r ) Yes | Yes
>7 | repo-oss | Main Repository | Yes | (r ) Yes | Yes
>8 | repo-source | Source Repository | No | ---- | ----
>9 | repo-source-non-oss | Source Repository (Non-OSS) | No | ---- | ----
>10 | repo-update | Main Update Repository | Yes | (r ) Yes | Yes
>11 | repo-update-non-oss | Update Repository (Non-Oss) | Yes | (r ) Yes | Yes
>```

See in the *Enabled column* that some repositories are enabled, while others are not. You can
change this with the `modifyrepo` operator, followed by the `-e` (*enable*) or `-d` (*disable*) parameter and the repository alias (the second column in the output above).

>[!example]
>```bash
>zypper modifyrepo -d repo-non-oss
>
>Repository 'repo-non-oss' has been successfully disabled.
>```
>```sh
>zypper modifyrepo -e repo-non-oss
>
>Repository 'repo-non-oss' has been successfully enabled.
>```

Previously we mentioned that zypper has an *auto refresh* capability that can be enabled on a per- repository basis. When enabled, this flag will make zypper run a `refresh` operation (the same as running zypper refresh) before working with the specified *repo*. 

>[!example] This can be controlled with the  `-f` and `-F` parameters of the `modifyrepo` operator:
>```bash
>zypper modifyrepo -F repo-non-oss
>
>Autorefresh has been disabled for repository 'repo-non-oss'.
>```
>
>```sh
>zypper modifyrepo -f repo-non-oss
>
>Autorefresh has been enabled for repository 'repo-non-oss'.
>```


***
# Adding and Removing Repositories
To *add a new software repository* for zypper, use the `addrepo` operator followed by the
repository *URL* and *repository name*.

>[!example]
>```bash
>zypper addrepo http://packman.inode.at/suse/openSUSE_Leap_15.1/ packman
>
>Adding repository 'packman' ........................................[done]
>Repository 'packman' successfully added
>URI : http://packman.inode.at/suse/openSUSE_Leap_15.1/
>Enabled : Yes
>GPG Check : Yes
>Autorefresh : No
>Priority : 99 (default priority)
>Repository priorities are without effect. All enabled repositories share the same priority.
>```

While adding a repository, you *can enable auto-updates* with the `-f` parameter. Added repositories are *enabled by default*, but you can add and *disable a repository* at the same time by using the `-d` parameter.

To *remove a repository*, use the `removerepo` operator, followed by the repository name (Alias). 

>[!example] To *remove the repository* added in the example above, the command would be:
>```bash
>zypper removerepo packman
>
>Removing repository 'packman' ......................................[done]
>Repository 'packman' has been removed.
>```