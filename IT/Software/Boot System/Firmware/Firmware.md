---
tags:
  - BootProcess
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fucarecdn.com%2Ff646108b-faed-43a7-9ef7-b477940d9551%2F-%2Fformat%2Fauto%2F-%2Fpreview%2F3000x3000%2F-%2Fquality%2Flighter%2Falgolaser_firmware_icon.webp&f=1&nofb=1&ipt=5aabd8b8083449d1b3eece73e6477970ca883c8f1f9cbcf1a0efe71ca0642982&ipo=images
Content:
  - BIOS
  - UEFI
Description:
---
***
# Introduction
When we turn a machine on, the first thing to run is the Firmware (Ex: BIOS, UEFI...), which is the lowest-level software that provides the _first layer of logic_ between raw hardware and higher-level software.

> [!abstract]
>  A Firmware is the ==lowest-level== [[Software]] that provides the first layer of logic between  [[Hardware]] and ==higher-level== Software. 

> [!quote] LPIC1-Refernece
>[Until the mid 2000s, the configuration utility was implemented in the BIOS, the standard for firmware containing the basic configuration routines found in x86 motherboards.](https://learning.lpi.org/en/learning-materials/101-500/101/101.1/101.1_01/#:~:text=Until,purpose)
>[From the end of the first decade of the 2000s, machines based on the x86 architecture started to replace the BIOS with a new implementation called UEFI, which has more sophisticated features for identification, testing, configuration and firmware upgrades. Despite the change, it is not uncommon to still call the configuration utility BIOS, as both implementations fulfill the same basic purpose.](https://learning.lpi.org/en/learning-materials/101-500/101/101.1/101.1_01/#:~:text=Until,purpose)

To access the utility, it's necessary to press a specific key (that's determinate by the computers vendor) when the machine is turned on, before the boot loader start operating.

>[!example] Here are some example of screens for each firmware:
>The first one is the `UEFI`, the second one is the `BIOS`:  <div style="display: flex; flex-direction:row; gap: 10px; width: 320px" > <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTSdItS4zdNx1xjKsPQwFDmzgtJ9AJckOS4ZgUgIRz9o29ix7yOFvz9nwM&s=10" style="border: 2px solid black; border-radius:10px"> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTAywGrIpGxaGaO3hvSHmiRyRu2Q469TKEaqTj4fn4-yw&s=10" style="border: 2px solid black; border-radius:10px;"> </div>
# History
- Ascher Opler used the term firmware in a 1967 _[Datamation](https://en.wikipedia.org/wiki/Datamation "Datamation")_ article, as an intermediary term between [[Hardware]] and [[Software]].
- As computers began to increase in complexity, it became clear that various programs needed to first be initiated and run to provide a consistent environment necessary for running more complex programs at the user's discretion.
# What it does
This is an ordinate explanation about what firmware does.
***
1. When the PC is energized and the firmware starts, the very first thing that it does is initialize [[RAM]] and [[CPU]].
2. So than, the firmware do what's called [[POST]] (power-on self-test), process that look for [[Hardware]] failures.
3. Than firmware provides **primitive services**, like read a [[Disk]] sector, send text to screen,  read [[Keyboard]] input,  enumerate [[USB]] / [[PCI]] devices.
4. And Finally it call's the next run step, for [[BIOS]] it's the [[Maste Boot Record]], but for [[UEFI]] it's the [[bootloader]].
# Desktop firmware
![[Firmware.base]]