## Bash Overview
Bash is the shell, or command language interpreter, for the GNU and linux operating system. The acronym stands for **‘Bourne-Again SHell’**, a pun on Stephen Bourne, the author of the direct ancestor of the current Unix shell sh, which appeared in the Seventh Edition Bell Labs Research version of Unix.

### Using either nano or **vi** to author simple BASH scripts

Create a new file, filename.sh and open it with vim.

_nano filename.sh_

### **Simple commands in vi:**
i to insert into file<br>
:w to save input made<br>
:q to quit file<br>
ESC to stop input mode<br>

**On the first line specify the interpreter to be used in the code** i.e:<br>
_#!/bin/bash_ <br>
_for i in $(seq 1 10)_<br>
_do_<br>
 _nslookup 10.0.5.$i | grep name_<br>
_done_<br>

### Commands for bash
* **echo** to print a string of text to the screen in file editor:<b>
echo Hello World
* Call the file with the bash command followed by bash name in commandline:<br>
bash filename.sh
* To read the user’s keyboard input, a prompt can be used to ask a question to the user. The user’s input is then saved to a variable name:<br>

To read variable: _read *variable*_<br>
To call variable in text: $*variablename*