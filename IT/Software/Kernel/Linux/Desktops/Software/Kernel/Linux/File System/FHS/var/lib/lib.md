---
tags:
  - /var
Description: Persistent state data belonging to applications and the operating system
Content:
  - AccountsService
  - dbus
  - misc
  - <package_manager>
  - private
  - systemd components
  - bluethooth
  - flatpak
  - lastlog
  - machines
  - NetworkManager
  - sddm
  - tpm2-tss
  - upower
Proprieties:
  - Variable
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F9043%2F9043296.png&f=1&nofb=1&ipt=d50dc448c277afa118f35b550a5f4420526de3f148381715148f630e8c594ab2&ipo=images
---
Variable state information.

Persistent state data belonging to applications and the operating system.

> [!quote] FHS-Reference
> This hierarchy holds state information pertaining to an application or the system.
>  State information is data that programs modify while they run, and that pertains to one specific host.
>  Users must never need to modify files in `/var/lib` to configure a package's operation, and the specific file hierarchy used to store the data must not be exposed to regular users.
