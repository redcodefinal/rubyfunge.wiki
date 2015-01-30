Welcome to the rubyfunge wiki!

Here's a list of commands!

* **0-9** Push a number (0-9) into the current location in memory
* **>** Change instruction direction right
* **<** Change instruction direction left
* **^** Change instruction direction up
* **v** Change instruction direction down
* **+** stage1 + stage2 into current memory location
* **-** stage1 - stage2 into current memory location
* \* stage1 \* stage1 into current memory location
* **\\** stage1 \\ stage1 into current memory location
* **%** stage1 % stage1 into current memory location
* **!** if stage2 is 0, push 1, otherwise push 0
* **`** push 1 if stage2 > stage1 otherwise push 0
* **_** Horizontal if, if current memory location is 0, change direction to right, otherwise change direction to left
* **|** Vertical if, if current memory location is 0, change direction to down, otherwise change direction to up
* **:** Put the current memory location into the stage
* **=** swap stage values
* **$** 
* **.** Put current memory location into output and move to the next memory location
* **,** Put current memory location into output as a character and move to the next memory location
* **&** Get a number (0-9) from the input and put it into the current memory location and move to the next memory location
* **~** Get a character from the input and put it into the current memory location and move to the next memory location
* **"string"** Push every character after beginning of " to the current memory location, increasing the memory location for each character until another " is encountered, returns the memory location back to the original location
* **[number]** Push the number as an integer in between the [ and ] to the current memory location
* **;** Pushes 0 if there is still input to be gathered, pushes 1 if there is no more input
* **?** Pushes 0 if the most recently staged item is 0, else 1
* **#** Jumps over the next command
