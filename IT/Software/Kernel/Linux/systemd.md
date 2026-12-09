---
tags:
  - InitSys
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse3.mm.bing.net%2Fth%2Fid%2FOIP.gimIRbX1OXZOz8HMxKpIdAHaEK%3Fr%3D0%26pid%3DApi&f=1&ipt=31d46807654dea2fcbcf209c50c9edbff42300b6d2d787975fa8b6500bf05df2&ipo=images
Content:
  - Units
  - systemctl
Description: The init system most used by Linux systems nowadays
---

> [!quote] LPIC-1 Reference
>[systemd is a modern system and services manager with a compatibility layer for the SysV commands and runlevels. systemd has a concurrent structure, employs sockets and D-Bus for service activation, on-demand daemon execution, process monitoring with _cgroups_, snapshot support, system session recovery, mount point control and a dependency-based service control. In recent years most major Linux distributions have gradually adopted systemd as their default system manager.]([https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=A%20service,6,-%2E](https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=systemd%20is,manager,-%2E))


# Units:

The *systemd* uses ==🔵units== to work, which consists of a ==🔵name, a type and a corresponding configuration file.== 

> [!example] For example:
> The unit for a *httpd server process* (like the Apache web server) will be *httpd.service* on ==🟣Red Hat== Based distributions and its configuration file sill also be called *httpd.service* (on ==🟣Debian== based distributions this unit is named *apache2.service*).

***
## Unit types.

> [!example] There are seven distinct types of systemd units:
 >**service**
> -  *Most common* unit type.
> - For active system resources that can be ==initiated==, ==interrupted== and ==reloaded==.
>
> **socket**
> - Can be a a ==file system socket== or a ==network socket==.
> - All socket units have a corresponding service unit, loaded when the socket receives a request.
>
> **device**
> - Associated with a *hardware device* identified by the kernel.
> - Will only be taken as a *systemd* unit if a udev rule for this purpose exists.
> - Can be used to *resolve configuration dependencies* when certain hardware is detected, given that properties from the udev rule can be sued as parameters for the device unit.
>
> **mount**
> - A mount point definition in the filesystem, similar to an entry in `/etc/fstab` in *sysV*.
>
> **automount**
> - A mount point definition in the file system, but mounted automatically.
> - Every automount unit has a corresponding mount unit, which is intiated when the automount mount point is accessed.
>
> **target**
> - A grouping of other units, managed as a single unit.
>
> **snapshot**
> - A saved state of the systemd manager (not available on every Linux distribution).

## `systemctl` command:

The main command for controlling systemd units is `systemctl`.

>[!example] For a fiction unit called *unit.service*, for example, the most common `systemctl` actions are:
> *systemctl start unit.service*
> - Start unit.
>
> *systemclt stop unit.service*
> - Stop unit
>
> *systemctl restart unit.service*
> - Restart unit
>
> *systemctl status unit.service*
> - Shows the state of unit, including if it is running or not.
>
> *systemctl is-active unit.service*
> - Shows active if unit is running or inactive otherwise
>
> *systemctl enable unit.service*
> - Enables unit, that is, unit will load during system initialization.
>
> *systemctl disable unit.service*
> - unit will not start with the system.
> 
> *systemctl is-enabled unit.service*
> - Verifies if unit starts with the system.
> - The answer is stored in the variable $?.
> - The value 0 indicates that the unit does start, the value 1 indicate not.


> [!NOTE] 
> Newer installations of systemd will actually list a unit's configuration for boot time.
> >[!example]
>>```sh
>> systemctl is-enabled boot.mount
>>```

>[!tip]
>If there's no other unit with the same name and type, the suffix can be dropped, `systemctl` can understand with just the name.

The `systemctl` command can also control *system targets*

> [!example] For example:
> The ==multi-user.target== unit combines all units required by the multi-user system environment. 
> It is similar to the runlevel number 3 in *sys*

The command `systemctl isolate` alternates between different targets. `

> [!example]  So, to manually alternate to target mult-user:
>```sh
>systemctl isolate multi-user.target
>```

The *systemd* also have corresponding run levels to *sysV*, starting with the ==runlevel0.target== up to ==runlevel6.target==. However, systemd does not use the `/etc/inittab` file.

To change the default system target, the option ==systemd.unit== can be added to the kernel parameters list.

> [!example] For example:
> To use ==multi-user.target== as the standard target, the kernel parameter should be ==systemd.unit=multi-user.target==.

All kernel parameters can be made persistent by changing the bootloader configuration.

Another way to change the default target is to modify the symbolic link `/etc/systemd/system/default.target` so it points to the desired target. 

>[!example] The redefinition of the link can be done with the `systemctl` command by itself:
>```sh
>systemctl set default multi-user.target
>```
>
>Likewise, you can determine what your system's default boot target is with the following command:
>```sh
>systemctl get-default
>```

Similar to *sysV* the default target should never point to *shutdown.target*, as it corresponds to the runlevel 0 (shutdown).
### Systemd files:
The configuration files associated with every unit can be found in the `/lib/systemd/system/` directory.

>[!example] The command `systemctl list-unit-files`list all available units and show if they are enabled to start when system boots.
>```sh
>systemctl list-unit-files
>```
> Active units or units that have been active during the current system session can be listed with command `systemctl list-units`. 
>```sh
>sytemctl list-units
>```
> The option `--type` will select only the units for a given type.
>
>Like the `list-unit-files`option, the `systemctl list-units --type=service` command will select only units of type service and command `systmectl list-units --type=target` will select only units of type target:
> ```sh
>systemctl list-unit-files --type=service
>```
>```sh
>systemctl list-unit-files --type=target
>```

systemd is also responsible for triggering and responding to power related events.

>[!example] 
>The `sytemctl suspend` command will put the system in low power mode, keeping current data in memory.
>
> The `systemctl hibernate` command will copy all memory data to disk, so the current state of the system can be recovered after powering it off.

The actions associated with those events are defined in the file `/etc/systemd/login.conf` or in separate files inside the directory `/etc/systemd/logind.conf.d/`.

However, this *systemd* feature can only be used when there is no other power manager running in the system, like the *acpid deamon*.