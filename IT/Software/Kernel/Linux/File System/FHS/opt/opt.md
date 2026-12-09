---
tags:
  - FHS
Description: Optional directory
Content:
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fimg.freepik.com%2Fpremium-photo%2Fadvanced-software-development_810293-15281.jpg&f=1&nofb=1&ipt=d2812b2d4325e162704903550b66c85a7309e2ce4693eb2f15f956143f13d031&ipo=images
Proprieties:
  - Static
  - Unshareable
---

**Add-on application software packages** 
***
Is basically a open directory where applications *can* place files inside.

It's not mandatory to install anything in here, but, if the vendor want's to place all the files together instead of spread them on the system, it can use this directory.


> [!quote] FHS-Reference
>  Programs to be invoked by users must be located in the directory /opt/`<package>`/bin or under the /opt/`<provider>` hierarchy. If the package includes UNIX manual pages, they must be located in /opt/`<package>`/share/man or under the /opt/`<provider>` hierarchy, and the same substructure as `/share/man` must be used. 

