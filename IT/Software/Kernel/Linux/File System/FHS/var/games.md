---
tags:
  - /var
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.pixabay.com%2Fphoto%2F2016%2F01%2F30%2F21%2F20%2Fold-chair-1170614_1280.jpg&f=1&nofb=1&ipt=88b2ed144dba2ad2edef7cc10302bde3bb8799b401e18c49a5679700ee502c48&ipo=images
Description: A historical place where games could place it's games variable data on the past.
Proprieties:
  - Variable
  - Unshareable
Content:
  - Actually empty
---

**Variable game data**
***
# Purpose:
Any variable data relating to games in /usr should be placed here. /var/games should hold the variable data previously found in /usr; static data, such as help text, level descriptions, and so on, must remain elsewhere, such as /usr/share/games.


> [!NOTE] Rationale
> /var/games has been given a hierarchy of its own, rather than leaving it underneath /var/ lib as in release 1.2 of this standard. The separation allows local control of backup strategies, permissions, and disk usage, as well as allowing inter-host sharing and reducing clutter in /var/ lib. Additionally, /var/games is the path traditionally used by BSD.
