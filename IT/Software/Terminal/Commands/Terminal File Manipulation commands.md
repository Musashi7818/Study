---
tags:
  - Terminal
---
# >:
Use the `>` operator to redirect the output of the first command. This will create the file (or overwrite it if it already exists).

# >>:
Use the `>>` operator to _append_ the output of the subsequent commands to the file without deleting its existing content.
# cd:
Short for **Change Directory**, 
## Syntax:

There's a specific way to use this command:

---

```bash
$ cd <description> <directory> 
```

## Description:
There are some ways to specify the way you want to use when you are changing the working directory:

---
### Home Directory:
```bash
$ cd ~
```
### Parent Directory:
```bash
$ cd ..
```
### Previous Directory:
```bash
$ cd -
```
### Current Directory:
```bash
$ cd .
```

# ldconfig:
Short for **Linked Directories configuration**
***
The  `ldconfig` command takes care of *reading these config files*, *creating the aforementioned set of symbolic links* that help to locate the individual libraries and finally of *updating the cache file* [[etc]]/*ls.so.cache*. [^1]Thus, `ldconfig` must be run every time configuration files are added or updated.

## Options:

### -v:
Short for **--verbose**.
***
This option display the library version numbers, the name of each directory and the links that are created:
```bash
$ sudo ldconfig -v
/usr/local/lib:
/lib/x86_64-linux-gnu:
libnss_myhostname.so.2 -> libnss_myhostname.so.2
libfuse.so.2 -> libfuse.so.2.9.7
libidn.so.11 -> libidn.so.11.6.16
libnss_mdns4.so.2 -> libnss_mdns4.so.2
libparted.so.2 -> libparted.so.2.0.1
(...)
```
So we can see, for examples, how *libfuse.so.2* is linked to the actual shared object file *libfuse.so.2.9.7*.

### -p:
Short for **--print-cache**.
This command prints the list of directories and candidate libraries stored in the current cache:
```bash
$ sudo ldconfig -p
1094 libs found in the cache `/etc/ld.so.cache'
libzvbi.so.0 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzvbi.so.0
libzvbi-chains.so.0 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzvbi-chains.so.0
libzmq.so.5 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzmq.so.5
libzeitgeist-2.0.so.0 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libzeitgeist-
2.0.so.0
(...)
```
Not how the cache uses the fully qualified *soname* of the links:

```bash
$ sudo ldconfig -p |grep libfuse
libfuse.so.2 (libc6,x86-64) => /lib/x86_64-linux-gnu/libfuse.so.2
```
If we long list [[Study/IT/Software/Kernel/Linux/File System/FHS/lib/lib]]/*x86_64-linux-gnu*/*libfuse.so.2*, we will find the reference to the actual shared object file *libfuse.so.2.9.7* which is stored in the same directory:

```bash
$ ls -l /libx86_64-linux-gnu/libfuse.so.2
lrwxrwxrwx 1 root root 16 Aug 21 2018 /lib/x86_64-linux-gnu/libfuse.so.2 ->
libfuse.so.2.9.7
```

>[!Note:]
> Since it requires write access to [[etc]]/*ls.so.cache* (owned by root), you must either be root or use `sudo` to invoke `ldconfig`.

In addition to the configuration files described above, the *LD_LIBRARY_PATH* enviroment variable can be used to add new paths for shared libraries temporarily. It is made up for a colon-separated (:) set of directories where libraries are looked up. To add, for example, [[Study/IT/Software/Kernel/Linux/File System/FHS/usr/usr]]/*local*/*mylib* to the library path in the current shell session, you can could type:

```bash
$ LD_LIBRARY_PATH=/usr/local/mylib
```

now you can check its vale:

```bash
$ echo $LD_LIBRARY_PATH
/usr/local/mylib
```

To add [[Study/IT/Software/Kernel/Linux/File System/FHS/usr/usr]]/*local*/*mylib* to the library path in the current shell session and have it exported to all child processes spawned from that shell, you would type:

