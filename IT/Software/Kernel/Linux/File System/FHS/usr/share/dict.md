---
tags:
  - /share
---

**Word list**
***
# Purpose:
this directory is the home for word lists on the system: Traditionally this directory contains only the English words file, which is used by **look(1)** and various spelling programs. words may use either American or British spelling.
>[!Note] Rationale:
>The reason that only word lists are located here is that they are only files common to all spell checkers. 

# Specific Options:
The following files, or symbolic links to files, must be in /usr/share/dict, if the corresponding subsystem is installed:

| File  | Description                     |
| ----- | ------------------------------- |
| words | List of English wods (optional) |
Sites that require both American and British spelling may link words to ~/usr/share/dict/american-english or ~/usr/share/dict/britith-english.

Word lists for other languages may be added using the English name for that language, e.g., /usr/share/dict/french, /usr/share/dict/danish, etc. These should, if possible, use a character set based on Unicode, with the UTF-8 character set being the preferred option.
