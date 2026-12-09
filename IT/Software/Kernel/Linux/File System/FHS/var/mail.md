---
tags:
  - /var
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic.vecteezy.com%2Fsystem%2Fresources%2Fthumbnails%2F022%2F613%2F021%2Fsmall_2x%2Fgoogle-mail-gmail-icon-logo-symbol-free-png.png&f=1&nofb=1&ipt=04ace1dcff97a09d58b16ac4d1913e85b32d98661d16688442cf17fa38f50e86&ipo=images
Content:
Proprieties:
Description:
---

**User mailbox files**
***
# Purpose:
The mail spool must be accessible through /var/mail and the mail spool files must take the form `<username>`. 

User mailbox files in this location must be stored in the standard UNIX mailbox format.


> [!NOTE] Rationale
> The logical location for this directory was changed from /var/spool/mail in order to bring FHS in-line with nearly every UNIX distribution. This change is important for inter-operability since a single /var/mail is often shared between multiple hosts and multiple UNIX distribution (despite NFS locking issues).
It is important to note that there is no requirement to physically move the mail spool to this location. However, programs and header files must be changed to use /var/mail.
