---
tags:
  - Terminal
ImgUrl: https://compras.wiki.ufsc.br/images/9/95/Search.png
---
# Introduction:
Before we talk about the search commands, it's crucial to understand the notation behind it.

In 1950, on first years of computing, a mathematician called Stephen Kleene have described the most important String-searching algorithms for Unix-like operating systems, the **Regular Expression**, while studying models of neural networks.

And this will be the main thing for us in here.

***
## Regular Expression:
Also called **Regex** or **RE**, consist of a character sequences that help to locate and modify a corresponding sequence of string characters.


> [!quote] LPIC-1 Reference
> [String-searching algorithms are widely used by several data-processing tasks, so much that Unix-like operating systems have their own ubiquitous implementation: _Regular expressions_, often abbreviated to _REs_. Regular expressions consist of character sequences that make up a generic pattern used to locate and sometimes modify a corresponding sequence in a larger string of characters.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=String,characters%2E)



***
# find:
**The file pattern Finder:**

***
## Introduction:
This command is used to search files inside your system.

The syntax for find is:
 ```sh
 find STARTING_PATH OPTIONS EXPRESSION
 ```

> [!example]
>```sh
> find IT/ -name Search\ Files.md
>```

***
## Options:
There are some options to help out the search.

> [!summary]
># [[#`-name`|Search by name:]]
># [[#`-type`|Search by type:]]
># [[#`-iname`|Search by name, case insensitive:]]
># [[#`-not`|Doesn't match:]]
># [[#`-maxdeth N`|Define max deth:]]
># [[#`-mtime`|Search by modification time:]]
># [[#`-size`|Search by size:]]
># [[#`-exec`|Execute a command simultaneously:]]
># [[#`-delete`|Delete the match:]]
># [[#`-print`|Print match conditions:]]
># [[#`-print0`|Produces filenames separated by a null character:]]

### `-name`:
**Search based on the name:**

> [!example]
>```sh
> find . -name "myfile.txt"
>```

***
### `-type`:
**Search based on the type.**

> [!example]
>```sh
>find -type f -name "example" 
>```

- f => File
- d => Directory
- l => Symbolic Link

***
### `-iname`:
**Search by name, case insensitive.**

> [!example]
>```sh
>find -iname MYFILE.txt
>```

***
### `-not`:
**Return the results that does not match:**

> [!example]
>```sh
>find -not -name example.txt 
>```

***
### `-maxdeth N`:
**Define the max directory search deth.**

>[!example]
>```sh
>find -name example.txt -maxdeth 2
>```

***
### `-mtime`:
**Search by modification time.**

> [!example]
>```sh
>find -name example.txt -mtime 7 
>```

***
### `-size`:
**Search by size.**

> [!example]
>```sh
>find -name example.txt -size +2G 
>```

***
### `-exec`:
**Execute a command simultaneously.**

> [!example]
>```sh
>find -name "example.txt" -exec chmod 644 '{}' \; 
>```

***
### `-delete`:
**Delete the matches.**

> [!example]
>```sh
> find -name example.txt -delete
>```

***
### `-print`:
**Print the match conditions.**

> [!example]
>```sh
> find -type f; -print
>```

***
### `-print0`:
 **Produces filenames separated by a null character.**
 
> [!example]
>```sh
> find -name "*.txt" -print0 
>```

***
## Exercises:

***
# grep:
**The text pattern finder**

Comes from `g/re/p` with *re* being a Regular Expression.

The syntax for grep is:
 ```sh
grep <PATTERN> <FILE>
 ```
 
> [!example]
>```sh
>grep grep IT/Software/Terminal/Terminal.md 
>```


***
## Introduction:
This command is used to search the content *inside* specified files.

> [!example]
> ```sh
> grep grep: Search\ Files.md
> ```

***
## Options:
There are some options that allow user to enrich it search:

> [!summary]
> # [[Search Files#-i or --case-insensitive|Ignore case:]]
># [[Search Files#-v or --invert-match|Don't Match:]]
># [[Search Files#-c or --count|Count Matches:]]
># [[Search Files#-f `file` or --file=`file´`|File Name:]]
># [[Search Files#-H or --with-filename|Add Filename:]]
># [[Search Files#-H or --with-filename|Name of the file for each line:]]
># [[Search Files#-n or --line-number|Number of the line:]]
># [[Search Files#-z or --null-data|Read null characters:]]
># [[Search Files#-1|One line after and before:]]
># [[Search Files#-E|Extra Features:]]

