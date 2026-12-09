---
tags:
  - Firmware
ImgUrl: https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTAywGrIpGxaGaO3hvSHmiRyRu2Q469TKEaqTj4fn4-yw&s=10
Content:
  - Boot process
---
Short for **Basic Input/Output System** is the oldest [[Firmware]] version.
***
This is a program stored in a ==nonvolatile memory chip== attached to the [[motherboard]], [executed every time the computer is powered on. ](https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=The%20BIOS%2C%20short%20for%20Basic%20Input%2FOutput%20System%2C%20is%20a%20program%20stored%20in%20a%20non%2Dvolatile%20memory%20chip%20attached%20to%20the%20motherboard%2C%20executed%20every%20time%20the%20computer%20is%20powered%20on%2E) The [[BIOS]] assumes that the first 440 bytes in the first [[storage device]] — following the order defined in the [[BIOS]] configuration utility — are the first stage of the [[bootloader]] (also called _bootstrap_).

It's stored inside a NV memory chip.

***
# Boot process:

>[!example] There are some steps to boot a system with [[BIOS]]
>1. The [[POST]] (_power-on self-test_) process is executed to identify simple [[hardware]] failures as soon as the machine is powered on.
>    
>2. The [[BIOS]] activates the basic components to load the system, like video output, keyboard and storage media.
>    
>3. The [[BIOS]] loads the first stage of the [[bootloader]] from the [[MBR]] (the first 440 bytes of the first device, as defined in the [[BIOS]] configuration utility).
>    
>4. The first stage of the [[bootloader]] calls the second stage of the [[bootloader]], responsible for presenting boot options and loading the [[Kernel]].
