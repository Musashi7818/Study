---
tags:
  - Study
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ficons.veryicon.com%2Fpng%2Fo%2Fbusiness%2Fvscode-program-item-icon%2Fgit-13.png&f=1&nofb=1&ipt=044e8fc80a04627504fe9a27dd00aa1bde8ab7b5de3d03eb885a6e75333f2cf2&ipo=images
---
# Basic commands:
Initialize a git service locally:
```sh
git init
```

Clone a git service from some source:
```sh
git clone <source code>
```

Check changes:
```sh
git status
```

Move modifications from working directory to stage area:
```sh
git add
git add --all
git add -A
```
All changes are now ready to commit.

To add new or modified, but not deleted files:
```sh
git add *
```

To remove a file from the directory and add the modification on stage area:
```sh
git rm example.txt
```

To completely deletes the file:
```sh
git rm --force
```

To remove only from staging
```sh
git rm --cached
```

To go back, you can remove from the stage area and move back to the working directory:
```sh
git reset HEAD~
```
Remove all commits before the one selected.
This specific undo the last command.

To restore files, not only the stages:
```sh
git reset --hard
```

To commit a change:
```sh
git commit
git commint -m "The message of the commit"
```

View all time machine's settings:
```sh
git config --list
```
This command display all configured variables and their values.

Other useful configuration sets:
```sh
git config --global color.ui auto
git config --global core.editor nvim
git config --global core.autocrlf input
git config --global allias.st status
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

To check changes:
```sh
git diff
```

To see all the commits:
```sh
git log
git log --oneline
```

See or add branch
```sh
git branch
```

Change branch
```sh
git checkout
#or 
git switch
```

To create and change to branch:
```sh
git checkout -b
#or 
git switch -C
```

To delete a branch:
```sh
git branch -d
```

Merge into the main branch
```sh
 git merge main -m ""
```

Export from local to server:
```sh
git push origin main
```

Import from server to local:
```sh
git fetch origin main
#or 
git pull origin main
```

To comeback to a previous state:
```sh
git restore
git restore --staged #Restore the staged are but don't change the working directory.
```

Store modifications in a list, so can be used later without modifying the main branch now:
```sh
git stach
git stach pop #Brings back the most recent one.
git stach apply #Brings the most recent one without removing it from the list.
git stach list #List all saved staches.
git stach drop #Clear all stach list.
```

Undo the changes of the last comment creating a new one:
```sh
git revert
```

Change the base of the feature branch:
```sh
git rebase
```
Basically merge branches without needing to commit.

***
# First time in git:

```sh
git config --global user.email "your@example.com"
git congig --global user.name "Your Name"
```

```sh
git config --local ...
```

# Git and GitHub Setup Guide:

Connecting a computer to GitHub takes one setup per machine (an SSH key), then six commands for each new project.

***
## One-time setup per computer

Do this once on each machine. Git tracks versions locally, GitHub hosts a copy online, and SSH proves to GitHub who you are without sending a password.

1. **Install Git and tools.** On Arch Linux:

```bash
sudo pacman -S --needed git openssh wl-clipboard
```

2. **Tell Git who you are.** The name and email label every commit. They do not log you in, and they are visible in public repos.

3. **Tell Git who you are.** The name and email label every commit. They do not log you in, and they are visible in public repos.

```bash
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR_EMAIL"
git config --global init.defaultBranch main
```

3. **Check for an existing key**, so you never overwrite one:

```bash
ls -al ~/.ssh
```

4. **Create an SSH key pair.** Press Enter to accept the default path and set a passphrase. The passphrase encrypts the private key on disk.

```bash
ssh-keygen -t ed25519 -C "YOUR_EMAIL"
```

5. **Load the key into the SSH agent.** The agent keeps the unlocked key in memory so you type the passphrase once per session. `eval` applies the agent's environment variables to the current shell, so a new terminal needs it again unless you automate it.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

6. **Copy the public key**, the file ending in `.pub`. Never share the file without `.pub`.

```bash
cat ~/.ssh/id_ed25519.pub
```

7. **Register it on GitHub.** Open Settings, then SSH and GPG keys, then New SSH key. Set the type to Authentication Key, paste the whole one-line key, and save. Check that the fingerprint GitHub shows matches the one `ssh-add -l` prints.

8. **Test the connection.** The user is always `git`, not your username.

```bash
ssh -T git@github.com
```

Success prints `Hi YOUR_USERNAME! You've successfully authenticated, but GitHub does not provide shell access.` The no-shell part is normal.

