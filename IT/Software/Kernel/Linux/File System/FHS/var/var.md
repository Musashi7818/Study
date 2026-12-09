---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmedia.licdn.com%2Fdms%2Fimage%2Fv2%2FC4D12AQGzWRzF-K2OQA%2Farticle-cover_image-shrink_720_1280%2Farticle-cover_image-shrink_720_1280%2F0%2F1520105982561%3Fe%3D2147483647%26v%3Dbeta%26t%3D7OIeR3FA8c3HLuAkx2p7gYXtn2q1I4KwLX_Rylk4YvY&f=1&nofb=1&ipt=dc915bbbfd54b476135f55f8ba25a46e29bed42b7f0889b661d7c00bcfe9c5b3&ipo=images
Proprieties:
  - Variable
Content:
  - logs
  - cache
  - crash
  - mail
  - run
  - tmp
Description: Variable data about the system.
---

  **This directory contains "variable data", or files and directories the system must be able to write to during operation.** 
***


> [!quote] FHS-Reference
>  /var contains variable data files. This includes spool directories and files, administrative logging data, and transient and temporary files.

On good reason for putting [[var]] in a separate partition is stability. Many applications and process write to [[var]] and subdirectories, like [[var]][[log]] or [[var]]`/tmp`. A misbehaved process may write data until there is no free space left on the filesystem.

If [[var]] is under / this may trigger a kernel panic and filesystem corruption, causing a situation that is difficult to recover from. But if [[var]] is kept under a separate partition, the root filesystem will be unaffected.

Like in [[Main/Home]] there is no universal rule to determine the size of a partition for [[var]], as it will vary with how the system is used. On a home system, it may take only a few gigabytes. But on a database or web server, much more space may be needed. In such scenarios, it may be wise to put [[var]] on a partition on a different disk than the root partition, adding an extra layer of protection against physical disk failure.

Variable data written during system operation, including print queue, log data, mailboxes,
temporary files, browser cache, etc.

# Sub directories: 
![[var.base]]
