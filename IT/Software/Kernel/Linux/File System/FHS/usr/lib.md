**Libraries for programing and packages**
# Purpose:
[[Study/IT/Software/Kernel/Linux/File System/FHS/usr/lib]] includes object files and libraries. On some systems, it may also include internal binaries that are not intended to be executed directly by users or shell scripts.

Applications may use a single sub-directory under [[Desktops/Software/Kernel/Linux/File System/FHS/usr/bin]]. If an application uses a sub-directory, all architecture-dependent data exclusively used by the application must be placed within that sub-directory.

# Specific Options:
For historical reasons, */usr/lib/sendmail* must be a symbolic link which resolves to the sendmail-compatible command provided by the system's mail transfer agent, if the latter exists.

