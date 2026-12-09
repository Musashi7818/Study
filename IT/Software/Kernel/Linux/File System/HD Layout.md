---
tags:
  - LinuxArchtecture
ImgUrl: https://images.openai.com/static-rsc-4/ZOBj3eyry4ZV9oA4a9vnCrqzqIjPV8lZV1dSAc4p-Nu9u3k6yp80JEqr6V5Tf8k2nKvC-zpecqdm99GJq7GrJ7VZVw9wDi97jBxwUFH0AgQJw70H174os5_58I0ZwbPrammoQ2VAnZgS1RY-ZDXqaoKBBGGxHTIsh2ApfMJwoMQYGcM_rtehP8YB0IdWtISU?purpose=fullsize
Content:
  - Disk
  - Partitions
  - Volumes
  - Mounting Points
  - Filesystems
  - Shared Libraries
Description: Layout of Linux storage
---
On [[Linux]] there are some directories that you should consider keeping on separate partitions.

There are many reasons for this: for example, by keeping ==bootloader-related files== (stored on [[boot]]) on a boot partition, you ensure your system will still be able to boot in case of crash on the root [[Filesystem]].
***

Keeping user's personal directories (under `/home`) on a separate partition makes it easier to reinstall the system without the risk of accidentally touching user data. Keeping data related to a web or database server (usually under `/var`) on a separate partition (of even a separate disk) makes system administration easier should you need to add more disk space those use cases.

There may even be performance reasons to keep certain directories on separate partitions. You may want to keep the root filesystem (`/`) on a speedy SSD unit, and bigger directories like `/home` and `/var` on slower hard disks which offer much more space for a fraction of the cost.
![[HD Layout.base]]

