---
tags:
  - CLI
  - LinuxArchtecture
  - Study
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fvectorified.com%2Fimages%2Fterminal-icon-4.png&f=1&nofb=1&ipt=af015b1f4146cb48f5caa042ee16c98b9e5f6711929bf7727280764878c2e406&ipo=images
Description: A input/output CLI to interact with the OS easly.
Content:
  - History
  - TTY
  - Ultilities
  - Commands
  - Where does it lives
---
A Terminal is an *input/output* [[CLI]] that allows users to *interact with the* OS using text commands.
![kitty|587](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fdocs.rockylinux.org%2Fdesktop%2Ftools%2Fimages%2Fkitty_tilling.png&f=1&nofb=1&ipt=6e53f94e12aa374ccb73cf2bb5db1f804032718beec3b55ad4ca2960e3a47c86&ipo=images)
***
# Introduction:

People normally tell it as:
- [[CLI]] itself.
- TTY
- PTY
- [[Shell]]
- [[PowerShell]]
- [[bash]]
- [[termux]]
- Terminal Emulator....
But, **which one is the real Terminal?** This confusion happens because, normally, people think that the Terminal is the one who do all the work with ==reading the prompt==, ==interpreting it==, ==sending the order to the respective program== and than ==print the result==, but that's **not true**.
Terminal **doesn't execute nothing**, it's just the interface that help's the user to talk with the system property. 
In other words, is a messenger.

# History:
On 19th's, on the era of the first computers, there was no structure to distribute a single computer fore each user to work on teams, thus the expense and size of those computers. So to avoid this situation, there was built some *small machines that work as small "eyes"* of the computer, that were the **terminal**. With that, it were possible to more than a single user to interact with the same computer.

>[!example] There's an example of a terminal from that time:
>![Terminal|359](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Flatex.silmaril.ie%2Fformattinginformation%2Fimages%2FDEC-VT100-terminal.png&f=1&nofb=1&ipt=dc3ad9d0e16c60cc1d872062f27856eaba7755f53468180daf8f2599fd646b99)

With those terminals, there was possible to multiple users to use the same computer simultaneosly.


