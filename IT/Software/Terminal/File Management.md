---
tags:
  - Terminal
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F3273%2F3273070.png&f=1&nofb=1&ipt=43cd931258e944b3afc1c5d8fc8ddda962029228dbeebd70a5544c7c4d3de115&ipo=images
---
# Introduction:

> [!abstract]
># [[#touch|Create files:]]
># [[#rm|Remove files:]]
># [[#mkdir|Create Directories:]]
># [[#rmdir|Remove Directories:]]
># [[#mv|Move files:]]
># [[#cp|Copy files:]]

***
# touch:
The touch command is the easiest way to create new, empty files. You can also use it to change the *timestamps* (i.e., modification time) of existing files and directories.
***
This command is a standard utility on [[Unix]]-like operating systems

## Syntax:
>[!example] The syntax for using touch is:
>```bash
>$ touch <dercription> <directory>/<file_name>.<file_type>
>```
>Touch can create any number of files simultaneously:
>```bash
>$ touch <file1> <file2> <file3>...
>```

## Options:
> [!abstract]
># [[#-a|Change access time:]]
># [[#-c| Don't create any file:]]
># [[#-d|String instead of time:]]
># [[#-f|Other file time:]]
># [[#-t|Other time display:]]
># [[#-m|Change only modification time:]]

***
### -a:
Change only the access time

> [!example]
> ```sh
>touch -a IT/Software/Terminal/File\ Management.md
>ls -l IT/Software/Terminal/File\ Management.md
>```

***
### -c:
**--no-create**, do not create any files

> [!example]
> ```sh
>touch -c Example.md
> ```

***
### -d:
**--date=STRING**, parse STRING and use it instead of current time.

Must be a valid time format.

> [!example]
> ```sh
>touch -d "Nov 11" IT/Software/Terminal/File\ Managements.md
>ls -l IT/Software/Terminal/File\ Managements.md
>```

***
### -f:
**--reference=FILE**, use this file's times instead of current time

> [!example]
>```sh
>touch -f  IT/Software/Terminal/Terminal.md IT/Software/Terminal/File\ Managements.md
>ls -l IT/Software/Terminal/File\ Managements.md
>```

***
### -t:
**STAMP**, use `[CC][YY][MM][DD][hh][mm][.ss]` instead of current time

> [!example]
> ```sh
> touch -t  IT/Software/Terminal/File\ Managements.md
>```

***
### -m:
change only the modification time.

> [!example]
> ```sh
> touch -m IT/Software/Terminal/File\ Managements.md
> ```

***
# rm:
Short for **ReMove**, this one remove only files.
***
`rm` is used to delete files. Think of it as an abbreviated form of the word "*remove*". Note that the action of removing a file is usually reversible thus this command should be used with caution

## Syntax:
```sh
rm <OPTION> <FILE>
```

> [!example]
>  ```bash
>$ rm original_file1.txt
>```

***
## Options:
> [!abstract]
># [[#-i|Ask before:]] 
># [[#-rf|Force and recursively:]]
># [[#rm##-d|Remove a directory:]]

***
### -i:
Ask before remove.
>[!example]
>```bash
>$ rm -i file2.txt
>```

***
### -rf:
**Force** and **recursively**:
>[!example]
>```bash
>$ rm -rf temp_dir
>```

***
### -d:
**Directory**

> [!example]
>  ```bash
$ rm -d /dir1
>```

***
# mkdir:
Short for **MaKe DIRectory**, this one create new directories.

***

Creating directories is critical to organize your files and folders. Files may be grouped together in a logical way by keeping them inside a directory.

***
## Syntax:
```sh
mkdir <DIRECTORY NAME>
```

> [!example] 
>To create a directory, use `mkdir`:
>```bash
>$ mkdir testdir
>```
>You can also create multiple directories by once:
>```bash
>$ mkdir /dir1 /dir2 /dir3
>```

***
## Options:
> [!abstract]
># [[#-p|Directory and sub-directories:]] 

***
### -p:
To create a directory together with its sub directories, use the option `-p`:
>[!example]
>```bash
>$ mkdir -p parent/child
>```

***
# rmdir:
Short for **ReMove DIRectory**, this one delete only directories.

***
## Syntax:
```sh
rmdir <DIRECTORY NAME>
```

> [!example]
>  ```bash
$ rmdir new_testdir
>```

***
## Options:
> [!abstract]
># [[#-r|Recursively:]]
># [[#-p|Remove childs:]]

---
### -r:
Remove **Recursively**, can also be `--recursive`:

> [!example]
>  ```bash
$ rmdir -r testdir
>```

***
### -p:
You may remove a directory with it's sub directories:

>[!example]
>```bash
>$ rmdir -p parent/child
>```

# mv:
Just like `cp` for copying, [[Linux]] provides a command for moving and renaming files. It is called `mv`.

The move operation i analogue to the cut and past operation you generally perform through a [[GUI]].
## Syntax:
If you wish to move a file into a new location, use `mv` in the following way:
```bash
$ mv <option> file.name destination/directory
```

> [!example]
> ```sh
> touch Example.md
> mv Example.md IT/Software/Terminal/
> ```

You can also rename files by typing the new name instead of the destination directory:
```bash
$ mv oldName.txt newName.txt
```

> [!example]
>  ```bash
$ mv testdir/newname.txt ./original_file1.txt
>```

***
## Options:
> [!abstract]
># [[#mv##-i|Ask for confirmation:]]
># [[#mv##-f|Conversely:]]

***
### -i:
By default, `mv` would not seek your confirmation if you wish to override an existing file. However, you can allow the system to prompt, by using the option `-i`:

> [!example]
>```bash
>$ mv -i old_file_name new_file_name
>mv: overide 'new_file_name'?
>```
This command would ask the user's permission before overwriting old_file_name to new_file_name.

***
### -f:
Conversely, using `-f`:

> [!example]
>  ```bash
>$ mv -f old_file_name new_file_name
>```
would forcefully overwrite the file, without asking any permission.

***
# cp:
As a [[Linux]] user, you will often copy files from one location to another. Whether it is moving a music file from one directory to another or a system file, use `cp` for all copy tasks.
copy a file into another file.

> [!example]
>  ```bash
>$ cp file1.txt file1_copy.txt
>```
>copy a file into a directory:
>```bash
>$ cp file2.txt testdir/
>```

***
## Options:

> [!abstract]
># [[#cp##-r|Recursively:]]

***
### -r:

>[!example] 
> ```bash
>$ cp -r testdir testdir_copy
>```