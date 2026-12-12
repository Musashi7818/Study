---
tags:
  - Terminal
ImgUrl: https://compras.wiki.ufsc.br/images/9/95/Search.png
---
# Introduction:
Before we talk about the search commands, it's crucial to understand the notation behind it.

In 1950, on first years of computing, a mathematician called Stephen Kleene have described the most important String-searching algorithms for Unix-like operating systems, the **Regular Expression**, while studying models of neural networks.

Later, on 1970 **Ken Thompson** published a method to compile **Regex**[^1] for fast searching and use it on editors like [[Search Files#grep|grep]], [[Search Files#sed|sed]], ed and awk. 

And this will be the main thing for us in here.

***
## Regular Expression:
Also called **Regex** or **RE**, consist of a character sequences that help to locate and modify a corresponding sequence of string characters.

> [!quote] LPIC-1 Reference
> [String-searching algorithms are widely used by several data-processing tasks, so much that Unix-like operating systems have their own ubiquitous implementation: _Regular expressions_, often abbreviated to _REs_. Regular expressions consist of character sequences that make up a generic pattern used to locate and sometimes modify a corresponding sequence in a larger string of characters.](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/#:~:text=String,characters%2E)

>[!example] Have the ability to:
• Write parsing rules to requests in HTTP servers, nginx in particular.
• Write scripts that convert text-based datasets to another format.
• Search for occurrences of interest in journal entries or documents.
• Filter markup documents, keeping semantic content.

> [!abstract] There's two types of REs:
># [[Search Files#BRE|Basic Regular Expression:]]
> **Also called BRE.**
> The most basic way to search:
> - Ordinary characters.
> - Ranges.
> - Redundancy.
> - Location specify.
># [[Search Files#ERE|Extended Regular Exrpession:]]
>**Also called ERE.**
> - Repetition.
> - Other possible matches.
> - Groups.

Search sources:
- [LPIC-103.7 lesson 1](https://learning.lpi.org/en/learning-materials/101-500/103/103.7/103.7_01/)
- [Switch.com](https://swtch.com/~rsc/regexp/regexp1.html)
- [Opengroup.org](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap09.html)

***
### BRE:
**The most basic form of a RE.**

Is the most basic form or Regex search, in here u search by:
- Using simple strings.
	Ex: BRE
- Using quotation marks, so some special characters will have special meaning:
	Ex: "ab.r"
- Using **\[ ]**  to set ranges:
	Ex: "\[0-9]"
	If there's a ^ inside a range, it select everything that's not inside it.
- Using a \<period>, to use any character except NUL.
	Ex: "B.E"
- Using a \* to define zero or more occurrences.
	Ex: "\[0-9]\*"
- Using a ^ to match only if the RE is on the start of the line.
	Ex "^Search"
- Using a $ to match only if the RE is on the end of the line.
	Ex: "end$"

> [!EXAMPLE] One more thing that is useful for search is the **\<backslash>** which is used as a **escape sequence**, it means that anything before it will be read as literal.
>-  `\[`
>- `\.`
>- `\^`
>- `\$`

> [!faq]
>On 1968 **Ken Thompson** put **RE** into the **QED** editor, ed and grep at **Bell Labs**, in this time he just used `. [ ] * ^ $` as characters with specific search meaning, making every other (except for `\`) as literal.

> [!example] Examples of **BRE** searching:
>Any occurrence of an **IPv4**:
> ```Regex
>"[0-9]\.[0-9]\.[0-9]\.[0-9]."
> ```
>Ending with "**RE**" and any character.
>```Regex
>"RE.$"
>```

This notation was really helpful for Unix ecosystem, being used on tools like ed, grep, sed and awk.

The `grep`comes from the `ed` command `g/re/p`, that is used to **print all occurrences of the given re**.

***
#### Ranges:

> [!example] For help in other types of ranges:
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

***
### ERE:
**All inside BRE, with more.**

By using **BRE** is easy to see that it's quite annoying.
U can't define a minimum and a maximum number of times of match, neither a second option if it don't match.

Because of that, on 1979 Alfred Aho, at Bell Labs, wrote the `egrep` introduction to Regex the `+ ? | ( )` as operators.

> [!faq]
> The `( )` operator used to work as `\( \)` before the **egrep** was created, but all others that come next became useful in **BRE** later with `\`

Some time later the `{m,n}` repetition counts operator were added.

Later on 1992 **POSIX.2** gave it the name of "**Extended Regular Expression**" and finally defined it formally, together with **BRE**.

The meaning of those are:
- \+ => Defines **one or more** matches (can't be 0).
	Ex: "a+"
- ? => Defines **zero or one** matches (nothing more).
	Ex: "a?"
- {n,m} => Define a **maximum** and **minimum** number of matches (skipping n set it as 0, skipping m set n as max and min).
	Ex: "a{2}"
- ( ) => Defines a group.
	Ex: "(ab)"
- | => Defines an option.
	Ex: "a|b"

> [!example] With that is easier to search:
> Any occurrence of an **IPv4**:
> ```regex
>"([0-9].){4}"
> ```
> An date in a **\[dd] \[mm] \[yy]** format:
> ```regex
>"[0-9]{2}-[0-9]{2}-[0-9]{4}"
> ```

All those operators can be used by **BRE** by adding a \ in front of it.

***
## Flags:
**A short option that changes how pattern is matched or results are used.**

Normally each flag has it own meaning on each tools, so the same character can be used for a different purpose depending on were do u use it.

One of the first appears of some tool using a flag is the `QED`[^9] in 1965 who already has combinations of flags:
	`g/regex/command`
	`s/regex/replacemnt/`

It consists basically on a specific **letter** (ex: g) following a **/**:
	/g

There are also some flags that are most common to have the same value:
	/g => Normally apply for all matches "**globally**".
	/p => Normally **prints** the result.
	/s => Normally used to **swap** the match.

But don't consider that it's a global rule, is just a common case. 

In some tools, like `grep`, the options are used instead of flags:
	`grep -i` => Ignore case.
	`grep -v` => Invert match.

The same letter can mean opposite things: Vim's `I` respects case, while GNU `sed`'s `I` ignores it:

| Letter       | Meaning in one tool                            | Meaning in another                                                                     |
| ------------ | ---------------------------------------------- | -------------------------------------------------------------------------------------- |
| `I`          | GNU sed: ignore case                           | Vim: case-sensitive, overriding `ignorecase`                                           |
| `n`          | Vim: only count the matches                    | ed: print the line with its number (suffix); sed uses a plain number for the Nth match |
| `p`          | ed, sed, Vim: print the line                   | Perl: keep `${^PREMATCH}`, `${^MATCH}` and `${^POSTMATCH}`                             |
| `e`          | GNU sed: run the result as a shell command     | Vim: do not report an error when nothing matches                                       |
| `s`          | Perl, JavaScript, PCRE2: `.` matches newline   | ed, sed, Vim: `s` is the substitute command, not a flag                                |
| `x` and `-E` | Perl, PCRE2 `x`: allow whitespace and comments | `grep -E`: use extended regular expressions (ERE)                                      |
| `g`          | sed `s///g`: every match on the line           | sed `g` command: copy the hold space into the pattern space; ed `g/re/p`: every line   |

***
## PCRE:
Stands for **Perl's Compatible Regular Expression.**

Is a C library that implements Perl's regex syntax, so other programs can use it easier.

Created in 1997 by Philip Hazel and is still maintained today as **PCRE2**.

Many tools use it or something very closed to, including PHP, nginx, Apache, and R.

In 1987 Perl appears and greatly expands the syntax.

https://www.perl.org/

***
### Flags:

\d => Digit

\w => Word Character

\s => White space

\b => Word Boundary

```sh
echo "tel 555-1234 ext 42" | grep -oP '\d+'      # 555  1234  42
echo "foo_bar baz-qux"     | grep -oP '\w+'      # foo_bar  baz  qux  (the - splits words, _ does not)
echo "cat concat cat."     | grep -oP '\bcat\b'  # cat  cat  (the "cat" inside "concat" is skipped)
```

### Non-capturing group:

(?:...) => group without saving.

```sh
echo "aca acc" | grep -oP '(?:a|b)(c)\1'     # acc
echo "aca acc" | grep -oP '(a|b)(c)\1'       # aca
```

```sh
echo "the cat cat, a dog dog, the the end" | grep -oP '(?:the|a) (\w+) \1'    # the cat cat   a dog dog
echo ----------------------------------------------------------
echo "the cat cat, a dog dog, a done done, the end end" | grep -oP '(?:the|a) (\w+) \1'    # the cat cat	a dog dog	a done done	 		the end end
echo ----------------------------------------------------------
echo "the cat cat, a dog dog, the the end" | grep -oP '(the|a) (\w+) \1'      # (no output)
```


### Named group:

(?\<year>\\d{4}) => Refer to it by name

### Lazy quantifier:

\*? => Match 0 or more time (as least as possible)
```sh
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.>'
echo ------------------------------------------
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.*>' 
echo ------------------------------------------
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.*?>'
```

+? => Match 1 or more times (as least as possible)
```sh
+? => Match 1 or more times (as least as possible)
```sh
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.>'
echo ------------------------------------------
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.+>' 
echo ------------------------------------------
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.+?>'
```

[[Lazy quantifiers.excalidraw]]
![[Lazy quantifiers.excalidraw|692]]

?? => Match 0 or 1 times, (as least as possible)
```sh
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.>'
echo ------------------------------------------
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.?>' 
echo ------------------------------------------
echo '<> <> <a> <a> <> <a> <aa> <aaa>' | grep -oP '<.??>'
```

### Possessive quantifier:

`*+ ++ ?+` => Never give characters back

### Atomic group:

(?>...) => Once matched, don't backtrack into it

### Lookahead:

`(?=...) (?!...)` Assert what follows, without consuming it

### Lookbehind:

`(?<=...) (?>!...)` assert what precedes

### Inline flags

`(?i)` ignore case from this point

### reset match start:

\K => Don't print what was matched so far.

### Recursion:

`(?R)` => The pattern calls itself.

### Unicode properties:

`\p{L}` => Any letter in any script.

***

**What it adds over**   `-E`

| Feature      | Example          | Meaning                                                                |
| ------------ | ---------------- | ---------------------------------------------------------------------- |
| Shortcuts    | `\d`, `\w`, `\s` | digit, word character, whitespace (`-E` needs `[0-9]`, `[[:alnum:]_]`) |
| `\K`         | `user \K\w+`     | "forget everything matched so far", so `-o` prints only what follows   |
| Lookahead    | `\d+(?=ms)`      | match digits only if `ms` follows, without including `ms`              |
| Lookbehind   | `(?<=\$)\d+`     | match digits only if a `$` comes before them                           |
| Non-greedy   | `".+?"`          | match as little as possible                                            |
| Inline flags | `(?i)error`      | case-insensitive from this point on                                    |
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

In 1999 ECMAScrpit[^3] 3 adds regex to JavaScript standard.

In 2015 PCRE2[^4] is releaseased.

**Engine types**

- **Automaton (DFA[^5]/NFA[^6]):** follows all possibilities without rewinding, so time grows linearly with the text. Examples: Rust regex, RE2.
- **Backtracking:** tries one path and rewinds on failure. It supports more features but can take exponential time. Examples: PCRE, Perl, JavaScript.

- **BRE:** write `\(...\)` and `\{n,m\}`. GNU tools also accept `\+`, `\?` and `\|`.
- **PCRE and ECMAScript:** add `\d`, lazy quantifiers like `*?` and lookaheads `(?=...)`.

***
# Footnotes:
[^1]: Regular expression

[^2]: Portable Operating System Interface (X nods from Unix)

[^3]: European Computer Manufactures Association Script

[^4]: Perl Compatible Regular Expression

[^5]:  Deterministic Finite Automation:
	It is defined by five parts: a set of states Q, an alphabet Σ, a transition function δ, a start state q₀ and a set of accepting states F. The key rule is that δ maps (state, character) to exactly one next state:
	$\delta \colon Q \times \Sigma \to Q$

[^6]: Nondeterministic Finite Autimation:
	It has the same five parts, but δ may give several next states, or none. It may also take ε-transitions, which consume no character:
	$\delta \colon Q \times (\sigma \cup \{\varepsilon\}) \to \mathcal{P}(Q)$
	Here P(Q) is the power set, meaning any subset of states. The NFA accepts if some choice of path ends in an accepting state.

[^7]: Quick EDitor
