---
tags:
  - /var
---

**Application spool data**
***
# Purpose:
/var/spool contains data which is awaiting some kind of later processing. Data in /var/spool
represents work to be done in the future (by a program, user, or administrator); often data is deleted after it has been processed.

# Specific Options:
The following directories, or symbolic links to directories, must be in /var/spool, if the corresponding subsystem is installed:


| Directory | Description                        |
| --------- | ---------------------------------- |
| lpd       | Printer spool directory (optional) |
| mqueue    | Outgoing mail queue (optional)     |
| news      | News spool directory (optional)    |
| rwho      | Rwhod files (optional)             |
| uucp      | Spool directory for UUCP (optional |
# /var/spool/lpd:
![[lpd]]

# /var/spool/rhwo:
![[rwho]]