***
### `-i` or `--ignore-case`:
**-i => Case insensitive:**

> [!example]
> ```sh
>grep -i GREP Search\ Files.md
> ```

***
### `-v` or `--invert-match`:
**-v => Not Matching:**

> [!example]
> ```sh
> grep -v grep IT/Software/Terminal/Search\ Files.md
> ```

***
### `-c` or `--count`:
**Count Match Times:**
Display only the total count for how many times it matches

> [!example]
> ```sh
>grep -c grep IT/Software/Terminal/Search\ Files.md
>```

***
### `-f` file or `--file=` file:
**Indicate the file containing the RE.**

> [!example]
> ```sh
>grep -f Search\ Files.md Search\ Files.md
>```


***
### `-H` or `--with-filename`:
**Prints also the name of the file containing the line.**

> [!example]
> ```sh
>grep -H filename Search\ Files.md
>```

***
### `-n` or `--line-number`:
**Number of the line.**

> [!example]
> ```sh
>grep -n "line-numeber" IT/Software/Terminal/Search\ Files.md
> ```

### `-z` or `--null-data`:
**Read Null Characters.**
Used with `find -print0`.

> [!example]
> ```sh
>grep -z
> ```

***
### `-1`:
**One line before, one line after.**

> [!example]
> ```sh
>grep -1 One IT/Software/Terminal/Search\ Files.md
> ```

***
### `-E`:
**Read as ERE.**

> [!example]
> ```sh
> grep -E '^[[:blank:]]*(#|$)' config/server.conf
> ```
>```sh
>egrep '^[[:blank:]]*(#|$)' config/server.conf
>```

needed to use some operators:
- `(  |  )`

***
### `-r`:
**Find files with match:**

> [!example]
>```sh
> grep -r grep IT/Software/Terminal
>```

***
## `-l`:
**Print just the file:**

> [!example]
> ```sh
> grep -rl "grep" IT/Software/Terminal
> ```

## `-o`:
**Print only matched part.**
Don't print the hole line:

> [!example]
> ```sh
>grep -oE '^#' IT/Software/Terminal/Search\ Files.md
> ```

