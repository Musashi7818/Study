---
tags:
  - Terminal
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwebscare.com%2Fwp-content%2Fuploads%2F2025%2F01%2FRedirection-logo.png&f=1&nofb=1&ipt=f1bead1958cd1dbcc6f16187d13c3bdf653dca1ab786c43dc76db0680e1786d7&ipo=images
---

# Pipes:
The pipes are used to combine multiple commands to the same action:

> [!example]
> ```sh
> cat Environment\ Variables.md | grep env
> ```

***
# Redirections:
The redirection is used to, as the name says, redirect the output as it's needed.

> [!example]
> ```sh
> cat > myNewFile
> #This is a test
> #This message will be displayed on the myNewFile file.
>
>cat myNewFile
>#This is a test
>#This message will be displayed on the myNewFile file.
>```
>```sh
> cat myNewFile > myNewerFile
> cat myNewerFile
> #This is a test
> #This message will be displayed on the myNewFile file.
> ```

> [!example]
> ```sh
> echo "This is my new line" >> Environment\ Variables.md
>tail -n 1 Environment\ Variables.md
>echo ' ' | tail -n 1 Environment\ Variables.md 
>```

***
## Standard redirection:

`stdin` => 0
`stdout` => 1
`stderr` => 2

`>` = `1>`

`&>` or `>&` redirect *stdout* and *stderr* to the same target. 

`1>&2` redirect *stdout*  to *stderr*
`2>&1` redirect *stderr* to *stdout*

`>{file_name} 2>&1` redirect *stderr* to *stdout* and than to a file.

>[!example]
>```sh
>a 2> example_error.md
>```


> [!todo]
> It's possible to create more file descriptors.
> Study and try that later.