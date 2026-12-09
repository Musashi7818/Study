---
tags:
  - PartitionTable
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fbr.easeus.com%2Fimages_2019%2Farticle%2Fepm%2Fpie-chart.png&f=1&nofb=1&ipt=e920b5b0fcde838efba9f5976c3c14a8db15445909c13eeb614a4ed4de52da83&ipo=images
---

Short for **GUID Partition Table**, is a [[Partition]]ing scheme that is part of the [[UEFI]] specification; it uses **Globally Unique IDentifiers**([[GUID]]), or [[UUID]]s in the [[Linux]] world, to define partitions and partition types. It is designed to succeed the [[MBR]] partitioning scheme method.

At the start of a [[GUID]] Partition Table disk there is a Protective Master Boot Record ([[PMBR]]) to protect against [[GPT]]-unaware software. This protective [[MBR]] just like an ordinary [[MBR]] has a bootstrap code area which can be used for [[BIOS]]/[[GPT]] booting with boot loaders that support it.

GPT partitioned disks can be used either with computers with traditional PC [[BIOS]] or ones with [[UEFI]] firmware. On machines with [[BIOS]] 