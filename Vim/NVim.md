---
tags:
  - IDE
  - Study
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ficons.iconarchive.com%2Ficons%2Fpapirus-team%2Fpapirus-apps%2F512%2Fnvim-icon.png&f=1&nofb=1&ipt=b2229ab1ffbc3e6b34d32636da0b4e2b09c9cae9b83a64ec6d13d2678f6f20cb&ipo=images
---
nvim is the best text editor and ide.
**an ide, where you can create your own plugins, macros, etc...**

to be a better user of nvim, it's crucial to understand how to use ti:

# First, lets break-out its commands:
:q => quit.
	:q! => quit without saving.
	:qwa => quit and save all tabs.
:w => write.
:x => quit saving only if there's changes.
:! => 
:h => help.
:changes => list all changes.
:$n$d => delete the $n$ line.
	:$x$,$y$d => delete all lines from $x$ to $y$.
	:.,$n$d => delete from the current line to $n$.
:g/{pattern}/{command} => execute the {command} to all {pattern} matches.
	:g/quit/d => delete all lines with "quit"
	:g!/quit/d => delete all lines *without* "quit"
:{range}s/{old}/{new}/{command} => substitute the {old} to the {new} in the given {range} looking at the {command}.
	ex: 
		%s/pattern/select/g => change on all lines the pattern to select on all matches.
		'a,'bs/=\\(<\\)\@!/=>/g => change on the a -> b range all "=" that aren't followed by a ">" to "=>".
	ranges:
		$n$ => line number $n$.
		. => current line.
		$ => last line.
		0 => before the line 1, for commands like :move or :read.
		'a => line of mark a (set it with `ma`).
		'</'> => first/last line of the last visual selection (done manually by selecting with v or v, than pressing $:$ ).
		/foo/ => next line matching foo.
		?foo? => previous line matching foo.
		\\/ => next line matching the last search pattern. 
		\\? => previous line matching the last search pattern.
		\\& => next line matching the last substitute pattern.
	shortcuts:
		% => 1,$
			 * => '<, '>
		offsets:
		it's also possible to add or subtract lines from any address:
		.+3 => 3 lines below the current one.
		$-5 => 5 lines above the last one
		/foo/+1 => the line after the next "foo"
		+3 => short for .+3
	flags:
		g => replace all matches in given lines.
		c => confirm each replacement.
		i => ignore case.
		i => match case.
		n => only count matches, change nothing.
		e => don't show an error if nothing matches.
		p => print the last line changed.
		# => like `p`, with the line number.
		l => like `p`, showing invisible characters as `:list` does.
		& => keep the flags from the previous substitute (must come first).
		r => with `:&` or `:s` without a pattern, use the last search pattern if it's newer.
:bn => go to next buffer.
:bp => go to previous buffer.
:ls => list all buffers.
/{pattern} => search for {pattern} *forwards*.
?{pattern} => search for {pattern} *backwards*
\v{pattern} => *very magic* non-alphanumeric characters ( +  () | {} ) are interpreted as special regex symbols (no escaping needed)

macro operations:
- qa =>record a macro
- q => stop recording the macro.
- @a => run macro.

# Now, lets see its shortcuts:

motions operations:
- **h** => move cursor to left.
- **j** => move cursor to up.
- **k** => move cursor to down.
- **l** => move cursor to right.
- **w** => move one word.
- **e** => move to the end or the word.
- **b** => move one word (or to to the end of the word) backwards.
- **$0$** => goes to the start of the line.
- **$** => goes to the end of the line.
- **f** => move from next occurrence.
- **f** => move from last occurrence.
- **t** => move from after the occurrence forwards.
- **t** => move from before the occurrence backwards.
- **;** => with f and t, moves to the next occurrence forwards.
- **,** => with f and t, moves to the next occurrence backwards.
- **a** => enter the insert mode, before the cursor.
- **i** => enter the insert mode, after the cursor.
- **a** => enter the insert mode on the end of the line.
- **i** => enter the insert mode on the start of the line.
- **{** => move down one paragraph.
- **}** => move up one paragraph.
- **ctrl + u** => move almost a paragraph.
- **gg** => go to the top of the page.
- **g** => go to the end of the page.
- * => highlight all equals.


