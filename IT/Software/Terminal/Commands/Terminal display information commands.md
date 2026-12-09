---
tags:
  - Terminal
---

# pwd:
Short for **Print Working Directory**, basically print the directory that you are currently in.
***
While staring at the flashing rectangle of a command line prompt, your first question will probably be *“Where am I?”* Or, more precisely, *“Where in the Linux filesystem am I right now* and if, say, I created a new file, *where would it live?”* What you are after here is your present work
directory, and the `pwd` command will tell you what you want to know:
## Syntax:
You use this command followed by some option when it needed.
>[!example]
>```bash
>pwd
>```

## Options:
It's possible to specify the way you want it to present the directory you are currently in.

---
### -L
Short for **--logical**, 

### -P:
Short for **--physical**,

# ls:
Short for **List**, can be use to [list directory contents](https://learning.lpi.org/en/learning-materials/101-500/102/102.3/102.3_01/#:~:text=List%20directory%20contents)

---
And speaking of bash_history, that is actually the name of a hidden file you should find within
your user’s home directory. Since it is a hidden file (designated as such by the dot that precedes its filename), it will only be visible by listing the directory contents using ls with the -a argument:

>[!quote]
>The `ls` [command is one of the most important command line tools you should learn in order to navigate the file system.](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_01/#:~:text=The%20ls%20command%20is%20one%20of%20the%20most%20important%20command%20line%20tools%20you%20should%20learn%20in%20order%20to%20navigate%20the%20file%20system)

## Syntax:
In general, the `ls` command syntax is given by:

> [!example] 
>```bash
>$ ls <option> FILE
>```
## Options:
It's possible to specify the way you want to list the content.
***
### -l:
>[!quote] LPIC1-Reference
>When used with `-l` ,[ referred to as “long listing” format, it shows file or directory permissions, owner, size, modified date, time and name:](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_01/#:~:text=When%20used%20with%20%2Dl%20%2C%20referred%20to%20as%20%E2%80%9Clong%20listing%E2%80%9D%20format%2C%20it%20shows%20file%20or%20directory%20permissions%2C%20owner%2C%20size%2C%20modified%20date%2C%20time%20and%20name)

>[!example]
> ```bash
>$ ls -l
>total 60
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Desktop
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Documents
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Downloads
>-rw-r--r--  1   frank   frank     21    Sep 7   12:59   emp_name
>-rw-r--r--  1   frank   frank     20    Sep 7   13:03   emp_salary
>-rw-r--r--  1   frank   frank   8980    Apr 1   2018    examples.desktop
>-rw-r--r--  1   frank   frank     10    Sep 1   2018    file1
>-rw-r--r--  1   frank   frank     10    Sep 1   2018    file2
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Music
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Pictures
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Public
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Templates
>drwxr-xr-x  2   frank   frank   4096    Apr 1   2018    Videos
>```
### -h:
>[!quote] LPIC1-Reference
>[Show the file sizes in a human readable format.](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_01/#:~:text=To%20show%20the%20file%20sizes%20in%20a%20human%20readable%20format%20add%20the%20option)

>[!example]
>```bash
>$ ls -lh
>total 60K
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Desktop
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Documents
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Downloads
>-rw-r--r--  1   frank   frank     21    Sep 7   12:59   emp_name
>-rw-r--r--  1   frank   frank     20    Sep 7   13:03   emp_salary
>-rw-r--r--  1   frank   frank   8.8K    Apr 1   2018    examples.desktop
>-rw-r--r--  1   frank   frank     10    Sep 1   2018    file1
>-rw-r--r--  1   frank   frank     10    Sep 1   2018    file2
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Music
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Pictures
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Public
>drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Templates
>@drwxr-xr-x  2   frank   frank   4.0K    Apr 1   2018    Videos
>```
### -a:
>[!quote] LPIC1-Reference
>[List all files including hidden files (those starting with `.`)](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_01/#:~:text=To%20list%20all%20files%20including%20hidden%20files%20%28those%20starting%20with%20%2E%29%20use%20the%20option)

>[!example]
>```bash
>$ ls -a
>.               .dbus   file1   .profile
>..              Desktop file2   Public
>.bash_history   .dmrc  .gconf  .sudo_as_admin_successful
>```
# echo:

> [!quote] 
>[The](https://learning.lpi.org/en/learning-materials/101-500/102/102.3/102.3_01/#:~:text=Display%20value%20of%20environment%20variable) `echo` [command display value of environment variable.](https://learning.lpi.org/en/learning-materials/101-500/102/102.3/102.3_01/#:~:text=Display%20value%20of%20environment%20variable)

---
The `echo` command, is a simple way to edit, copy or overwrite some file information.
## Syntax:
When we use the `echo` command, there's some syntax rules that we follow, after the `echo` command, we  can chose an option value than, between some '' we can add a value to be displayed or the address of some other value than, finally, some operator like stdout operator:

> [!example] 
>```bash
>$ echo <option> '<value>' <operator>
>```

## Options:

### -n:
Not output the trailing newline.
### -E:
Disable interpretation
### -e:
enable interpretation:

---
Interpretation is the name of some commands that you can use in the text:
#### \\\\:
backslash
#### \a:
alert
#### \b:
backspace
#### \c:
produce no further output
#### \e:
escape
#### \f:
form feed
#### \n:
new line
#### \r:
carriage return
#### \t:
horizontal tab
#### \v:
vertical tab

# cat:
Short for **concatenate**, the `cat` [command can concatenate files and print on the standard output.](https://learning.lpi.org/en/learning-materials/101-500/102/102.3/102.3_01/#:~:text=Concatenate%20files%20and%20print%20on%20the%20standard%20output) 

---
You can print simple files:

> [!example] 
>```bash
>$ cat /tmp/hello
>```

## Options:

### -n:
**Number** the lines:

> [!example] 
>```bash
>$ cat -n /tmp/hello
>```

# head:
>[!quote] LPIC1-Reference
>[The command **head** is used to read the first ten lines of a file by default:](https://learning.lpi.org/en/learning-materials/101-500/103/103.2/103.2_01/#:~:text=The%20command%20head%20is%20used%20to%20read%20the%20first%20ten%20lines%20of%20a%20file%20by%20default)

## Options:
### -n:
print the first NUM lines instead of the first 10;  with  the leading '-', print all but the last NU1M lines of each file:
>[!example]
>```bash
>$ head -n1 /tmp/hello
>```
### -c:
Print  the first  NUM bytes of each file; with the leading '-', print all but the last NUM bytes of each file:
> [!example] 
>```bash
>$ head -c1 /tmp/hello
>```

The `cat <<'EOF' ... EOF` pattern writes multiple lines into a file without making you manage several nested quotes.

> [!example] 
>```bash
>$ cat > ~/check_techbuild.sh <<'EOF' 
>#!/bin/bash 
>if which techbuild >/dev/null 2>&1; then
>	echo "techbuild is installed"
>else 
>	echo "techbuild is not installed" 
>fi 
>EOF
>```
This command creates a file named `~/check_techbuild.sh` and fills it with a small Bash script.

# tail:
>[!quote] LPIC1-Reference
>This command [is used to read the last ten lines of a file by default:](https://learning.lpi.org/en/learning-materials/101-500/103/103.2/103.2_01/#:~:text=the%20command%20tail%20is%20used%20to%20read%20the%20last%20ten%20lines%20of%20a%20file%20by%20default%2E)
## Options:

### -n:
output the last NUM lines, instead of the last  10;  or  use  -n +NUM to skip NUM-1 lines at the start:
>[!example]
>```bash
>$ tail -n1 /tmp/hello
>```
### -c:
output  the  last  NUM  bytes; or use -c +NUM to output starting with byte NUM of each file:
>[!example]
>```bash
>$ tail -c1 /tmp/hello
>```
# Diff:
The `diff`command compare files line by line
>[!example]
>```bash
>$ diff file1 file2
>```

## Optinos:

### -q:
report only when files differ

### -s:
report when two files are the same

### -r:
recursively compare any subdirectories found
>[!example]
>```bash
>$ diff -r ~/Desktop ~/Code
>```

### -x:
 exclude files that match any pattern in FILE

# whoami:
Print  the  user  name  associated  with the current effective user ID. Same as id -un.

# uname:

***
Besides your location in the [[Filesystem]], you will often want information about the Linux system
you are running. This might include the exact release number of your distribution or the Linux
kernel version that is currently loaded. The `uname` tool is what you are after here. And, in
particular, `uname` using the `-a` (“*all*”) option.
>[!example]
>```bash
>$ uname -a
>Linux base 4.18.0-18-generic #19~18.04.1-Ubuntu SMP Fri Apr 5 10:22:13 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
>```
>Here, uname shows that Frank’s machine has the Linux kernel version 4.18.0 installed and is running Ubuntu 18.04 on a 64-bit (x86_64) CPU.
# id:
print real and effective user and group IDs
Print user and group information for each specified USER, or (when USER omitted) for the current process.
# top:
displays a real-time view of running processes and system resource usage
# ldd:
Short for **List Dynamic Dependencies**, this is a crucial tool, used for examining the shared libraries required by an executable or shared object file.
***
By running `ldd`followed by the name of the *executable* or *library*, users can see which *dynamic libraries* are needed and *where the system expects to find them*. 
[This command helps in troubleshooting issues related to missing or incompatible libraries, ensuring that all dependencies are correctly resolved.](https://www.howtoforge.com/linux-ldd-command/#:~:text=This%20command%20helps%20in%20troubleshooting%20issues%20related%20to%20missing%20or%20incompatible%20libraries%2C%20ensuring%20that%20all%20dependencies%20are%20correctly%20resolved%2E)
It displays the full *paths to the libraries* or indicates if any are *missing*, making it an essential utility for *system administrators* and *developers* managing software dependencies on [[Linux]] systems.

## Syntax:
>[!example]
>```bash
>$ ldd [option] file
>```

## Options:

### -u:
Short for *--unused*, this option pints the unused direct dependencies, if they exist:
>[!example]
>```bash
>$ ldd -u /usr/bin/git
>Unused direct dependencies:
>/lib/x86_64-linux-gnu/libz.so.1
>/lib/x86_64-linux-gnu/libpthread.so.0
>/lib/x86_64-linux-gnu/librt.so.
>```

### -v:
Short for **--verbose**, this command prints all information, including, for example, symbol versioning information:
>[!example]
>```bash
>$ ldd -v /bin/ls
>linux-vdso.so.1 (0x00007ffcf8b25000)
>libselinux.so.1 => /lib/x86_64-linux-gnu/libselinux.so.1 (0x000072576bb5d000)
>libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x000072576b800000)
>libpcre2-8.so.0 => /lib/x86_64-linux-gnu/libpcre2-8.so.0 (0x000072576bac3000)
>/lib64/ld-linux-x86-64.so.2 (0x000072576bbc8000)
>
>Version information:
>/bin/ls:
>	libselinux.so.1 (LIBSELINUX_1.0) => /lib/x86_64-linux-gnu/libselinux.so.1
>	libc.so.6 (GLIBC_2.28) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.38) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.14) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.33) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.16) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.17) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.26) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.4) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.34) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3.4) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.2.5) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3) => /lib/x86_64-linux-gnu/libc.so.6
>/lib/x86_64-linux-gnu/libselinux.so.1:
>	ld-linux-x86-64.so.2 (GLIBC_2.3) => /lib64/ld-linux-x86-64.so.2
>	libc.so.6 (GLIBC_2.28) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.7) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.14) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.8) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.23) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.33) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3.2) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.30) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.38) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.4) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.2.5) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.34) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3.4) => /lib/x86_64-linux-gnu/libc.so.6
>/lib/x86_64-linux-gnu/libc.so.6:
>	ld-linux-x86-64.so.2 (GLIBC_2.2.5) => /lib64/ld-linux-x86-64.so.2
>	ld-linux-x86-64.so.2 (GLIBC_2.3) => /lib64/ld-linux-x86-64.so.2
>	ld-linux-x86-64.so.2 (GLIBC_PRIVATE) => /lib64/ld-linux-x86-64.so.2
>/lib/x86_64-linux-gnu/libpcre2-8.so.0:
>	libc.so.6 (GLIBC_2.14) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3.4) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.4) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.2.5) => /lib/x86_64-linux-gnu/libc.so.6
>	libc.so.6 (GLIBC_2.3) => /lib/x86_64-linux-gnu/libc.so.6
>
>```

### -d:
Short for **--data-relocs**, this command perform relocation and report any missing objects (ELF only):
>[!example]
>```bash
>$ ldd -r /bin/ls
>linux-vdso.so.1 (0x00007ffc5b1fc000)
>libselinux.so.1 => /lib/x86_64-linux-gnu/libselinux.so.1 (0x000079f19cdfc000)
>libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x000079f19ca00000)
>libpcre2-8.so.0 => /lib/x86_64-linux-gnu/libpcre2-8.so.0 (0x000079f19cd62000)
>/lib64/ld-linux-x86-64.so.2 (0x000079f19ce67000)
>```
### -r:
Short for **--function-relocs**, this command perform relocation for both data objects and functions, and report any missing object or functions (ELF only):

> [!example] 
>```bash
>$ ldd -r /bin/ls
>linux-vdso.so.1 (0x00007ffdd21d0000)
>libselinux.so.1 => /lib/x86_64-linux-gnu/libselinux.so.1 (0x000078e2d65e2000)
>libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x000078e2d6200000)
>libpcre2-8.so.0 => /lib/x86_64-linux-gnu/libpcre2-8.so.0 (0x000078e2d6548000)
>/lib64/ld-linux-x86-64.so.2 (0x000078e2d664d000)
>
>```
# lsmod:
List all devices [[Modules]] available

---

# modinfo:
Display information about a specific [[Modules]].

---
Need root privilege

# dmesg:
The `dmesg` command displays kernel messages. You can "pipe" its output to another command for filtering.
- The pipe operator `|` sends the output of one command to the input of another.
- The `grep` command's `-i` option makes the search case-insensitive.
- To search for multiple patterns at once (like `fail` OR `error`), you can use `grep -E 'pattern1|pattern2'`.
- Note: If you encounter a "Operation not permitted" error, try running the command with `sudo` to gain the necessary privileges.
# help:

# man:
Short for **manual**.
***
You will often come across documentation talking about Linux commands with which you are not yet familiar. The command line itself offers all kinds of helpful information on what commands do and how to effectively use them. Perhaps the most useful information is found within the many files of the man system. As a rule, Linux developers write man files and distribute them along with the utilities they create. man files are highly structured documents whose contents are intuitively divided by standard section headings. Typing man followed by the name of a command will give you information that includes the command name, a brief usage synopsis, a more detailed description, and some important historical and licensing background. Here is an example:

> [!example] 
>```bash
>$ man uname
>UNAME(1) User Commands UNAME(1)
>NAME
>	uname - print system information
>SYNOPSIS
>	uname [OPTION]...
>DESCRIPTION
>	Print certain system information. With no OPTION, same as -s.
>	-a, --all
>		print all information, in the following order, except omit -p
>		and -i if unknown:
>	-s, --kernel-name
>		print the kernel name
>	-n, --nodename
>		print the network node hostname
>	-r, --kernel-release
>		print the kernel release
>	-v, --kernel-version
>		print the kernel version
>	-m, --machine
>		print the machine hardware name
>	-p, --processor
>		print the processor type (non-portable)
>	-i, --hardware-platform
>		print the hardware platform (non-portable)
>	-o, --operating-system
>		print the operating system
>	--help display this help and exit
>	--version
>		output version information and exit
>AUTHOR
>	Written by David MacKenzie.
>REPORTING BUGS
>	GNU coreutils online help: <http://www.gnu.org/software/coreutils/>
>	Report uname translation bugs to <http://translationproject.org/team/>
>COPYRIGHT
>	Copyright©2017 Free Software Foundation, Inc. License GPLv3+: GNU
>	GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
>	This is free software: you are free to change and redistribute it.
>	There is NO WARRANTY, to the extent permitted by law.
>SEE ALSO
>	arch(1), uname(2)
>	Full documentation at: <http://www.gnu.org/software/coreutils/uname>       or available locally via: info '(coreutils) uname invocation'
>	GNU coreutils 8.28 January 2018 UNAME(1)
>```
man only works when you give it an exact command name.

# apropos:
If you are not sure about the name of the command you are after, you can use the apropos command to search through the man page names and descriptions. Assuming, for instance, that you cannot remember that it is `uname` that will give you your current Linux kernel version, you can pass the word kernel to `apropros`. You will probably get many lines of output, but they should include these:

> [!example] 
>```bash
>$ apropos kernel
>systemd-udevd-kernel.socket (8) - Device event managing daemon
>uname (2) - get name and information about current kernel
>urandom (4) - kernel random number source devices
>```

# type:

***
If you do not need a command’s full documentation, you can quickly get basic data about a command using type. This example uses type to query four separate commands at once. The results show us that cp (“copy”) is a program that lives in /bin/cp and that kill (change the state of a running process) is a shell builtin — meaning that it is actually a part of the Bash shell itself:

> [!example] 
>```bash
>$ type uname cp kill which
>uname is hashed (/bin/uname)
>cp is /bin/cp
>kill is a shell builtin
>which is /usr/bin/which
>```

Notice that, besides being a regular binary command like cp, uname is also “hashed.” That is because Frank recently used uname and, to increase system efficiency, it was added to a hash table to make it more accessible the next time you run it. If he would run type uname after a system boot, Frank would find that type once again describes uname as a regular binary.


> [!NOTE] Note
> If you want to display information about “builtin” commands, you can use the help command. 

# history:
You will often carefully research the proper usage for a command and successfully run it along with a complicated trail of options and arguments. But what happens a few weeks later when you need to run the same command with the same options and arguments but cannot remember the details? Rather than having to start your research over again from scratch, you will often be able to recover the original command using history. Typing history will return the most recent commands you have executed with the most recent of those appearing last. You can easily search through those commands by piping a specific string to the grep command. This example will search for any command that included the text
bash_history:
>[!example]
>```bash
>$ history | grep bash_history
>1605 sudo find /home -name ".bash_history" | xargs grep sudo
>```

