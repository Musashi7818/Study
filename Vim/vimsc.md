############
#Shortcuts:#
############

Movements:

i: Enter the Insert mode in the same letter (or on the start of the line if press shift)
a: Enter the Insert mode after the selected letter (or on the last of the lineline if press Shift)
w: Jump to the next thing
b: Jump to the previous thing
0: Jump to the Start of the line
$: Jump to the End of the line
gg: Goes to the top of the page
G: Goes to the end of the page
<<: Move the line, one tab, to the Left.
>>: Move the line, one tab, to the Right
v: Enter the Visual mote (to select things)
ctrl_ o: Enter the Normal mode for 1 command
M: Move to the middle of the line
H: Move to the top of the screen

Editing:

r: Replace the selected letter (or anything if press shift)
o: Enter the Insert mode and insert a new line above (insert up if press shift)
cc: Enter the Insert mode and clear the current line
y: Copy
p: Paste
u: Undo
x: Delete the letter
dd: Delete the line
dw: Delete word (forward)
db: Delete word (backward)
J: Remove the next breack row 
s: Enter the Insert mode removing the selected letter (or the selected line if press shift)

Exiting:
ZZ: Exit without saving if there's no editing
ZQ: Exit without saving any edit

###########
#Commands:#
###########


Normal:
:w - Save the file
:q! - Quit without saving
:wq - Save and exit (always updating file settings)
:x - Exit without saving if there's no editing
:r - Insert a file into the current one
:! - Run terminal commands
:%s/ / /g - Find and replace text
:set number
:set nonu 

Buffers:
:bn - next buffer
:bp - previous buffer
:bd - delete buffer
:b - go to a buffer
:e - Switch to a file on a new buffer
:ls - list buffers
:sp - open file on a new split buffer
:vs - open file on a new split vertical buffer

