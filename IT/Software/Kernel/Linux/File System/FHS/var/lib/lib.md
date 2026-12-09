**Variable state information**
***
# Purpose:
This hierarchy holds state information pertaining to an application or the system. State information is data that programs modify while they run, and that pertains to one specific host. Users must never need to modify files in /var/lib to configure a package's operation, and the specific file hierarchy used to store the data must not be exposed to regular users. 

State information is generally used to preserve the condition of an application (or a group of inter-related applications) between invocations and between different instances of the same application. State information should generally remain valid after a reboot, should not be logging output, and should not be spooled data.

An application (or a group of inter-related applications) must use a subdirectory of /var/lib for its data. There is one required subdirectory, /var/lib/misc, which is intended for state files that don't need a subdirectory; the other subdirectories should only be present if the application in question is included in the distribution. 

/var/lib/`<name>` is the location that must be used for all distribution packaging support. Different distributions may use different names, of course.

# Requirements:
The following directories, or symbolic links to directories, must be in /var/lib, if the corresponding
subsystem is installed:


| Directory   | Description                                       |
| ----------- | ------------------------------------------------- |
| `<editor>`  | Editor backup files and state (optional)          |
| `<pkgtool`  | Packaging support files (optional)                |
| `<package>` | State data for packages and subsystems (optional) |
| color       | Color management information (optional)           |
| hweclock    | State directory for hwclock (optional)            |
| xdm         | X display manager variable data (optional)        |
# /var/lib/`<editor>`:
![[<editor>]]

# /var/lib/color:
![[Study/IT/Software/Kernel/Linux/File System/FHS/var/lib/color|color]]

# /va/lib/hwclock:
![[hwclock]]

# /var/lib/misc:
![[Study/IT/Software/Kernel/Linux/File System/FHS/var/lib/misc|misc]]