## Each new project

Repeat these steps for every project. The SSH key from the setup is reused, so none of this touches authentication again.

1. **Create an empty repo on GitHub.** Leave the README, license and .gitignore options off when the code already exists on your computer. Copy the SSH URL, which looks like `git@github.com:USERNAME/REPO.git`.
2. **Initialize Git in the project folder.**

```bash
cd /path/to/project
git init
```

3. **Create a**`.gitignore` **before the first commit.** List anything that must not be uploaded, such as `.env`, API keys, passwords and `node_modules/`. It only affects files Git is not tracking yet.

4. **Stage and review.** `git add` copies a snapshot of the files into the staging area. `git status` shows exactly what will be committed.

```bash
git add .
git status
```

5. **Commit.** This saves the staged snapshot to local history.

```bash
git commit -m "Initial commit"
```

6. **Name the remote and push.** `origin` is only a nickname for the URL. The `-u` flag links local `main` to `origin/main`, so later `git push` and `git pull` need no arguments.

```bash
git remote add origin git@github.com:USERNAME/REPO.git
git push -u origin main
```

|   |   |
|---|---|
|Command|What it does|
|`git init`|Creates the hidden `.git/` folder, Git's database|
|`git add`|Stages a snapshot of files for the next commit|
|`git commit`|Saves the staged snapshot to local history|
|`git remote add`|Gives the GitHub URL a short name|
|`git push -u`|Uploads `main` and sets it to track `origin/main`|

Two variations:

- **Repo already exists on GitHub:** run `git clone git@github.com:USERNAME/REPO.git`, copy your code in, then add, commit and push.
- **Push rejected as non-fast-forward or fetch first:** GitHub has commits you lack, often a README made on the website. Run `git pull --rebase origin main`, then push again.

## Daily routine

After the first push, the loop is the same every working session.

1. `git pull` to fetch and merge changes made elsewhere.
2. Edit your code.
3. `git status` and `git diff` to see what changed.
4. `git add FILE` to stage only what belongs in this commit.
5. `git commit -m "Explain the change"` to save it locally.
6. `git push` to upload.

Write commit messages that say why the change was made. Small, focused commits are easier to review and to undo. For parallel work, create a branch with `git switch -c NAME`, merge it back when it is done, and push the branch with `git push -u origin NAME`.

## How it works underneath

Both Git and SSH rest on cryptographic hashing and, for SSH, on elliptic-curve mathematics.

### Git: content-addressed storage

Git names every object by a hash of its type, size and content. By default the hash is SHA-1; repositories can opt into SHA-256.
$$\text{ID} = \mathrm{SHA1}(\text{"blob "} \,\Vert\, \text{size} \,\Vert\, \texttt{\textbackslash 0} \,\Vert\, \text{content})$$
Change one byte of a file and its ID changes completely. There are three main object types:

- **blob:** the contents of one file.
- **tree:** a folder, listing names and the IDs of the blobs and trees inside it.
- **commit:** a pointer to one tree, plus its parent commit IDs, author, time and message.

Because a commit's ID includes its parents' IDs, the commits form a directed acyclic graph. Rewriting an old commit changes the ID of every commit after it, which is why shared history is not rewritten casually. A branch is only a named pointer to one commit, and `git push` uploads the objects the remote lacks and moves its pointer.

### SSH: proving identity with Ed25519

Ed25519 works on a twisted Edwards curve over the integers modulo a prime $p$:
$$-x^2 + y^2 = 1 + d\,x^2 y^2 \pmod p, \qquad p = 2^{255} - 19$$
`ssh-keygen` draws 32 random bytes from the operating system, hashes them with SHA-512, and clamps part of the result into a secret scalar $a$. The public key is that scalar times $a$ fixed base point $B$, meaning $B$ added to itself $a$ times:
$$A = aB$$
Computing $A$ is fast. Recovering $a$ from $A$ is the elliptic-curve discrete logarithm problem, which is believed infeasible on classical computers. A signature on a message $M$ uses a secret one-time number $r$, derived by hashing from the key and $M$:
$$R = rB, \qquad S = r + H(R, A, M)\,a \pmod L$$
Here $H$ is SHA-512 and $L$ is the order of $B$. The verifier needs only $A$, $R$, $S$ and $M$, and checks:
$$SB = R + H(R, A, M)\,A$$
This holds because multiplying the equation for $S$ by $B$ gives $r*B$ + $H*a*B$, which is $R + H*A$. The secret a never leaves your machine.