window operations:
- ctrl + ws => split window
- ctrl +wv => split window vertically.
- ctrl + w( h | j | k | l ) => move cursor to window.
- ctrl + w( h | j | k | l ) => move window to direction.
- zz => center your view.

modify operations.
- gu => uppercase.
- gu => lowercase.
- ctrl + a =>increment. 

zt => move the window to place the cursor at the top.
zb => move the window to place the cursor at the bottom.
zz => quit saving only if there's changes, similar to :x.
zq => quit without saving, similar to :!q.
s => clear and enter the edit mode (substitute)
s => clear the line and enter the edit mode (substitute the line).
cc => change entire line.
c => change til the end of the line.
cw / ce => change to the end of the word.
ciw => change the word.
r => replace.
r => replace until stops (esc).
u => undo.
u => redo.
~=> switch upper case **<->** lowercase.

v => visual mode.
v => visual line.
ctrl + v => visual block.
	wile in visual mode: o => move to top/bottom of the selected area.

y => yoink.
yy | y => yoink the line.
p => paste.

u => undo.
ctrl + r => redo.

\> => move a tab.
# Key Knowledge:

one of the most helpful things to understand is that in vim it's possible to combine multiple commands and shortcuts as u want:
- `y3w` => yoink the next three words from the cursor.
- `yj` => yoink this and the next lines.
- `c$` => clear till the end of the line.
- `vg` => select till the end of the page.
- `ctrl + v i #` => add a **#** on the start of each selected block.
- `ctrl + v i - ` => add a **-** on the start of each selected block.
- `vi(` => selects everything inside ().
- `viw` => selects the word the cursor are in.
- `di{` => delete everything inside a {}.
- `da{` => delete everything including the {}. 
- `yap` => copy the entire paragraph.
- `>4j`=> move the line and the next 4 one tab.
- `v Ctrl + a`=> Increment the selected.

***
# Examples of Usage:

> [!example]
> on this file, substitute all **=** that aren't followed by an **>** to a **=>**:
>  ```vim
:%s/=\(>\)@!/=>/g
>```
>
>on the line, substitute all **"** to a `**`:
>```vim
>:.s/"/**/g
>```
>
>swap the "line" to "block" on each selected lines:
>```vim
>:<','>s/line/block/g
>```
>
>Replace on all selected lines the original text but with **data\[0] ="** after and **";** before:
>```vim
>:'<,'>s/\(\w.*\)/data[0] = "\1";
>```

Character by character:

| Characters    | Meaning                                                                 |
| ------------- | ----------------------------------------------------------------------- |
| `:`           | enter command-line mode                                                 |
| `'<`          | first line of the last visual selection                                 |
| `,`           | separates the start and end of the range                                |
| `'>`          | last line of the last visual selection                                  |
| `s`           | the substitute command                                                  |
| `/`           | opens the **pattern**                                                   |
| `\(`          | start a capture group (a "bag" that remembers what it matched)          |
| `\w`          | one **word character**: a letter, digit or `_` (same as `[0-9A-Za-z_]`) |
| `.`           | any single character                                                    |
| `*`           | zero or more of the previous item (here, of `.`)                        |
| `\)`          | end the capture group                                                   |
| `/`           | closes the pattern and opens the **replacement**                        |
| `data[0] = "` | literal text, inserted as it is                                         |
| `\1`          | the text captured by the first group                                    |
| `";`          | literal text again                                                      |

# Screens:

- a buffer is something that contain text.

- a window contains a buffer, a buffer is some representation of the file in the memory.

# VIm tips:

> [!example]
> ```sh
> nvim .
> ```

> [!example]
> ```vim
> :ex
> ```
