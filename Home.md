Welcome to the rubyfunge wiki!

Here's a list of commands!

* **0-9** Push a number (0-9) into the current location in memory
* **>** Change instruction direction right
* **<** Change instruction direction left
* **^** Change instruction direction up
* **v** Change instruction direction down
* **+** stage_a + stage_b into current memory location
* **-** stage_a - stage_b into current memory location
* \* stage_a \* stage_b into current memory location
* **\\** stage_a \\ stage_b into current memory location
* **%** stage_a % stage_b into current memory location
* **!** if stage_b is >= 0, push 1, otherwise push 0
* **`** push 0 if stage_a > stage_b otherwise push 1
* **_** Horizontal if, if current memory location is 0, change direction to right, otherwise change direction to left
* **|** Vertical if, if current memory location is 0, change direction to down, otherwise change direction to up
* **w** Pipe (w, s, e), inverts direction if from north, turn left if current cell is <= 0, otherwise turn right
* **x** Pipe (w, n, e), inverts direction if from south, turn left if current cell is <= 0, otherwise turn right
* **y** Pipe (n, s, e), inverts direction if from west, turn left if current cell is <= 0, otherwise turn right
* **z** Pipe (w, s, n), inverts direction if from east, turn left if current cell is <= 0, otherwise turn right
* **(** move memory position left
* **)** move memory position right
* **:** Shift stage with current memory
* **$** swap stage values
* **.** Put current memory location into output and move to the next memory location
* **,** Put current memory location into output as a character and move to the next memory location
* **]** stage value and move memory position left
* **[** stage value move memory position right
* **}** output value as character and move memory position left
* **{** output value as character move memory position right
* **&** Get a number (0-9) from the input and put it into the current memory location and move to the next memory location
* **~** Get a character from the input and put it into the current memory location and move to the next memory location
* **"string"** Push every character after beginning of " to the current memory location, increasing the memory location for each character until another " is encountered, returns the memory location back to the original location
* **'number'** Push the number as an integer in between the [ and ] to the current memory location
* **;** Pushes 1 if there is still input to be gathered, pushes 0 if there is no more input
* **?** Put stage_b into the current memory cell
* **=** Jumps over the next command
