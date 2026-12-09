---
tags:
  - InitSys
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic0.howtogeekimages.com%2Fwordpress%2Fwp-content%2Fuploads%2F2026%2F03%2Flogo_for_upstart_daemon.png%3Fq%3D70%26fit%3Dcrop%26w%3D400%26dpr%3D1&f=1&nofb=1&ipt=c9dd330643ff8be105ec2e2bc85fe03b1d3944301861b732c16fee7fb08b36fb&ipo=images
Content:
  - Basic commands
Description: Developed by canonical to Ubuntu, but given away in 2015 to systemd
---
>[!quote] LPIC1-Reference
>[Like systemd, Upstart is a substitute to init. The focus of Upstart is to speed up the boot process by parallelizing the loading process of system services. Upstart was used by Ubuntu based distributions in past releases, but today gave way to systemd.](https://learning.lpi.org/en/learning-materials/101-500/101/101.2/101.2_01/#:~:text=Upstart-,Like,systemd,-%2E)

The initialization scripts used by *Upstart* are located inside `/etc/init/`.

*System services* can be listed with command `initctl list`, which also shows the current state of the services and, if available, their *PID*.

Every *Upstart* action has its own independent command.


> [!example] 
> To initiate a a sixth virtual terminal:
> ```sh
>start tty6
>```
>To show it status:
>```sh
>status tty6
>```
>To interrupt it services
>```sh
>stop tty6
>```

Upstart does not use the `/etc/inittab` file to define runlevels, but the legacy commands `runlevel` and `telinit` can still be used to verity and alternate between runlevels.


> [!NOTE] 
>Upstart was developed for the Ubuntu Linux distribution to help facilitate parallel startup of processes. Ubuntu has stopped using Upstart since 2015 when it switched from Upstart to systemd. 
