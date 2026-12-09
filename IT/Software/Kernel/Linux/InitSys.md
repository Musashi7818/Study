---
tags:
  - BootProcess
ImgUrl: https://upload.wikimedia.org/wikipedia/commons/8/80/Debian_Unstable_Systemd_Boot_%282015%29.png?utm_source=pt.wikipedia.org&utm_campaign=index&utm_content=original
Content:
  - Daemons
  - systemd
  - sysvinit
  - upstart
Description:
---
The OS also need more components that provide excepted features to work properly. Many of these components are loaded during the initialization process.

The *initsys* is responsible for loading those features, that can be *daeomns* or *startup scripts*.
***

The kernel open the *initramfs* (initial RAM filesystem), an archive that contains a *"temporary filesystem"*, that is used during the boot process to provide required modules while the root filesystem is loading.

As soon as the root filesystem is available, the kernel mount all filesystems configured in `/etc/fstab` and then, execute the first program, the `init`.

The `init` program is responsible for running all *initialization scripts* and *system daemons*.
# Daemons:

> [!quote] Hack The Box Reference 
> [Background services are called "daemons" in Linux. Their purpose is to ensure that key functions such as scheduling, printing, and multimedia are working correctly. These small programs load after we booted or log into the computer.](https://academy.hackthebox.com/module/18/section/94#:~:text=Background,computer) 

# Example of init systems:
![[Initsys.base]]

# Initialization Inspection:

>[!example] To read Kernel Ring Buffer:
> ```sh
> sudo dmesg --level=err,warn
>```

>[!example] `journalctl` reads `/var/log/journal/`
>```sh
>journalctl --list-boots
>```
>
>```sh
>journalctl -b 0
>```

***
# Shutdown & Restart:
The commands `shutdown` and `restart`are executed by the *initsys*.

***

> [!info]  shutdown adds extra functions to the power off process:
> - It automatically notifies all logged-in users with a warning message in their shell sessions and new logins are prevented.

It also acts as an intermediary to *SysV* or *systemd* procedures, that is, it executes the requested action by calling the corresponding action in the services manager adopted by the system.

After `shutdown` is executed, all processes receive the ==SIGTERM== signal, followed by the ==SIGKILL== signal, them the system shuts down or changes its runlevel.

By default, when neither options `-h` or `-r` are used, the system alternates to ==runlevel1==, that is, the single user mode.


> [!example] To change the default option to shutdown:
> ```sh
>shutdown [option] time [message]
>```
>Only the parameter `time` is required. 
>
>>[!example] The `time` parameter defines *when* the requested action will be executed, accepting the following formats:
>>*hh:mm*
>> - Specifies the exact hour and minute to execute.
>>
>> *+m*
>> - Minutes countdown to execute.
>>
>> *now* or *0*
>>- Immediate execution
>
> The `message` parameter is the *warning text* sent to all terminal sessions of logged-in users.

*SysV* implementation allows limiting of users that will be able to restart the machine by pressing `ctl` + `alt` + `del`. This is possible by placing option `-a` for the `shutdown` command present at the line regarding `ctrlaltdel` in the `/etc/inittab` file. By doing this, only users whose usernames are in the `/etc/shutdown.allow` file will be able  to restart the system with the `ctrl` + `alt` + ` del` keystroke combination.

*systemd* also allow the command `systemctl` to be used to reboot or power off the system by implementing it together: `systemctl reboot` `systemctl poweroff`.


> [!NOTE] 
> Some Linux distributions will link `poweroff` and `reboot` to `systemctl` as *individual commands*.
> >[!example] For example:
> >```sh
> >sudo which poweroff
> >sudo ls -l /usr/bin/poweroff
> >```


> [!important] 
>Not all maintenance activities require the system to be turned off or restarted. 
>However, when it is necessary to change the system’s state to single-user mode, it is important to warn logged-in users so that they are not harmed by an abrupt termination of their activities.

Similar to what the `shutdown` command does when *powering off* or restarting the system, the `wall` command is able to *send a message* to terminal sessions of all logged-in users. To do so, the system administrator only needs to provide a file or directly write the message as a parameter to command `wall`.