> [!example] 
> ![Terminal](https://images.openai.com/static-rsc-4/X13VJZHvegW4rems5fPsvIqZFkxQB53Hs4qK5HfU-Ea1JXbgUz-ET87stWh1AT80WmF-Vwd7L7FbAjU_n174agEZx27qbgAVAxacrJR9guEUshKziU9aHBQ-LTlE8WvdLtBe-r34fHl5HHDKChV8n2lBd9YWLgA267rPtJwVT-ZGOLYI9SE1-CK4Tye9-Ndw?purpose=fullsize)


Nowadays, we use virtual versions of it and, because of that, we can also call it as Terminal Emulators.

## TTY:
Even before the physical terminals, there was some type of printers that were used to interact with the computer. They were the *Teletypewriter*, some style of electromechanical typewriters that interact with the computer and literally print the output on a physical paper.

>[!example] There's an example of TTY:
>![Teletypers](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fvideos.gatesnotes.com%2Fimage%2Fupload%2Fc_scale%2Cw_1024%2Car_16%3A9%2Fq_auto%2Fvideo%2Fsource-code-the-first-time-i-used-a-computer-video.jpg&f=1&nofb=1&ipt=6929c3982acc5777c4adffb39c4a55f4a013227d7570d07768e3f4774a3eadcb)

Those machines allowed to do more complex commands, cause the familiar language on paper, instead of change small connectors and run strange operations.

> [!example] Here's an example of how does a tty works:
> <img src="https://images.openai.com/static-rsc-4/1aOxlhsFZugSnJISDQAMfEaiLGQTv-se3_Q-x441hzwLb42YZA8OJvLlUWYohpJ1j99aOlYY-X5Sx23JmKZHFs_BJDBAP4tSNbj9PDkprcBkk4vYnNyPLvjK34dZvtD1vmxeodi8rCU_Kx3MOt2XcI6Y_LSMaT96uVb-ONyqFUodHCjmeHaDPuswchQ57pzs?purpose=fullsize" style="height:500px;width:800px;border-radius:50px;">
>Here you can see the layers on the computer that the TTY was connected to.

>[!quote]
> [This file stands for a virtual or physical device. Terminals (like the main terminal on](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=This%20file%20stands%20for%20a%20virtual%20or%20physical%20device%2E%20Terminals%20%28like%20the%20main%20terminal%20on%20%2Fdev%2FttyS0%29%20and%20serial%20ports%20are%20common%20examples%20of%20character%20devices) `/dev/ttyS0`[) and serial ports are common examples of character devices.](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=This%20file%20stands%20for%20a%20virtual%20or%20physical%20device%2E%20Terminals%20%28like%20the%20main%20terminal%20on%20%2Fdev%2FttyS0%29%20and%20serial%20ports%20are%20common%20examples%20of%20character%20devices)

> [!example] 
> ```bash
> rw-rw---- 1 root dialout 4, 64 Mar  1  2026 /dev/ttyS0
> ```

> [!tip]
> One interesting fact is that you computer reads you terminal as a tty untill nowadays.
> The **PTY**, or pseudo-terminal, is the the real emulator that runs when you call the terminal on your computer.
> They didn't modify it cause it's easier to emulate than create a hole new thing, and it's still possible to connect physical terminals on it.
> You can access it by pressing `Ctrl + Alt + F3` 
# How does it works:
The terminal is a simple interface that basically *transmits the information* the user had sent to it to the computer,  *receive the response* from it,  and *share it* again to the user.
***
Over the years there was really different types of terminals with the most different aspects, but all of than follow the same rule: Connect the user with the system.

It's easier to understand it by looking at the model of an old version of it.
>[!example] Here's an example of VT100 terminal:
>![VT100](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fvintagecomputer.net%2Fdigital%2FVT100%2Fvt100_manual%2Fma-1994.png&f=1&nofb=1&ipt=865d4081e5400b152457fbbaa329ef3a4ff23cf7b557b658500a716b33797f19)


> [!example] 
> ![Terminal](https://images.openai.com/static-rsc-4/KM2trPtQtxE6Cca0iPG-zq8TMZymfmpeJv5Z8mUk0wr09ssGSBPpBHLta5PUoDv23CLdo124Xk6Nf2DXDzO-g5TnEEj86P8Zou8VEXu_HAvqBK-zrdlVNsGRsyUiny95vjOMbR_0cU4FfQLfDKy8gAXoWydSQTLQgs_amGKb0uNWTBmlMeCMUvIsyvrf0-X7?purpose=fullsize)

# Where does it lives:

![Terminal](https://images.openai.com/static-rsc-4/39smjbidFUHVbI7lFDxN8Dj4RJ5q__r6uIX3qN8n7wCaVMi7PBK4DXd2dqZ_vBhIDpAiCkexIJi6J0Y5C08tv64S7Ua9DxxI1GKZCxTcxpzxYeJ8odJWAQ2Y5pGXY1htgPQny2TZF23AfDi9BFu4G_OAQ0rxfP6kKGF2EfWL2Fqx22M6a9oy-inRGCl3eNdQ?purpose=fullsize)


![Terminal](https://images.openai.com/static-rsc-4/loSyYdxHcL7jPE7ps3I0RqgPDXOxzromeUIm8oALzOpDVC5zBvpVwZwrZRrleO1xo49lgMxMzqkG9V4TzUonA6q7vAwl6C7hOaSUB1Vd7U-pRsI9AQcgaf7NwkXiF1YWCdwR_j8TjkB2eL3nm3OaK_gpHmIdOpc6egpwR7zzKnZ1fd5_xRBv2kjINUDsK0pl?purpose=fullsize)


![Terminal](https://images.openai.com/static-rsc-4/iVxxGgzrafzwGIbphOEJitvfVVJ_LD-xgUqauwuL5wiAcEjWQgFtUaSlzrHCgqJ6iNJy7PlOpk-WbRAEe2vZE9jKmDER3h9rhh5fpS4MOwUYv2MpfLA6f3CBSXAsDKR_aXSgJy5CM_Tw2o6sOHgh0btW-bTwDVlsIT5ZBG3utpYhjiGbIDbynQDmgiy5So2g?purpose=fullsize)


![Pseudo Terminal](https://images.openai.com/static-rsc-4/Z2NrPwhR74Oa6ZMS_yPYQqH2VSN1EtTPiQEQZO_IVuGooW8t6UJ6oFehqyxusZvFUDOF9JGuUWZfVzxd6Io15uzCA855wGCZVwgNPujY1ItAqggBSfx3gXJ_l0ZWfGync_YnSU82cgudWmBR3FY_VeFNgeKoS7bwYNmXddsAacaR7jjPSzI18vwpJWPe1jzv?purpose=fullsize)


# Utilities:
The terminal is useful in anywhere there's an command line interface, but, nowadays, it's more commonly used on Linux OS.

>[!example] Message Symbols:
>**$:**
>- Symbol of **simple** user.
>
>**#:**
>- Symbol of **administrator** user.
>- root user

***

>[!example] File types:
>**. :**
>- The symbol of the **current** directory.
>- Or, **hidden file**
>
>**- :**
>- **Regular** file i the one which store data and programs.
>> [!example] 
>> ```bash
>> -rw-------  1 musashi musashi  23130 Feb 26 02:17  .bash_history
>> ```
>
> **c:**
>- **Special files** ate used for input and output.
>
>**d:**
>- **Directory**
>> [!example] 
>> ```bash
>> drwxr-x--- 32 musashi musashi   4096 Feb 26 01:36  .
>>```
>
>**c:**
>- **Character device** file.
>
>**l:**
>- **Symbolic Link**
>
>>[!quote]
>> [This “file” is a pointer to another file or directory elsewhere in the filesystem.](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=This%20%E2%80%9Cfile%E2%80%9D%20is%20a%20pointer%20to%20another%20file%20or%20directory%20elsewhere%20in%20the%20filesystem)
>
>> [!example] 
>>  ```bash
>> lrwxrwxrwx  1 musashi musashi     30 Feb  6 21:42  .steampid -> /home/musashi/.steam/steam.pid
J> ```
>
>**b:**
>- **Block device**
>> [!quote] PLIC1-Reference
>> [This file stands for a virtual or physical device, usually disks or other kinds of storage devices, such as the first hard disk which might be represented by](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=This%20file%20stands%20for%20a%20virtual%20or%20physical%20device%2C%20usually%20disks%20or%20other%20kinds%20of%20storage%20devices%2C%20such%20as%20the%20first%20hard%20disk%20which%20might%20be%20represented%20by%20%2Fdev%2Fsda%2E) `/dev/sda`.
>
>> [!example] 
>> ```bash
>> brw-rw---- 1 root disk 8, 0 Mar  1  2026 /dev/sda
>> ```
>
>**s:**
>- **Socket**
>> [!quote] LPIC1-Reference 
>> [Sockets serve as “conduits” passing information between two programs.](https://learning.lpi.org/en/learning-materials/101-500/104/104.5/104.5_01/#:~:text=Sockets%20serve%20as%20%E2%80%9Cconduits%E2%80%9D%20passing%20information%20between%20two%20programs)


# Terminal Commands:
![[Terminal.base]]
# Init commands:

shutdown

restart

# GNU / Unix:

## system info

pwd

> [!example] 
> ```sh
> pwd
> ```

ls

> [!example] 
> ```sh
> ls
> ```

uname

> [!example] 
> ```sh
> uname
> ```
> ```sh
> uname -a
> ```

## command info

man

> [!example] 
> ```sh
> man ls
> ```

apropos

> [!example] 
> ```sh
> apropos kernel
> ```

hash -d

clear

halt

reboot

cat

> [!example]
> ```sh
> cat IT/Software/Terminal/Terminal.md
> ```

diff

> [!example]
> ```sh
> diff Shell\ commands.md Environment\ Variables.md
>```

head

> [!example]
> ```sh
>head Environment\ Variables.md
>```
>```sh
>head Environment\ Variables.md | nl
>```

tail

> [!example]
> ```sh
> tail Environment\ Variables.md
>```
>```sh
>tail Environment\ Variables.md | wc -l
>```

less

> [!example]
> ```sh
> less Environment\ Variables.md
> ```

xargs
a more sophisticated method to use the output of a program as the
argument of another program 

identify
part of ImageMagick, a set of command-line tools to inspect, convert
and edit most image file types

***
# Quoting to Escape Special Characters:



> [!example]
> ```sh
> touch my big file
>ls
>rm my big file
> ```
>```sh
>touch "My big file"
>ls
>rm "My big file"
>```
>```sh
>touch My\ big\ file
>ls
>rm My\ big\ file
>```

***
# Data Integrity:

> [!example]
> ```sh
> sha256sum Environment\ Variables.md
> ```
> ```sh
> sha256sum Environment\ Variables.md > sha256.md
> sha256sum -c sha256.md
> ```
> ```sh
> echo "New Entry" >> Environment\ Variables.md
>sha256sum -c sha256.md
>```

# Looking Deeper:

> [!example]
> ```sh
> od Environment\ Variables.md
> ```
> ```sh
> od -x Environment\ Variables.md
> ```
> ```sh
> od -c Environment\ Variables.md
> ```
> ```sh
> od -An -c Environment\ Variables.md
> ```

***


***

# Command Substitution:

It's possible to insert a command inside back-quotes or $().

> [!example]
> ```sh
> mkdir `date +%d-%m-%d`
> ls
> ```
>```sh
>mkdir $(date +%d-%m-%d)
>ls
>```

Also possible inside variables.

> [!example]
> ```sh
> OS=`uname -o`
>echo $OS
>```

***
# Here Document and Here String:
Another way to redirect input involve the Here document and Here string methods. The Here
document redirect allows to type multi-line text that will be used as the redirected content. Two less than symbols << indicate a Here document redirect

The `cat <<'EOF' ... EOF` pattern writes multiple lines into a file without making you manage several nested quotes.

> [!example] 
>```bash
>$ cat > ~/check_techbuild.sh <<'EOF' 
>#!/bin/bash 
>if which techbuild >/dev/null 2>&1; then
>	echo "techbuild is installed"
>else 
>	echo "techbuild is not installed" 
>fi 
>EOF
>```
# Shell script:
A shell script is a text file that stores commands and runs them in order.
The `cat <<'EOF' ... EOF` pattern writes multiple lines into a file without making you manage several nested quotes.

> [!example] 
>```bash
>$ cat > ~/check_techbuild.sh <<'EOF' 
>#!/bin/bash 
>if which techbuild >/dev/null 2>&1; then
>	echo "techbuild is installed"
>else 
>	echo "techbuild is not installed" 
>fi 
>EOF
>```
This command creates a file named `~/check_techbuild.sh` and fills it with a small Bash script.

Here is what the important lines mean:

- `#!/bin/bash` tells Linux to run the script with Bash.
- `which techbuild` checks whether the command can be found in your `PATH`.
- `>/dev/null 2>&1` hides normal output and error output so the script can print its own clear result message.

```bash
$ export PATH=$HOME/custom_bin:$PATH
```
