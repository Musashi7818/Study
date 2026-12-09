---
tags:
  - /usr
Description: Architecture-independent data
Content:
  - Fonts
  - Icons
  - Manuals
  - Colors
  - Word Lists
Proprieties:
  - Shareable
  - Static
  - ReadOnly
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse3.mm.bing.net%2Fth%2Fid%2FOIP.MUFA24fEaAjKgMttSU1QRAHaH5%3Fr%3D0%26pid%3DApi&f=1&ipt=e129b4270baa98e4af2e1c0ddfe4ad91f52601e3bd1ed3ad2328934423bd55bd&ipo=images
---
Here you'll find read only files that built your system.


> [!quote] FHS-Reference
> Any program or package which contains or requires data that doesn't need to be modified should store that data in /usr/share (or /usr/local/share, if installed locally). It is recommended that a subdirectory be used in /usr/share for this purpose. Applications using a single file may use /usr/ share/misc.

> [!examples] 
> ```
> fonts
> manuals
> icons
> colors
> word list
> ...
> ```

# Subdirectories
![[share.base]]