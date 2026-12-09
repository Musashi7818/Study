---
tags:
  - HDLayout
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmiro.medium.com%2Fv2%2Fresize%3Afit%3A1358%2F1*hMxr1-B34UcE9TQvoZlMoA.png&f=1&nofb=1&ipt=42de64c0781e06997269cc47f6b67b7bab531496ffe662afa88093990a8881bd&ipo=images
Content:
  - FHS
  - ext
  - xfs
  - File Permissions
Description: Describes the way the information is actually stored on the Disk
---

The filesystem *describes the way the information is actually stored* on the [Disk](Disk).
***

# Introduction:

The information inside the filesystem includes how the directories are organized, what is the relationship between them, where is the data for each file, etc.


> [!quote] LPIC1-Reference
> Before a filesystem can be accessed on Linux it needs to be mounted.
> This means attaching the filesystem to a specific point in your system's directory tree, called a mount point.


# Filesystem Hierarchy
![[Linux File System Hierarchy]]

# File System Types:
A filesystem controls how the data is stored and accessed on the [[Disk]]. [[Linux]] supports many filesystems, some native, like [[FAT]]  from [[MS-DOS]], [[NTFS]] from [[Windows NT]], [[HFS]] and [[HFS+]] from [[macOS]], etc.

The standard tool used to create a filesystem on [[Linux]] is `mkfs`, which comes in "flavors" according to the filesystem it needs to work with.
![[File System Types.base]]
# File Permissions

## Symbolic Mode:
[This mode offers fine grained control, allowing you to add or revoke a single permission without modifying others on the set](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=offers%20fine%20grained%20control%2C%20allowing%20you%20to%20add%20or%20revoke%20a%20single%20permission%20without%20modifying%20others%20on%20the%20set%2E)

---

### rwx:
Read Write Execute

```bash
drwxr-xr-x  3 musashi musashi   4096 Nov  5 19:38  AppImages
```
### Target:
[When describing which permissions to change in symbolic mode the first character(s) indicate(s) whose permissions you will alter:]([https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=When%20describing%20which%20permissions%20to%20change%20in%20symbolic%20mode%20the%20first%20character%28s%29%20indicate%28s%29%20whose%20permissions%20you%20will%20alter%3A](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=When,a%29%2E))
#### u: 
user 
#### g: 
group
#### o: 
owner
#### a:
all


## Octal Mode:

700
owner group others

4: Read
2: Write
1: Execute
0: No permission