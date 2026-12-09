---
tags:
  - Terminal
---

# useradd:
[In Linux, you add a new user account with the](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/#:~:text=In%20Linux%2C%20you%20add%20a%20new%20user%20account%20with%20the%20useradd%20command) `useradd` [command:](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/#:~:text=In%20Linux%2C%20you%20add%20a%20new%20user%20account%20with%20the%20useradd%20command)

```bash
$ sudo useradd joker
```

## Options:

### -m:
Create a home directory for user:
```bash
$ sudo useradd -m bob
```

# usermod:
Modify user account settings:

## Options

### -s:

```bash
$ sudo usermod -s /bin/bash joker
```

### -d: 
Directory:
```bash
$ sudo usermod -d /home/wayne joker
```

### -aG:

```bash
$ sudo usermod -aG sudo joker
```

# userdel:
[You can use the](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/#:~:text=user%2E-,If,user,-%2E%20The) `userdel` [command to delete a user account:](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/#:~:text=user%2E-,If,user,-%2E%20The)

## Options:

##### -r:
[The](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/#:~:text=The%20%2Dr%20option%20also%20removes%20the%20user%E2%80%99s%20home%20directory%20and%20all%20of%20its%20contents%2C%20along%20with%20the%20user%E2%80%99s%20mail%20spool%2E) `-r` [option also removes the user’s home directory and all of its contents, along with the user’s mail spool:](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/#:~:text=The%20%2Dr%20option%20also%20removes%20the%20user%E2%80%99s%20home%20directory%20and%20all%20of%20its%20contents%2C%20along%20with%20the%20user%E2%80%99s%20mail%20spool%2E)
```bash
$ sudo userdel -r bob
```

# groups:



# passwd:
Set a password for user:

```bash
$ sudo passwd joker
```

## options:

### Lock
```bash
$ sudo passwd -l joker
```

### Unlock
```bash
$ sudo passwd -u joker
```

# Idconfig:
[Configure dynamic linker run-time bindings.](https://learning.lpi.org/en/learning-materials/101-500/102/102.3/102.3_01/#:~:text=Configure%20dynamic%20linker%20run%2Dtime%20bindings)

## uid:
Your User ID (a unique numerical identifier).
## gid:
Your primary Group ID.
## groups:
All the groups you are a member of.

## Other versions:

### -u
User
### -n:
Name


