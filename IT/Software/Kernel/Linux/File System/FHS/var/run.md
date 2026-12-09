**Run-time variable data**
***
# Purpose:
This directory was once intended for system information data describing the system since it was booted. These functions have been moved to /run; this directory exists to ensure compatibility with systems and software using an older version of this specification.

# Requirements:
In general, the requirements for /run shall also apply to /var/run. It is valid to implement /var/run as a symlink to /run.

The utmp file, which stores information about who is currently using the system, is located in this directory.

Programs should not access both /var/run and /run directly, except to access /var/run/utmp. 