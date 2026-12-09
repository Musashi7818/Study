---
tags:
  - FHS
  - /usr
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F8074%2F8074804.png&f=1&nofb=1&ipt=c7803e8c8bcb3ca6cadd4e69395cb6df81bfcc7e2aa67343cf8ece83f79e709e&ipo=images
Description: System Libraries
Content:
  - .so files
  - Kernel modules
  - systemd components
  - package-manager metadata
  - application support files
  - compiler components
  - architecture-specific data
Proprieties:
  - Static
  - Shareable
---

**Essential shared libraries and kernel modules**
***
The `/lib` directory contains those **shared library images needed to boot the system** and **run the commands** in the root filesystem, ie. by *binaries* in `/bin` and `/sbin`.

| File      | Description                                 |
| --------- | ------------------------------------------- |
| libc.so.* | The dynamically-linked C library (optional) |
| ld*       | The execution time linker/loader (optional) |

> [!quote] FHS reference
> The `/lib`directory contains those shared library images needed to boot the system and run commands in the root filesystem, ie. by binaries in `/bin` and `/sbin`.

# /lib`<qual>`:
![[<qual>]]
