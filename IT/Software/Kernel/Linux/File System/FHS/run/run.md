---
tags:
  - FHS
---

**Run-time variable data.**
***
# Purpose:
This directory contains **system information data** describing the system **since it was booted**. Files under this directory must be cleared (removed or truncated as appropriate) at the beginning of the boot process. 

The purposes of this directory were once served by [[Study/IT/Software/Kernel/Linux/File System/FHS/var/run]]. In general, programs may continue to use [[Study/IT/Software/Kernel/Linux/File System/FHS/var/run]] to fulfill the requirements set out for [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]] for the purposes of backwards compatibility. Programs which have migrated to use [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]] should cease their usage of [[Study/IT/Software/Kernel/Linux/File System/FHS/var/run]], except as noted in the section on [[Study/IT/Software/Kernel/Linux/File System/FHS/var/run]]. 

Programs may have a sub-directory of [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]]; this is encouraged for programs that use more than one run-time file. 
Users may also have a sub-directory of [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]], although care must be taken to appropriately limit access rights to prevent unauthorized use of [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]] itself and other sub-directories

# Requeriments:
Process identifier (*PID*) files, which were originally placed in [[etc]], must be placed in [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]]. The naming convention for PID files is `<program-name>`.pid. For example, the crond PID file is named */run/ crond.pid*. 

The internal format of PID files remains unchanged. The file must consist of the process identifier in ASCII-encoded decimal, followed by a newline character. For example, if crond was process number 25, */run/crond.pid* would contain three characters: two, five, and newline. 

Programs that read PID files should be somewhat flexible in what they accept; i.e., they should ignore extra *white space*, *leading zeroes*, *absence of the trailing newline* or *additional lines* in the PID file. Programs that create PID files should use the simple specification located in the above paragraph. 

System programs that maintain transient UNIX-domain sockets must place them in this directory or an appropriate subdirectory as outlined above.

This directory contains run-time variable data used by running processes, such as process identifier files (*.pid*). Programs that need more than one run-time file may create sub-directories here. This location must be cleared during system boot-up. The purpose of this directory was once served by [[Study/IT/Software/Kernel/Linux/File System/FHS/var/run]], and on some systems [[Study/IT/Software/Kernel/Linux/File System/FHS/var/run]] may be a *symbolic link to* [[Study/IT/Software/Kernel/Linux/File System/FHS/run/run]].