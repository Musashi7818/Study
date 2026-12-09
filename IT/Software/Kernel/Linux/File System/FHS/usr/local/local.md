---
tags:
  - /usr
Description: A directory for local run software
Content:
  - Binaries
  - etc
  - games
  - /include
  - /lib
  - package-manager metadata
  - /sbin
  - /share
  - /src
Proprieties:
  - Static
  - Shareable
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F8740%2F8740974.png&f=1&nofb=1&ipt=7cf362cbbdf4fe2d9745a95c51d5300941d9b10c3b23d911d404fd65e746149c&ipo=images
---

**Local hierarchy**
***
This folder is where you can place the files of software you want to run locally.
# Purpose:
The [[local]] hierarchy is for use by the system administrator when **installing software locally**.

> [!quote] FHS Reference
>  It needs to be safe from being overwritten when the system software is updated. It may be used for programs and data that are shareable amongst a group of hosts, but not found in File `/usr`. Locally installed software must be placed within [[local]] rather than `/usr` unless it is being installed to replace or upgrade software in `/usr`.
# Requirements:
The following directories, or symbolic links to directories, must be in [[local]].

| Directory | Description                                            |
| --------- | ------------------------------------------------------ |
| bin       | Local binaries                                         |
| etc       | Host-specific system configuration  for local binaries |
| games     | Local game binaries                                    |
| include   | Local C header files                                   |
| lib       | Local libraries                                        |
| man       | Local online manuals                                   |
| sbin      | Local system binaries                                  |
| share     | Local architecture-independent hierarchy               |
| src       | Local source code                                      |
No other directories, except those listed bellow, may be in [[local]] after first installing a FHS-compliant system.

# Specific options:
If directories [[lib<qual>]] or [[usr/lib<qual>]] exist, the equivalent directories must also exist in [[local|usr/local]].

*/usr/local/etc* may be a symbolic link to */etc/local*.


> [!Note] Rationale:
The consistency of /usr/local/etc is beneficial to installers, and is already used in other systems. As all of /usr/local needs to be backed up to reproduce a system, it introduces no additional maintenance overhead, but a symlink to /etc/local is suitable if systems want all their configuration under one hierarchy. Note that /usr/etc is still not allowed: programs in /usr should place configuration files in /etc.


If the directory `/usr/share/color` exists as specified in this document, then the directory `/usr/local/share/color` must also exist, governed by the same rules as `/usr/share/color`.

>[!Note:] Rationale:
> This usage allows the sysadmin a place to install color profiles manually when necessary.

# /usr/local/share:
![[Study/IT/Software/Kernel/Linux/File System/FHS/usr/local/share]]

