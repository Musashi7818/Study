---
tags:
  - Partition
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic.vecteezy.com%2Fsystem%2Fresources%2Fpreviews%2F069%2F017%2F492%2Fnon_2x%2Fhome-icon-on-blue-circle-free-png.png&f=1&nofb=1&ipt=d7ab31899129639bc491ce79d41efc23e1b6e6b07128a45eccb1d4aaec6fea32&ipo=images
---
Each user in the system has a home directory to store personal files and preferences, and most of them are located under [/home](IT/Software/Kernel/Linux/File%20System/FHS/home/home.md). Usually the home directory is the same as the username, so the user john would have his directory under `/home/john`.

However there are exceptions. for example the home directory for the root user is `/root` and some system services may have associated users with home directories elsewhere.

There is no rule to determine the size of a partition for the `/home` directory (the home partition). You should take into account the number of users in the system and how it will be used. A user which only does web browsing and word processing will require less space than one who works with video editing, for example.
