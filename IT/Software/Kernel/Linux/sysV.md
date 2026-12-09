---
tags:
  - InitSys
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fjuncotic.com%2Fwp-content%2Fuploads%2F2020%2F01%2Fsysv_banner-1.png&f=1&nofb=1&ipt=2566bf44a9dd8b395357ff087d550a8093228cdb1fbda98d8fe60ee6ef15b0b3&ipo=images
Content:
  - Runlevels
  - Actions
  - /etc/inittab file 
  - /etc/init.d/ directory
---
>[!quote] LPIC1-Reference
>[A service manager based on the SysVinit standard controls which daemons and resources will be available by employing the concept of _runlevels_. Runlevels are numbered 0 to 6 and are designed by the distribution maintainers to fulfill specific purposes. The only runlevel definitions shared between all distributions are the runlevels 0, 1 and 6.]([https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=systemd%20is,manager,-%2E](https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=A%20service,6,-%2E))

The historically most used init system on Linux (nowadays is systemd) work with system states called *runlevels*.

> [!example]  There are the runlevels:
>*Runlevel 0:*
>==🔵System shutdown.==
>
>*Runlevel 1, s or single:*
>==🔵Single user mode==, without network and other non-essential capabilities (maintenance mode).
>
>*Runlevel 2, 3 or 4:*
>==🔵Multi-user mode==. Users can log in by console or network. 
>Runlevels 2 and 4 are not often used.
>
>*Runlevel 5:*
>==🔵Multi-user mode==. It is equivalent to 3, plus the graphical mode login.
>
>*Runlevel 6:*
>==🔵System restart.==


> [!NOTE] 
>The program responsible for managing *runlevels* and associated *deamons/resources* is `/sbin/init`. 

During system initialization, the init program identifies the requested runlevel, defined by a kernel parameter or in the `/etc/inittab` file, and loads the associated scripts listed there for the given runlevel. Every runlevel may have many associated service files, usually scripts in the `/etc/init.d/` directory. 

> [!NOTE] 
>As not all runlevels are equivalent through different Linux distribution, a short description of the runlevel's purpose can also be found in Sysv based distributions.

The syntax of the `/etc/inittab` file is `id:runleves:action:process`

The `id` is a generic name up to four characters in length used to identify the entry.

The `runlevels` entry show the runlevel of the the action to be executed.

The `action` defines how init will execute the process indicated tye the `process`.

>[!example] The available actions are:
> **boot:**
>Executed *during system initialization*.
>==🟠ignore runlevels==.
>
>**bootwait:**
>Executed *during system initialization*, the init will wait until it finishes to continue.
>==🟠ignore runlevels==.
>
>**sysinit:**
>Executed *after the system initialization*, regardless or runlevel.
>==🟠ignere runlevels==.
>
>**wait:**
>Executed *for the given runlevels*, init will wait until it finishes to continue.
>
>**respawn:**
>*Restart* when terminated.
>
>**ctrlaltdel:**
>Executed when the init process receives the ==SIGNT== signal, which is `ctrl` + `alt` + `del`.


