---
tags:
  - /usr
Description: Binaries run by other programs
Content:
Proprieties:
ImgUrl:
---

**Binaries run by other programs**
***
## Purpose:
[[libexec]] includes internal binaries that are not intended to be executed directly by users or shell scripts. Applications may use a single sub-directory under [[libexec]].

Applications which use [[libexec]] in this way must not also use `/usr/lib` to store internal binaries, though they may use `/usr/lib` for the other purposes documented here.

>[!Note] Rationale:
Some previous versions of this document did not support [[libexec]], despite it being standard practice in a number of environments.  To accommodate this restriction, it became common practice to use `/usr/lib` instead. Either practice is now acceptable, but each application must choose one way or the other to organize itself.
