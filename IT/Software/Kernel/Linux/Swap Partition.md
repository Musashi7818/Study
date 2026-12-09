---
tags:
  - Partition
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.browsercam.com%2Fimg%2Fcom.allakore.swapper-logo.png&f=1&nofb=1&ipt=8b18be7f78def8425060a797885d646d79f298504e0dba2bf1c9d010dcfe68f0&ipo=images
---

The swap partition is used to swap memory pages from [[RAM]] disk needed. This partition needs to be of a specific type, and set-up with a proper utility called mkswap before it can be used.

The swap partition cannot be mounted like the others, meaning that you cannot access it like a normal directory and peek at its contents.

A system can have multiple swap partitions (though this is uncommon) and [[Linux]] also supports the use of swap files instead of partitions, which can be useful to quickly increase swap space when needed.

The size of the swap partition is a contentious issue. The old rule from the early days of [[Linux]] ("twice the amount of [[RAM]]") many not apply anymore depending on how the system is being used and the amount of physical [[RAM]] installed.

On the documentation for [[RedHat]] Enterprise [[Linux]] 7, [[RedHat]] recommends the following:

| Amout of [[RAM]]     | Recommended Swap Size          | Recommended Swap Size with Hibernation |
| -------------------- | ------------------------------ | -------------------------------------- |
| < 2 GB of [[RAM]]    | 2x the amount of [[RAM]]       | 3x the amount of [[RAM]]               |
| 2 - 8 GB of [[RAM]]  | Equal to the amount of [[RAM]] | 2x the amount of [[RAM]]               |
| 8 - 64 GB of [[RAM]] | At least 4 GB                  | 1.5x the amount of [[RAM]]             |
| > 64 GB of [[RAM]]   | At least 4GB                   | Not recommended                        |
Of course the amount of swap can be workload dependent. If the machine is running a critical service, such as a database, web or SAP server, it is wise to check the documentation for these services (or your software vendor) for a recommendation.