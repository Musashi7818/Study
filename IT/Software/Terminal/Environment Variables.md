---
tags:
  - Terminal
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn-icons-png.flaticon.com%2F512%2F2620%2F2620502.png&f=1&nofb=1&ipt=aa434da5bd398c678f18902ed700ac5f53fac2b7eb2691c1f224a5b133bbe861&ipo=images
---
The environment variables are useful tools to simplify complex operations by presetting the way to it.

>[!quote] Geeks for Geeks Reference
>[They store technical configuration data such as executable paths, user information, locale settings, and default tools.](https://www.geeksforgeeks.org/linux-unix/environment-variables-in-linux-unix/#:~:text=They%20store%20technical%20configuration%20data%20such%20as%20executable%20paths%2C%20user%20information%2C%20locale%20settings%2C%20and%20default%20tools%2E)

***
# Commands:
There are some common commands that help us to check and edit those variables:

***
## Display info:
To display more information about the environment variables, there's two commands:

***
### `env`:
The `env` command displays the exported variables:

> [!example] 
> ```sh
> env
> ```

***
### `set`:
Don't mix with [[Search Files#sed|sed]].

This one displays everything the shell knows about:
- Exported variables (from env).
- Shell variables that were never exported.
- Shell functions you've defined.
- some shell-internal variables, like `BASH_VERSION` or `PS1`, depending on the shell.

> [!example] 
>  ```sh
set
>```
>
>```sh
>set | grep HOME
>```

***
## Creating variables:
To set your own variables, you must declare it and set it value with the `=`symbol:

> [!example] 
> ```sh
>myvar=Hello
>echo $myvar
>```

However, this variable only works on the current section.

So, if you move on to a child section it should not work.

To avoid that, use the `export` command with the created variable:

>[!example]
>```sh
>myvar=Hello
>exit
>export $myvar
>```

***
## Deleting variables:
To delete a variable you need to use the command `unset` and the variable without `$`:

> [!example]
> ```sh
> myvar=hello
> echo $myvar
> unset myvar
> echo $myvar
> ```