> [!quote] LPIC1-Reference
>[The default runlevel - the one that will be chosein if no other is given as kernel parameter - is also defined in `/etc/inittab`, in the entry `id:x:initdefalut`.](https://learning.lpi.org/en/learning-materials/101-500/101/101.3/101.3_01/#:~:text=The%20default%20runlevel%E2%80%89%E2%80%94%E2%80%89the%20one%20that%20will%20be%20chosen%20if%20no%20other%20is%20given%20as%20a%20kernel%20parameter%E2%80%89%E2%80%94%E2%80%89is%20also%20defined%20in%20%2Fetc%2Finittab%2C%20in%20the%20entry%20id%3Ax%3Ainitdefault%2E)
[The x is the number of default runlverl. This number should never be 0 or 6, givent that it would cause the system to shutdown or restart as soon as it finishes the boot process. ](https://learning.lpi.org/en/learning-materials/101-500/101/101.3/101.3_01/#:~:text=The%20x%20is%20the%20number%20of%20the%20default%20runlevel%2E%20This%20number%20should%20never%20be%200%20or%206%2C%20given%20that%20it%20would%20cause%20the%20system%20to%20shutdown%20or%20restart%20as%20soon%20as%20it%20finishes%20the%20boot%20process%2E)
>> [!example]  Here is an example of a typical `/etc/inittab` file is:
>> ```sh
>> # Default runlevel
>>id:3:initdefault:
>>
>># Configuration script executed during boot
>>si::sysinit:/etc/init.d/rcS
>>
>># Action taken on runlevel S (single user)
>>~:S:wait:/sbin/sulogin
>>
>># Configuration for each execution level
>>l0:0:wait:/etc/init.d/rc 0
>>l1:1:wait:/etc/init.d/rc 1
>>l2:2:wait:/etc/init.d/rc 2
>>l3:3:wait:/etc/init.d/rc 3
>>l4:4:wait:/etc/init.d/rc 4
>>l5:5:wait:/etc/init.d/rc 5
>>l6:6:wait:/etc/init.d/rc 6
>>
>># Action taken upon ctrl+alt+del keystroke
>>ca::ctrlaltdel:/sbin/shutdown -r now
>>
>># Enable consoles for runlevels 2 and 3 
>>1:23:respawn:/sbin/getty tty1 VC linux
>>2:23:respawn:/sbin/getty tty2 VC linux
>>3:23:respawn:/sbin/getty tty3 VC linux
>>4:23:respawn:/sbin/getty tty4 VC linux
>>
>># For runlevel 3, also enable serial
>># terminals ttyS0 and ttyS1 (modem) consoles
>>S0:3:respawn:/sbin/getty -L 9600 ttyS0 vt320
>>S1:3:respawn:/sbin/mgetty -x0 -D ttyS1
>>```

>[!warning]
>The `telinit q` command should be executed every time after the `/etc/inittab` file is modified. The argument `q` (or `Q`) tells init to reload its configuration. Such a step is important to avoid a system halt due to an incorrect configuration in `/etc/inittab`.

The scripts used by init are also stored inside `/etc/init.d/` directory. Every *runlevel* has an associated directory in `/etc/`, named `/etc/rc<runlevel_number>.d`, this file being symbolic links to the actual script in `/etc/inid.d/`.

>[!quote] LPIC1-Reference
>[Furthermore, the first letter of the link filename in the runlevel’s directory indicates if the service should be started or terminated for the corresponding runlevel.](https://learning.lpi.org/en/learning-materials/101-500/101/101.3/101.3_01/#:~:text=Furthermore,connectivity) 
>- [A link’s filename starting with letter `K` determines that the service will be killed when entering the runlevel (kill). ](https://learning.lpi.org/en/learning-materials/101-500/101/101.3/101.3_01/#:~:text=Furthermore,connectivity)
>- [Starting with letter `S`, the service will be started when entering the runlevel (start).](https://learning.lpi.org/en/learning-materials/101-500/101/101.3/101.3_01/#:~:text=Furthermore,connectivity) 
>>[!example]
>>The directory `/etc/rc1.d/`, for example, will have many links to network scripts beginning with letter `K`, considering that the runlevel 1 is the single user runlevel, without network connectivity.

The command `runlevel` shows the previous runlevel and the current runlevel.

> [!example] 
>```sh
>$ runlevel
>N 3
>```
>The letter `N` shows that the runlevel *didn't change* since last reboot.


> [!quote] LPIC1-Reference
> [The same `init` program can be used to alternate between runlevels in a running system, without the need to reboot. The command `telinit` can also be used to alternate between runlevels.](https://learning.lpi.org/en/learning-materials/101-500/101/101.3/101.3_01/#:~:text=The%20same%20init,1,-%2E)
>>[!example] For example: 
>>Commands `telinit 1`, `telinit s` or `telinit S` will change the system to runlevel 1.
