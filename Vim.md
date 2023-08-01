## Normal mode

**Operator + Motion = Action**

### Operator

### Motion

### Action (Operator + Motion)

* `b`: words backward.
* `w`: words forward.
* `c`: delete text and start insert.
* `d`: delete text
* `e`: Forward to the end of word.
* `daw`: delete a word.
* `dw`: delete the word under the cursor
* `cw`: delete to the end of the word and then drops us into Insert mode
* `.`: repeat the last chang
* `x`: delete the character under the cursor
* `dd`: delete lines
* `>G`: increases the indentation from the current line until
the end of the file
* `>{motion}`: Shift {motion} lines one 'shiftwidth' rightwards
* `ga`: find out the numeric code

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

Table. Repeatable Actions and How to Reverse Them

| Intent | Act    | Repeat | Reverse|
| ------ | ------ | ------ | ------ |
|  Make a change      |   {edit}     |    `.`    |    `u`    |
|  Scan line for next character     |    `f{char}` / `t{char}`    |    `;`    |   `,`     |
|  Scan line for previous character      |   `F{char}` / `T{char}`     |   `;`     |    `,`    |
|  Scan document for next match      |    /pattern `<CR>`    |    `n`    |    `N`    |
|  Scan document for previous match      |   ?pattern `<CR>`     |   `n`     |    `N`    |
|  Perform substitution      |    :s/target/replacement    |    `&`    |   `u`     |
|  Execute a sequence of changes      |    qx{changes}q    |    `@x`    |    `u`    |

* `*`: execute a search for the word under the cursor at that moment 
* `u`: Undo one change.
* `CTRL-R`: Redo one change which was undone.
* `CTRL-A`: Add count to the number or alphabetic character at or after the cursor
* `CTRL-X`: Substract count from the number or alphabetic character at or after the cursor
* `zz`:  Redraw, line at center of window and put the cursor in the same column.

## Insert mode

* `<C-v>{code}`: Insert any arbitrary character if we know its numeric code.

### Switching mode

* `<Esc>` = `<C-[>`: Switch to Normal mode
* `C-o`: Switch to insert Normal mode   
  (*Insert Normal mode is a special version of Normal mode, which gives us one
bullet. We can fire off a single command, after which we’ll be returned to
Insert mode immediately.)

### Register

Sometimes we want to paste text into the document without leaving Insert
mode.

* `<C-r>{register}`: convenient for pasting a few words from Insert
mode
* `<C-r>=6*35<CR>`: expression register.  

### Replace mode

* `R{char}`: Enter Replace mode: Each character you type replaces an existing character.
* `gR{char}`: Enter Virtual Replace mode: Each character you type replaces an existing character in screen space. So a <Tab> may replace several characters at once.
* `r{char}`: Replace the character under the cursor with {char}.
* `gr{char}`: Replace the virtual character under the cursor with {char}. This replaces in screen space, not file space.