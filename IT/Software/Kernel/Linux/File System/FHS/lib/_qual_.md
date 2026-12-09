**Alternate format essential shared libraries**
***
# Purpose:
There may be one or more variants of the [[Study/IT/Software/Kernel/Linux/File System/FHS/lib/lib]] directory on systems which support more than one binary format requiring separate libraries.

>[!Note:]
>This is commonly used for 64-bit or 32-bit support on systems which support multiple binary formats, but require libraries of the same name. In this case, [[lib32]] and [[lib64]] might be the library directories, and [[Study/IT/Software/Kernel/Linux/File System/FHS/lib/lib]] a symlink to one of them.
# Requeriments:
If one or more of these directories exist, the requirements for their contents are the same as the normal [[Study/IT/Software/Kernel/Linux/File System/FHS/lib/lib]] directory, except that [[Study/IT/Software/Kernel/Linux/File System/FHS/lib/lib]]/`<qual>`/cpp is not required.