---
tags:
  - FHS
  - /usr
Description: Simple user command Directory
Proprieties:
  - Shareable
  - Static
Content:
  - Binaries
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.terminaltrove.com%2Fm%2Fd9a13035-e750-46a3-8b85-1b562ffd429a.png&f=1&nofb=1&ipt=647d939648a197b83803b26eecc0aee247376350a6b2c4f144e89f4ff59ab749&ipo=images
---
**The common user binaries Directory**.
	Here you find the commands used on the terminal as img files.

---


> [!tip] 
> This is a symbolic link to [/usr](Study/IT/Software/Kernel/Linux/File%20System/FHS/media/usr/usr.md)/bin.
> Most commands inside here need a file inside [/lib](Study/IT/Software/Kernel/Linux/File%20System/FHS/lib/lib.md) to work properly.

> [!quote] FHS reference
> Contains commands that may be used by both the system administrator and by user, but which are required when no other filesystems are mounted.

| Command |                       Descripton                       |
|:-------:|:------------------------------------------------------:|
|  perl   | The Pratical Extraction and Report Language (optional) |
| python  |       The Python interpreted language (optional)       |
|  tclsh  |   simple shell containing Tcl interpreter (optional)   |
|  wish   |        Simple Tcl/Tk windowing shell (optional)        |
| expect  |       Program for interactive dialog (optional)        |
>[!Note:] Rationale:
In many executable scripts, the interpreter to be invoked to execute the script is specified using `#!path_to_interpreter` on the first line of a script. To make such scripts portable among different systems, it is advantageous to standardize the interpreter locations. The shell interpreter is already fixed in /bin by this specification, but interpreters for Perl, Python, Tcl and expect may be installed in various places. The locations specified here may be implemented as symbolic links to the physical location of the interpreters.


On the root file there is a symbolic link to `/usr/bin`, the place where it really lives.