### The login handshake

1. The client and GitHub run a key exchange. Your own debug log showed `mlkem768x25519-sha256`, a hybrid of the post-quantum ML-KEM-768 and classical X25519, which sets up a shared encrypted channel.
2. GitHub proves its identity with its Ed25519 host key. Your client compares it with the copy saved in `~/.ssh/known_hosts` and printed `Host 'github.com' is known and matches`.
3. Your client offers the public key ("Offering public key" in the log). GitHub checks whether any account has registered it.
4. If it has, your client signs data tied to this session with the private key, and GitHub verifies the signature with your public key.

The private key is never sent. The passphrase only encrypts the private key file on your disk, so a stolen copy of the file is not enough on its own.

## Errors and how to read them

Every error below points at one layer: the remote URL, the local key and agent, or the key's registration on GitHub. For SSH problems, run `ssh -vT git@github.com` first and read the identity and `Offering public key` lines.

|   |   |   |
|---|---|---|
|Symptom|Cause|Fix|
|`Password authentication is not supported for Git operations`|The remote is an `https://` URL, and GitHub no longer accepts account passwords for Git over HTTPS|`git remote set-url origin git@github.com:USER/REPO.git`, or use a personal access token|
|`Permission denied (publickey)` and the log shows `Offering public key` followed by another `Authentications that can continue` line|The key reached GitHub, but it is not registered on that account|Add the `.pub` line under Settings, SSH and GPG keys as an Authentication Key, and compare the fingerprint|
|`no such identity` or the key is never offered|SSH cannot find the file, often a non-default name|Use the default name, or set `IdentityFile` in `~/.ssh/config`|
|`Could not open a connection to your authentication agent`|The agent is not running in this terminal|`eval "$(ssh-agent -s)"`, then `ssh-add ~/.ssh/id_ed25519`|
|`UNPROTECTED PRIVATE KEY FILE`|The private key is readable by other users|`chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/id_ed25519`|
|`rejected (non-fast-forward)` or `fetch first`|GitHub has commits your computer lacks|`git pull --rebase origin main`, then `git push`|
|`zsh: no such user or named directory: .ssh`|A typo, `~.ssh` instead of `~/.ssh`|Type the slash after the tilde|

Why `Permission denied (publickey)` meant the key was missing on GitHub: authentication has two steps. The server first checks that an offered public key is registered. Only then does it ask the client to sign a challenge. The log never reached the signing step, so the local key and agent were fine. Registering the key was the missing piece.

## Resources

The videos were picked from their listings and descriptions; I have not watched them.

|   |   |
|---|---|
|Resource|What it covers|
|[freeCodeCamp: Git and GitHub crash course](https://www.freecodecamp.org/news/git-and-github-crash-course-for-beginners/)|About one hour, Git versus GitHub and the core commands|
|[SuperSimpleDev: Git and GitHub, part 2](https://classcentral.com/classroom/youtube-git-and-github-0-experience-to-professional-in-1-tutorial-part-2-108806)|Push, pull, practice scenarios and SSH keys (the SSH chapters cover Mac and Windows, so use the Linux steps above)|
|[Net Ninja: Git and GitHub for beginners](https://classcentral.com/course/youtube-git-github-tutorial-for-beginners-45770)|How Git works, staging, branches, merge conflicts, forking|
|[Tech With Tim: Git fundamentals in depth](https://classcentral.com/classroom/youtube-git-tutorial-for-beginners-git-github-fundamentals-in-depth-117096)|Longer walkthrough of the fundamentals|
|[GitHub docs: generating an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)|The official key and agent steps|
|[GitHub docs: about remote repositories](https://docs.github.com/en/get-started/git-basics/about-remote-repositories)|HTTPS versus SSH remote URLs|
|[Pro Git book](https://git-scm.com/book)|Free; the Git Internals chapter explains blobs, trees and commits|
|[Learn Git Branching](https://learngitbranching.js.org)|Interactive, visual branching practice|
|[RFC 8032](https://www.rfc-editor.org/rfc/rfc8032)|The Ed25519 specification, including the signing math|

For any command, `git help COMMAND` or `man git-COMMAND` opens its manual page.

Next step to learn: branches, pull requests and `git rebase`, which most team projects use daily.