---
tags:
  - /var
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F8576%2F8576044.png&f=1&nofb=1&ipt=bd42847ae14e64fd3f6aae73dea4957c9f81e559060344e967070d6cf4e32695&ipo=images
Description: System Logs
Content:
  - messages
  - syslog
  - auth.log
  - boot.log
  - dmseg
  - httpd
  - <package_manager>
  - faillog
Proprieties:
  - Variable
  - Unshareable
---

**Log files and directories**
***
This directory contains files and directories about system logs.
This is one of the most useful directories when troubleshooting.


> [!quote] FHS-Reference 
> This directory contains miscellaneous log files. Most logs must be written to this directory or an appropriate subdirectory

# Purpose:
This directory contains miscellaneous log files. Most logs must be written to this directory or an appropriate subdirectory.

# Specific Options:
The following files, or symbolic links to files, must be in /var/log, if the corresponding subsystem
is installed:

| File     | Description                       |
| -------- | --------------------------------- |
| lastlog  | record of last login of each user |
| messages | system messages from *syslogd*    |
| wtmp     | record of all logins and logouts  |
# Messages:
Errors, initialization, locking ups, generic events.

On arch linux most of it's content is stored inside journal.

# journal:
Records events and messages from services, the kernel and other programs.

The command `journalctl` get information about the system from here.


> [!quote] LPIC1-Reference
> `/var/log/journal/` is the default location for systemd log messages. 
> As systemd’s log messages are not stored in raw text, command `journalctl` is required to read them.

# syslog:
Real live system, service (daemons) errors.

# auth.log:
Authentications, logins, logouts, failed attempts.

# boot.log:
Process boot messages, kernel initialization, drivers and services.

# dmesg:
Kernel messages, hardware detection, modulus, driver errors, hardware issues.

# httpd:
Web Apache server logs, access, errors, requests, http attacks investigation.

# <package_manager>:
Package Manager & packages.

# faillog:
Login fail attempts.