## `-P`:
Turns on [PCRE](https://www.pcre.org/).

> [!example]
> ```sh
>grep -P 
> ```

**PCRE** stands for **Perl Compatible Regular Expressions**. It's a regex library, and `grep -P` tells GNU grep to read your pattern in Perl's regex syntax instead of grep's default syntax.

Perl's regex dialect became popular because it was much more powerful than the old POSIX regexes (`grep` basic, `grep -E` extended). In 1997 Philip Hazel wrote a C library that copied Perl's syntax so other programs could use it, and it's still maintained today as PCRE2. Many tools use it or something very close to it, including PHP, nginx, Apache, and R. Python's `re` and JavaScript regexes are similar in spirit.

**What it adds over**   `-E`

| Feature      | Example          | Meaning                                                                |
| ------------ | ---------------- | ---------------------------------------------------------------------- |
| Shortcuts    | `\d`, `\w`, `\s` | digit, word character, whitespace (`-E` needs `[0-9]`, `[[:alnum:]_]`) |
| `\K`         | `user \K\w+`     | "forget everything matched so far", so `-o` prints only what follows   |
| Lookahead    | `\d+(?=ms)`      | match digits only if `ms` follows, without including `ms`              |
| Lookbehind   | `(?<=\$)\d+`     | match digits only if a `$` comes before them                           |
| Non-greedy   | `".+?"`          | match as little as possible                                            |
| Inline flags | `(?i)error`      | case-insensitive from this point on                                    |
It follows the [[Search Files#Regular expressions|Regular Expression notation]].
Ex:
- [[Search Files#Quantifiers|Quantifiers]]
- [[Search Files#Bounds|Bounds]]

### \d
Only lines with digits:

> [!example]
> ```sh
> grep -P '\d' IT/Software/Terminal/Search\ Files.md
> ```

Similar to use a \[0-9] range:

> [!example]
> ```sh
> grep -E '[0-9]' IT/Software/Terminal/Search\ Files.md
> ```

***
### \D
Non-digits:

> [!example]
> ```sh
> grep -P '\D'
> ```

Similar to use a `-v` option with a \[:digit:] range:

> [!example]
> ```sh
> grep -vE '[[:digit:]]'
>```

***
### \w
Word character:

> [!example]
> ```sh
> grep -P '\w' IT/Software/Terminal/Search\ Files.md
>```

Similar to use a \[:alpha:] range:

> [!example] 
> ```sh
> grep -E '[[:alpha:]]' IT/Software/Terminal/Search\ Files.md
> ```

***
### \W
Non word characte:

> [!example]
> ```sh
> grep -P '\W'
>```

Similar to use the option `-v` with the \[:alpha:] range:

> [!example]
> ```sh
> grep -vE '[[:alpha:]]'
>```

***
### \s
White space:

> [!example]
> ```sh
> grep -P '\s'
>```

***
### \S:
Non-white space:

> [!example] 
> ```sh
> grep -P '\S'
>```

***
### \K
Everything matched before is discarded from the final match.

> [!example]
> ```sh
> grep -P '\w\K\d' IT/Software/Terminal/Search\ Files.md
>```

***
### \b
Word boundary:

> [!example]
> ```sh
>grep -P '\bcat\b'
> ```
> Find the word cat as an independent word.

***
### \A
Beginning of the entire subject:

> [!example]
> ```sh
> grep -P '\A'
>```

***
### \z
Absolute end of the subject

> [!example]
> ```sh
> grep -P '\z'
>```

***
### ^
Negates the character class.

***
## Examples:

> [!example]
>Show `config/server.conf` without comment lines (starting with `#`) and without blank lines. Watch out for comments that are indented.
>```sh
> grep -Ev '^[[:blank:]]*(#|$)' config/server.conf 
> ```
>[[Excalidraw/grep4.excalidraw|Excalidraw]]
> ![[grep1.excalidraw]]
>
>Extract **only the IP addresses** (nothing else on the line) from `logs/access.log`, then count how many **different** IPs there are.
>```sh
>grep -oE '^[0-9]+\.[0-9]*\.[0-9]*\.[0-9]+' logs/access.log | sort -u | wc -l
>```
>[[grep2.excalidraw|Excalidraw]]
>![[grep2.excalidraw]]
>
>In `app.log`, find the usernames from the "Failed login" lines and show how many failures each user had.
>```sh
>grep -oP 'Failed login for user \K\w+' logs/app.log | sort | uniq -c
>```
>[[grep3.excalidraw|Excalidraw]]
>![[grep3.excalidraw]]
>
>From `app.log`, extract only the numbers that precede `ms` (the request durations), then show only the durations **greater than 1000**. Try a `grep -P` approach.
>```sh
>grep -oP '\d+(?=ms)' logs/app.log | awk '$1 > 1000'
>```
>[[grep4.excalidraw|Excalidraw]]
>![[grep4.excalidraw]]



***
# sed:
**The stream editor**

[gnu](https://www.gnu.org/software/sed/manual/sed.html)

Don't mix with [[Environment Variables#`set`|set.]]

The syntax for seed is:
```sh
sed OPTION FILE/COMMAND EXPRESSION FILS
```

> [!example]
>```sh
>sed  -ne /^grep/p IT/Software/Terminal/Search\ Files.md
>```

***
## Introduction:
Used to modify text-based data *inside* specified files. in a non-interactive way.

***
## Options:

> [!summary] 
># [[Search Files#-f SCRIPT|Execute file.sh]] 
># [[Search Files#-e COMMAND|Execute command]]
># [[Search Files#/d|Delete:]]
># [[Search Files#-n|No output:]]
># [[Search Files#/p|Print:]]
># [[Search Files#s/|Swap:]]
># [[Search Files#-i|Change original file:]]
># [[Search Files#n°/|Number of the line:]]
># [[Search Files#/c|Change/Replace Line:]]
># [[Search Files#/g|Make Change to All Matches:]]
># [[Search Files#-a TEXT|Copies to a new line after match:]]
># [[Search Files#-r FILE|Copies file content to a new line after match:]]

***
### `-f` SCRIPT:
**Run File Instruction:**
This option execute the instructions inside a .sh file into the other one:

> [!example]
>```sh
>sed -f exec.sh Search\ Files.md
>```

***
### `-e` COMMAND:
**Execute command:**
This option runs the given command:

> [!example]
> ```sh
> factor `seq 12` | sed -e "/^2/d"
>```

What's strange in here is that it is possible to to run a command without this option.
The thing in using `-e` option is, when mixing with other instruction (other commands or  `-f` command), you specify the specified command.

***
### `/d`:
**Delete:**
Remove the match from the output.

> [!example]
>```sh
>factor `seq 12` | sed /2/d
>```

***
### `-n`:
**Just Given Output:**
This option will just output just what's given behind `//p`.

> [!example]
>```sh
>factor `seq 12` | sed -n /2/p 
>```

***
### `/p`:
**Print:**
This option prints the output inside `//`.

> [!example]
> ```sh
> factor `seq 12` | sed -n /2/p 
> ```

***
### `s/`:
**Swap:**
This option swap the matched output to the new input.

`s/FIND/REPLACE/`

> [!example]
> ```sh
> factor `seq 12` | sed -n s/2/BANANA/p
>```

***
### `-i`:
**Change in Original File:**
This option save the output on the original file.

> [!example]
> ```sh
> sed -i. backup s/cat/dog/ example.txt
> ```
>The `. backup` generate a backup file to the original file before the modification.

***
### `n°/`:
**Number of line:**
This option set the number of the line you want to manipulate.

> [!example]
> ```sh
> factor `seq 12` | sed "1,4d"
>```

***
### // :
**Used to select REs:**

> [!example]
>```sh
> factor `seq 12`| sed -e "/:.*2.*/c REMOVED"
>```

***
### / :
**Avoid character.**

> [!example]
>```sh
>  
>```

***
### , :
**Set a range.**

> [!example]
>```sh
> 
>```

***
### ; :
**Separate options.**

> [!example]
>```sh
> 
>```

***
### "" :
**Any option inside it.**

> [!example]
>```sh
> 
>```

***
### `/c`:
**Change:**
This option us used to change the hole line to the output.

> [!example]
>```sh
>factor `seq 12` | sed -e "/:.*2.*/c REMOVED"
>```

***
### `/g`:
**Change in all matches:**

This option is useful when you want to make the same change to all occurrences or matches.

> [!example]
>```sh
>factor `seq 12` | sed -e s/2/Brh/g
>```

***
### `-a` TEXT:
**Insert Text:**
This command takes TEXT and insert it to a new line, after the line match.

> [!example]
> ```sh
> factor `seq 12` | sed -e "/2/a LALALA"
> ```

***
### `-r` FILE:
**Insert File:**
This command is used to insert a hole file content after the line match.

> [!example]
> ```sh
> factor `seq 12` | sed "/12/r Search\ Files.md" 
>```

***
### `-w`:
**Append the line to the file:**

> [!example]
>```sh
> 
>```

***
## Examples:


> [!example]
>``` sh
> sed -ne '1s/^"//;1s/","/\n/g;1s/"$//p'
>```
>  [[sed.excalidraw]]
>![[sed.excalidraw]]
>```sh
>
>```

***
# Advanced File Search Syntax:
While using the terminal is crucial to know advanced search methods to develop faster and more efficient ways.

One of the most needed things on computing is a notation of how to search and modify a sequence of characters. 

With that in mind, in 1950 a mathematician called Stephen Kleene describes what's a **Regular Expression** while studying models of neural networks.

So, in 1968 Ken Thompson publishes a method to compile regex[^1] for fast searching, and uses regex  in editors.

In 1970, Unix `ed`, `grep`, `sed` and `awk` spread it; the name `grep` comes from the `ed` command `g/re/p`.

In 1987 Perl appears and greatly expands the syntax.

In 1992 POSIX.2[^2] standardizes BRE[^3] and ERE[^4]. 

In 1999 ECMAScrpit[^5] 3 adds regex to JavaScript standard.

In 2015 PCRE2[^6] is releaseased.


> [!tip] Key concepts on advanced search:
> # [[#Regular expressions]]:
> **REs** are the Unix ubiquitous string-searching algorithm.
> 
> Divided into two:
> - [[#Basic REs]]
> - [[#Extended REs]]
> # [[#Atoms]]:
> The basic element of a RE, is just a character that may or may not have special meaning.
> 
>The main ones are:
>- .
>- ^
>- $
># [[#Globbing]]:

***
## Regular expressions:
Also called **Regex**, is the language used by Unix-like systems to locate and modify a specific sequence of characters inside files.

Created in 1950 by a mathematician called Stephen Kleene while studying models of neural networks.

### How it works

A regex engine reads your pattern, builds an internal machine and runs the text through it.

**Theory.** Strict regular expressions combine three operations: concatenation (`ab`), union (`a|b`) and repetition (`a*`). Kleene's theorem says they describe exactly the languages that finite automata recognize.

**Example.** For `ab*c`, the automaton has these states:

1. Start: reading `a` goes to state 2.
2. Reading `b` stays in state 2; reading `c` goes to state 3.
3. Match found.

**Engine types**

- **Automaton (DFA[^8]/NFA[^9]):** follows all possibilities without rewinding, so time grows linearly with the text. Examples: Rust regex, RE2.
- **Backtracking:** tries one path and rewinds on failure. It supports more features but can take exponential time. Examples: PCRE, Perl, JavaScript.

**Main uses:** searching (`grep`), replacing (`sed`), extracting fields (`awk`) and validating input.

***
## Notation

The table uses ERE, the flavor of `grep -E`.

|   |   |   |   |
|---|---|---|---|
|Symbol|Meaning|Example|Matches|
|`.`|any character|`c.t`|cat, cut|
|`^`|start of line|`^a`|a line starting with a|
|`$`|end of line|`a$`|a line ending with a|
|`*`|0 or more|`ab*`|a, ab, abbb|
|`+`|1 or more|`ab+`|ab, abbb|
|`?`|0 or 1|`colou?r`|color, colour|
|`{n,m}`|n to m times|`a{2,3}`|aa, aaa|
|`[...]`|one of the set|`[abc]`|a, b, c|
|`[^...]`|one not in the set|`[^0-9]`|a non-digit|
|`(...)`|group|`(ab)+`|ab, abab|
|`a\|b`|either side|`cat\|dog`|cat, dog|
|`\`|literal symbol|`\.`|a dot|

**Character classes** go inside brackets: `[[:digit:]]`, `[[:alpha:]]`, `[[:alnum:]]`, `[[:space:]]`.

**Differences between flavors**

- **BRE:** write `\(...\)` and `\{n,m\}`. GNU tools also accept `\+`, `\?` and `\|`.
- **PCRE and ECMAScript:** add `\d`, lazy quantifiers like `*?` and lookaheads `(?=...)`.

**Worked example:** find dates such as 2026-12-08.

```bash
grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' notes.txt
```

`[0-9]{4}` matches four digits (the year), each `-` is literal, and `[0-9]{2}` matches two digits. It checks the shape only, so 2026-99-99 also matches.

[Regular Expression](https://swtch.com/~rsc/regexp/regexp1.html)

> [!quote] LPIC-1 Reference:
> [String-searching algorithms are widely used by several data-processing tasks, so much that Unix- like operating systems have their own ubiquitous implementation: Regular expressions, often abbreviated to REs.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=String,REs%2E)

>[!example] Have the ability to:
• Write parsing rules to requests in HTTP servers, nginx in particular.
• Write scripts that convert text-based datasets to another format.
• Search for occurrences of interest in journal entries or documents.
• Filter markup documents, keeping semantic content.

As defined by POSIX, there are two forms of regular expressions.

Most text related programs in any conventional Linux distribution support both forms, so it's important to be used on both.

> [!tip] The two types of REs:
> # [[#Basic REs]]:
> More simple and limited, but can use some **Extended REs** by adding specific elements.
> # [[#Extended REs]]:
> More complex and with more delimiters.

***
### Basic REs:
Use **Extend REs** by adding some `\`.

***
#### Quantifiers:
**Adjust the reach of an atom.**

>[!quote] LPIC-1 Reference
>[Atom quantifiers define atom sequences, that is, matches occur when a contiguous repetition for the atom is found in the string.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=Atom%20quantifiers%20define%20atom%20sequences%2C%20that%20is%2C%20matches%20occur%20when%20a%20contiguous%20repetition%20for%20the%20atom%20is%20found%20in%20the%20string%2E)

> [!tip]
> # *
> Occurs zero or more times.
> # \\+
> One or more in sequence.
> # \\?
> Once or never.

***
#### Bounds:


> [!quote]
> [A _bound_ is an atom quantifier that, as the name implies, allows a user to specify precise quantity boundaries for an atom.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=A%20bound%20is%20an%20atom%20quantifier%20that%2C%20as%20the%20name%20implies%2C%20allows%20a%20user%20to%20specify%20precise%20quantity%20boundaries%20for%20an%20atom%2E)


> [!tip]
> # \\{i\\}
>Matches i number of times.
># \\{i, \\}
>At least i number of times.
># \\{i,j\\}
>Matches i to j number of times.

***
#### Branches:

> [!quote]
>[Branches are separated by | and the combined regular expression will match anything that corresponds to any of the branches.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=Branches%20are%20separated%20by%20%7C%20and%20the%20combined%20regular%20expression%20will%20match%20anything%20that%20corresponds%20to%20any%20of%20the%20branches%2E)

> [!tip]
># \\|
>Divide into two options.

***
#### Back Reference:

> [!quote]
> [An extended regular expression enclosed in `()` can be used in a _back reference_.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=An%20extended%20regular%20expression%20enclosed%20in%20%28%29%20can%20be%20used%20in%20a%20back%20reference%2E)

> [!tip]
> # \\(\\)\N
> Match any RE inside () that repeats at N times.

***
### Extended REs:

***
#### Quantifiers:

> [!tip]
> # *
> Occurs zero or more times.
> # +
> One or more in sequence.
> # ?
> Once or never.

***
#### Bounds:

> [!tip]
># {i}
> Mathces i number of times.
># {i, }
>At least i number of times.
># {i,j}
> Matches i to j number of times.

***
#### Branches:

> [!tip]
> # |
> Divide into two options.

***
#### Back Reference:

> [!tip]
> # ()\N
> Match any RE inside () that repeats at N times.

***
## Atoms:
**The simplest regular expression contains at least one atom.** 

Is an element of a **RE** that set a specified character.

Most ordinary characters are unambiguous, they retain their literal meaning, while others have special meaning:

> [!tip]
>  # . 
**Any character.**
>
># ^
>**Beginning of the line.**
>
># $
>**End of the line.**
>
># []
>**Any single character inside it.**

***
### Special characters:
**The** `[]` **define a specific character or set of characters.**
 
> [!quote]
> [A bracket expression usually is just a list of literal characters enclosed by `[]`, making the atom match any single character from the list. For example, the expression `[1b]` can be found in both strings `abcd` and `a1cd`.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=atom%2E-,A,a1cd%2E)

> [!example]
> ```sh
>grep '[02]' Search\ Files.md
> ```
>```sh
>grep '[0-9]' Search\ Files.md
>```

There are also some classes and ranges:

> [!example]
> # [:alnum:]
> Alphanumeric character.
># [:alpha:]
> Alphabetic character.
># [:xdigit:]
> Hexadecimal digit.
> # [:digit:]
> Digits (0-9)
># [:asicii:]
> ASCII character set.
># [:blank:]
> Space or tab.
># [:space:]
>White-space characters:
>- \f =>Form-feed
>- \n => Newline.
>- \r => Carriage Return.
>- \t => Horizontal Tab.
>- \v => Vertical Tab.
># [:cntrl:]
>Control character.
># [:graph:]
>Printable character except space.
># [:lower:]
> Lowercase character.
># [:upper:]
> Uppercase character.
># [:print:]
> Any printable character (less space).
># [:punct:]
> Printable character (including space and alphanumeric characters.)

***
## Globbing:

> [!quote]
> [File globbing is a feature provided by the Unix/Linux shell to represent multiple filenames by using special characters called wildcards.](https://learning.lpi.org/en/learning-materials/101-500/103/103.3/103.3_01/#:~:text=File%20globbing%20is%20a%20feature%20provided%20by%20the%20Unix%2FLinux%20shell%20to%20represent%20multiple%20filenames%20by%20using%20special%20characters%20called%20wildcards%2E)

> [!tip] Wildcards
> # *
>Anything (including nothing).
> # ' ' , " " or ``
> Anything inside is considered REs.
># ?
> Any single character.
># []
> Any character inside here (including ranges).

***
# Footnotes:
[^1]: Regular expression

[^2]: Portable Operating System Interface (X nods from Unix)

[^3]: Basic Regular Expression

[^4]: Extended Regular Expression

[^5]: European Computer Manufactures Association Script

[^6]: Perl Compatible Regular Expression

[^7]:  Deterministic Finite Automation:
	It is defined by five parts: a set of states Q, an alphabet Σ, a transition function δ, a start state q₀ and a set of accepting states F. The key rule is that δ maps (state, character) to exactly one next state:
	$\delta \colon Q \times \Sigma \to Q$

[^8]: Nondeterministic Finite Autimation:
	It has the same five parts, but δ may give several next states, or none. It may also take ε-transitions, which consume no character:
	$\delta \colon Q \times (\sigma \cup \{\varepsilon\}) \to \mathcal{P}(Q)$
	Here P(Q) is the power set, meaning any subset of states. The NFA accepts if some choice of path ends in an accepting state.
