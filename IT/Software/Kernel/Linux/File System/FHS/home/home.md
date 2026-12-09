---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic.vecteezy.com%2Fsystem%2Fresources%2Fpreviews%2F024%2F029%2F752%2Foriginal%2Fhouse-icon-clipart-transparent-background-free-png.png&f=1&nofb=1&ipt=15f85cbb4187f1df9864072901bcf1e3b400e0aa6912f4c4a915da4d2b28b37b&ipo=images
Description: The User Homespace
Content:
  - Downloads
  - Documents
  - .files
Proprieties:
  - Unshareable
  - Static
---
**The Users Home space**.
	Here you can add and modify all sort of files related to your User space.
***
The /home is where the user organize his files and some software.

For more advanced user it's common to use this directory to customize software and even how the GUI works. For example the background image.

> [!quote] FHS reference
> The setup will differ from host to host.

Here you can find normal user-space administration files like *Downloads*, *Documents*, *Prints,* etc...

# The .files:
**The most interesting part of this directory are the famous .files.**
***
In here they are used as user-specific software configurations.

For example:
	You have installed the `nvim` ide to write your code, but you want to customize it.
	You can do it by creating a file inside `/home/.config/nvim`



# Home partition:
![[Home Partition]]