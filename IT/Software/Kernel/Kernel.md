---
tags:
  - Security
  - BootProcess
  - LinuxArchtecture
  - Study
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.slidesharecdn.com%2Fss_thumbnails%2Fosfinalpp-161216045406-thumbnail.jpg%3Fwidth%3D640%26height%3D640%26fit%3Dbounds&f=1&nofb=1&ipt=29286761413681ade3acb9ddc5fb737930c4e82b7a7e7ced43d1c32e47dff2fe&ipo=images
Content:
  - Kernel Ring Buffer
Description: The heart of the operating system.
---
**The heart of the Operating System.**

>[!quote] Hack The Box Reference
>[The core of the Linux operating system whose function is to virtualize and control common computer hardware](https://academy.hackthebox.com/module/18/section/94#:~:text=The%20core%20of%20the%20Linux%20operating%20system%20whose%20function%20is%20to%20virtualize%20and%20control%20common%20computer%20hardware%20resources%20like%20CPU%2C%20allocated%20memory%2C%20accessed%20data%2C%20and%20others%2E)

***
# Introduction:
The program that owns the hardware.

For real, Linux is just the kernel, everything else comes from other projects.

The kernel controls the process run of the system.

The kernel hands out memory, taking sure the system is secure.

The kernel talks directly to the hardware by using the drivers.

But the kernel has no user communication system, so we need to use a [[Shell]] to do it.