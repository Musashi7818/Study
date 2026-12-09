---
tags:
  - PackageManager
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Flinuxmint.hu%2Fsites%2Fdefault%2Ffiles%2Fkepek%2Ffedora_logo.png&f=1&nofb=1&ipt=dc8d50ab82827b312d255c93d0623ec91b73607088ab56779a99c2f2bb361efc&ipo=images
---

***
# Introduction:
dnf is the **package management tool** used on [[Fedora]], and is a *fork* of [[yum]]. As such, many of the *commands* and parameters are *similar*. This section will give you just a quick overview of dnf.


> [!example] Some examples of commands are:
> **Searching for packages:**
>- `dnf search PATTERN`, where *PATTERN* is *what you are searching* for. For example, 
>- `dnf search unzip` will show all packages that *contain the word unzip* in the *name* or *description*.
>
>**Getting information about a package:**
>- `dnf info PACKAGENAME`
>
>**Installing packages:**
>- `dnf install PACKAGENAME`, where *PACKAGENAME* is the name of the package you wish to install. You can find the name by performing a search.
>
>**Removing packages:**
>- `dnf remove PACKAGENAME`
>
>**Upgrading packages:**
>- `dnf upgrade PACKAGENAME` to *update only one package*. Omit the package name to upgrade all the packages in the system. 
>
>**Finding out which package provides a specific file:**
>- `dnf provides FILENAME`
>
>**Getting a list of all the packages installed in the system:**
>- `dnf list --installed`
>
>**Listing the contents of a package:**
>-  `dnf repoquery -l PACKAGENAME`

>[!note:]
>dnf has a built-in help system, which shows more information (such as extra parameters) for each command. To use it, type dnf help followed by the command, like dnf help install.

# Managing Software Repositories:
Just as with yum and [[zypper]], [[dnf]] works with software repositories (*repos*). 

Each distro has a list of default repositories, and administrators can add or remove *repos* as needed.

To get a list of all available repositories, use `dnf repolist`. 

To list only enabled repositories, add the `--enabled` option, and to list only disabled repositories, add the `--disabled` option.


> [!example]
>  ```bash
> dnf repolist
>
>Last metadata expiration check: 0:20:09 ago on Sat 21 Sep 2019 02:39:43 PM -03.
>repo id repo name status
>*fedora Fedora 30 - x86_64 56,582
>*fedora-modular Fedora Modular 30 - x86_64 135
>*updates Fedora 30 - x86_64 - Updates 12,774
>*updates-modular Fedora Modular 30 - x86_64 - Updates 145
>```

To add a repository, use `dnf config-manager --add_repo URL`, where *URL* is the full URL to
the repository. 

To enable a repository, use `dnf config-manager --set-enabled REPO_ID`.

Likewise, to disable a repository use `dnf config-manager --set-disabled REPO_ID`.

In both cases *REPO_ID* is the unique ID for the repository, which you can get using `dnf repolist`.

Added repositories are enabled by default.

Repositories are stored in *.repo* files in the directory [[etc]]/*yum.repos.d*/, with exactly the same syntax used for yum.

