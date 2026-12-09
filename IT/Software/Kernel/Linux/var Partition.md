---
tags:
  - Partition
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn1.iconfinder.com%2Fdata%2Ficons%2Fheroicons-ui%2F24%2Fvariable-1024.png&f=1&nofb=1&ipt=ce337f61e0fe17ebea1f4cb549ff490a30861c11d1dc93120d51b39c7292c84b&ipo=images
---
This directory contains “variable data”, or files and directories the system must be able to write to during operation. This includes system logs (in /var/log), temporary files (/var/tmp) and cached application data (in /var/cache). /var/www/html is also the default directory for the data files for the Apache Web Server and /var/lib/mysql is the default location for database files for the MySQL server. However, both of these can be changed.

One good reason for putting /var in a separate partition is stability. Many applications and processes write to /var and subdirectories, like /var/log or /var/tmp. A misbehaved process may write data until there is no free space left on the filesystem.

If /var is under / this may trigger a kernel panic and filesystem corruption, causing a situation that is difficult to recover from. But if /var is kept under a separate partition, the root filesystem will be unaffected.

Like in /home there is no universal rule to determine the size of a partition for /var, as it will vary with how the system is used. On a home system, it may take only a few gigabytes. But on a database or web server much more space may be needed. In such scenarios, it may be wise to put /var on a partition on a different disk than the root partition adding an extra layer of protection against physical disk failure.