```bash
$ export LD_LIBRARY_PATH=usr/local/mylib
```

To remove the *LD_LIBRARY_PATH* environment variable, just type:
```bash
$ unset LD_LIBRARY_PATH
```

To make changes permanent, you can write the line:

```bash
$ export LD_LIBRARY_PATH=/usr/local/mylib
```
in one of Bash's initialization scripts such as [[etc]]/*bash.bashrc* or *~/.bashrc*.

>[!Note:]
> *LD_LIBRARY_PATH* is to shared libraries what *PATH* is to executables.
# chown:
[The command chown is used to modify the ownership of a file or directory.](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=The%20command%20chown%20is%20used%20to%20modify%20the%20ownership%20of%20a%20file%20or%20directory%2E)

## Syntax:

```bash
$ chown USERNAME:GROUPNAME FILENAME
```

Ex
```bash
$ chown carol:students text.txt**
```
## Options:
##### -R:
**Recursively**


# chmod:
[The command](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=Permissions-,The,file,-%2E) `chmod` [is used to modify the permissions for a file.](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=Permissions-,The,file,-%2E)

---
This command takes two ''modes'' to modify file permission, which are described in [[Linux File Permissions]] page.

## Options:

### -R: 
Short for **Recursively**.

# insmod:
Insert a [[Modules]]
# rmmod:
Remove a [[Modules]]

# modprobe:
Can be used to load and unload kernel modules
# uptime:
System uptime and current load averages.

# tar:
Short for **tape acrhive(r)**, it was designed to write data to magnetic tapes, but today it's commonly used to create compressed archive files on disk.

---
[The](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_02/#:~:text=The%20tar%20command%2C%20short%20for%20%E2%80%9Ctape%20archive%28r%29%E2%80%9D%2C%20is%20used%20to%20create%20tar%20archives%20by%20converting%20a%20group%20of%20files%20into%20an%20archive%2E) `tar` [command, short for “tape archive(r)”, is used to create tar archives by converting a group of files into an archive.](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_02/#:~:text=The%20tar%20command%2C%20short%20for%20%E2%80%9Ctape%20archive%28r%29%E2%80%9D%2C%20is%20used%20to%20create%20tar%20archives%20by%20converting%20a%20group%20of%20files%20into%20an%20archive%2E)

`tar` also has the ability to extract tar archives, display a list of the files included in the archive as well as add additional files to an existing archive.

When you use `tar`, you're essentially bundling multiple files together into a single file (called an archive), and you can optionally compress this archive to save space. The most common compression format is gzip, which adds the `.gz` extension to the filename.
## Syntax:
```bash
$ tar [OPERATION_AND_OPTIONS] [ARCHIVE_NAME] [FILE_NAME(S)]
```

## Operations:
### -c:
Create a new archive
### -x:
Extract
### -t:
List
## Options:
The `tar` command uses different options (flags) to control its behavior:
### -f:
Specify the filename of the archive
### -v
Verbose
### -C:
Change to DIR before performing any operations.  This option  is order-sensitive, i.e. it affects all options that follow.

## Compression methods 
While `gzip` compression is most frequently used to create `.tar.gz` or `.tgz` files, `tar` also supports `bzip2` compression. This allows the creation of `bzip2` compressed files, often named `.tar.bz2`, `.tar.bz` or `.tbz` files.

`gzip` is faster, but it generally compresses a bit less, so you get a somewhat larger file. `bzip2` is slower, but it compresses a bit more, so you get a somewhat smaller file. In general, though, `gzip` and `bzip2` are practically the same thing and both will work similarly.

---
### -z:
Compress the archive using gzip
### -j:
Compress the archive using bzip2

## Examples:
So this command ==creates== a new ==.gzip== ==compressed== archive named `archive.tar.gz` containing `file1` and `file2`.

```bash
$ tar -czf archive.tar.gz file1 file2
```

So this command will ==extract== the contents of `archive.tar` to the `/tmp`.

```bash
$ tar -xvf archive.tar -C /tmp
```
