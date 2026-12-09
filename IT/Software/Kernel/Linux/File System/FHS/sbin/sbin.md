---
tags:
  - FHS
  - /usr
Description: System Commands
Content:
  - System Binaries
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.commandinline.com%2Fwp-content%2Fuploads%2F2024%2F10%2Fcommandline-new2-circ.png&f=1&nofb=1&ipt=e33e730d9c7b73efb3225c980b5f678dba3af0b26f0bbd4804e9c39e7a6e1545&ipo=images
Proprieties:
  - Static
  - Shareable
---

**System binaries**
***
Similar to `/bin`, this directory have binaries necessary to the system to work properly, however, this one have specifically the ones used by the system.

Ex:

| Command  |                         Description                         |
| :------: | :---------------------------------------------------------: |
| shutdown |              command to bring the system down.              |
|   halt   |           Command to stop the system (opitional)            |
| ifconfig |           Configure network interface (opitional)           |
|   init   |                 Initial process (opitional)                 |
|   mkfs   |          Command to build a filesystem (opitional)          |
|  mkfs.*  |     Command to build a specific filesystem (opitional)      |
|  mkswap  |          Command to set up a swap area (opitional)          |
|  reboot  |          Command to reboot the system (opitional)           |
|  route   |            IP routing table utility (opitional)             |
|  swapon  |           Enable paging and swapping (opitional)            |
| swapoff  |           Disable paging and swapping (opitional)           |
|  update  | Deamon to periodically flush filesystem buffers (opitional) |

This one also have a symbolic link inside the root directory that points to `/usr/sbin`.


> [!faq] 
> Originally, `/sbin` binaries were kept in `/etc`
