## Normal mode

* `dw`: delete the word under the cursor
* `.`: repeat the last chang
* `x`: delete the character under the cursor
* `u`: undo changes
* `dd`: delete lines
* `>G`: increases the indentation from the current line until
the end of the file
* `>{motion}`: Shift {motion} lines one 'shiftwidth' rightwards

| Compound Command | Equivalent in Longhand |
| ------ | ------ |
|    `C`    |   `c$`     |
|    `s`    |   `cl`     |
|    `S`    |   `^C`     |
|    `I`    |   `^i`     |
|    `A`    |   `$a`     |
|    `o`    |   `A<CR>`     |
|    `O`    |   `ko`     |

* `f{char}`: look ahead for the next occurrence of the specified character and then move the cursor directly to it if a match is found.
* `;`: repeat the last search that the f command performed.
