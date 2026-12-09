**ABC Music Notation** is a format for specifying sheet music using only a string of characters

# Syntax:
```
X: <Referenc Number> (not used anymore)
T: <The title>
C: <The Composer>
S: <The source>
M: <The meter>
L: <Unit note length> (optional)
D: <Discography>
F: <Source Link>
K: <The Key>
V: <Variable> (optional)
[V:<Variable Name]
<The Notes>
W: <The line>~<The lyrics>
```


Ex:
```abc
X:1
T:My new tune
C: Chris Walshaw
M: 4/4
K: C
%%MIDI program 45
CCC|

```

Ex: 2
```abc
X:1
T:My new tune
C: Chris Walshaw
M: 4/4
K: C
V:Guitar
V:Bass
[V:Bass]
%%MIDI program 1
C D E F G A B c :|
[V:Guitar]
%%MIDI program 25
c B A G F E D C :|
W: 1~Bla
W: 2~Bla
```

The "X" and the T" tells the software that the tune has started
The "K tells the software that the tune is end
The key feels the "x" and the "T"
We use letters to represent notes.
Capital letters to major notes and normal letters to minimum notes
' is used to put things up
, is used to put things up
The number of to the number tells to the note the time of it
Things together turn into a same bean
(n° make triplets
C/3/2C/2 = C>C
_ is a b note
^ is a sustained note
| make a break
: make a repeat
\ put the down line together with the current
By adding V you can set double songs at the same time
`%%` MIDI program set the instrument
% make comments
"" split out the note
[] to press things at once
() make tides
{} make grace notes
~ note n° and an delay to the next note