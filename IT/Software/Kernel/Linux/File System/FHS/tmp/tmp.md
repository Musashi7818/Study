---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic.vecteezy.com%2Fsystem%2Fresources%2Fpreviews%2F045%2F828%2F062%2Foriginal%2Fhourglass-symbolism-capturing-the-essence-of-time-free-png.png&f=1&nofb=1&ipt=7a087b0732c8fc63a8f98304d3d26e274d148b02e92acff8b46758df27ae6d6e&ipo=images
Description:
Content:
Proprieties:
---

**Temporary files.**
***
# Purpose:
The `/tmp` directory must be made available for programs that require temporary files. 

Programs must not assume that any files or directories in `/tmp` are preserved between invocations of the program.

## Rationale:
[[IEEE]] standard POSIX.1-2008 lists requirements similar to the above section.

Although data stored in `/tmp` may be deleted in a site-specific manner, it is recommended that files and directories located in `/tmp` be deleted whenever the system is booted.

FHS added this recommendation on the basis of historical precedent and common practice, but did not make it a requirement because system administration is not within the scope of this standard.

The operating system and many programs use this directory to store temporary files.
This directory is generally cleared upon system boot and may be deleted at other times without any warning.

Temporary files are files used by programs to store data that are only needed for a short time.
This can be the data of running processes, crash logs, scratch files from an auto save,  intermediary files used during a file conversion, cache files and such.

Version 3.0 of the Filesystem Hierarchy Standard (FHS) defines standard locations for temporary files on Linux systems. Each location has a different purpose and behavior, and it is recommended that developers follow the conventions set by the FHS when writing temporary data to disk.

According to the FHS, programs should not assume that files written here will be preserved
between invocations of a program. The recommendation is that this directory be cleared (all
files erased) during system boot-up, although this is not mandatory.
