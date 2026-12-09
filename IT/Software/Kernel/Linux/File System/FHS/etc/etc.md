---
tags:
  - FHS
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse2.mm.bing.net%2Fth%2Fid%2FOIP.XVjxBD_gRpzpK_KjU3KTvQHaHa%3Fr%3D0%26pid%3DApi&f=1&ipt=fd79fb881a5868e87689e7cd7cfe9e074c57d9d90717107efb688e86cdc23ef1&ipo=images
Description: System configuration files
Content:
  - .conf
Proprieties:
  - Static
  - Unshareable
---

**Host-specific system configuration files.** 
***
# Purpose:
The [[etc]] hierarchy **contains configuration files**. 
A "configuration file" is a local file used to ==control the operation of a program==; it *must be static* and *cannot be an executable binary*.

>[!Note:]
It is recommended that files be stored in sub-directories of [[etc]] rather than directly in [[etc]]

# Requirements:
- No binaries may be located under [[etc]].

- To be clear, [[etc]] may contain ==executable scripts==, such as the *command scripts* commonly *called by init* to *start and shut down* the system and start daemon processes. "Executable binary" in this context refers to direct machine code or pseudo-code not in a human-readable format, such as native ELF executables.

- The following directory is required in [[etc]].

| Directory | Description            |
| --------- | ---------------------- |
| opt       | Configuration for /opt |
# Specific Options
The following directories must be in [[etc]], if the corresponding subsystem is installed:

| Directory | Description                                      |
| --------- | ------------------------------------------------ |
| X11       | Configuration for the X Window system (optional) |
| sgml      | Configuration for SGML (optional)                |
| xml       | Configuration for XML (optional)                 |


The following files or symbolic links to files, must be in [[etc]] if the corresponding subsystem is installed:

| File                        | Description                                                         |
| --------------------------- | ------------------------------------------------------------------- |
| csh.login                   | Systemwide initialization file for C shell logins (optional)        |
| exports                     | NFS filwsystem access control list (optional)                       |
| fstab                       | Static information about filesystems (optional)                     |
| ftpusers                    | FTP deamon user access control list (optional)                      |
| gateways                    | File which lists gateways for routed (optional)                     |
| gettydefs                   | Speed and terminal settings used by getty (optional)                |
| group                       | User group file (optional)                                          |
| host.conf                   | Resolver configuration file (optional)                              |
| hosts                       | Static information about host names (optional)                      |
| hosts.allow                 | Hosts access file for TCP wrapers (optional)                        |
| hosts.deny                  | Hosts access file for TCP wrappers (optional)                       |
| hosts.equiv                 | List of trusted hosts for rlogin, rsh, rcp (optional)               |
| hosts.lpd                   | List of trusted hosts for lpd (optional)                            |
| inetd.conf                  | Configuration file for inetd (optional)                             |
| inittab                     | Configuration file for init (optional)                              |
| issue                       | Pre-login message and identification file (optional)                |
| ls.so.conf                  | List of extra directories to search for shared libraries (optional) |
| motd                        | Post-login message of the day file (optional)                       |
| mtab (symbolic link)        | Dynamic information about filesystems (optional)                    |
| mtools.conf                 | Configuration file for mtools (optional)                            |
| networks                    | Static information about network names (optional)                   |
| passwd                      | The password file (optional)                                        |
| printcap (symbolic link)    | The lpd printer capability database (optional)                      |
| profile                     | Systemwide initialization file for sh shell logins (optional)       |
| protocols                   | IP protocol listing (optional)                                      |
| resolv.conf (symbolic link) | Resolver configuration file (optional)                              |
| rpc                         | RPC protocol listing (optional)                                     |
| securetty                   | TTY access control for root login (optional)                        |
| services                    | Port names for network services (optional)                          |
| shells                      | Pathnames of valid login shells (optional)                          |
| syslog.conf                 | Configuration file for syslogd (optional)                           |
>[!Note:]
mtab does not fit the static nature of [[etc]]: it is excepted for historical reasons.
# Subdirectories:
![[etc.base]]
# /etc vs [/usr](Study/IT/Software/Kernel/Linux/File%20System/FHS/usr/usr.md):
**Resources vs configuration**
***
First of all, we can notice that the `/usr` is Shareable, while `/etc` is Unshareable, and that's the main key here.


> [!example] 
> Imagine two computers running the same distribution and software versions.
>
> - Both can use the same program binaries and libraries from `/usr`, assuming compatible architecture and system environments.
> - Each may need different network settings, hostname, user authentication settings, or service configuration in `/etc`.
>
> Sharing the software makes sense. Blindly sharing all the configuration could make the computers behave incorrectly or expose security risks.

In other words the `/etc` holds configuration that is need for the specific machine, that includes some customization. While `/usr` store the resources that are needed, like binaries.