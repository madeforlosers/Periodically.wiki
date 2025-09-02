# How arguments work

**Arguments are the most annoying thing you've ever messed with.**

In Periodically, there is something called **the Port**, which is a list that certain commands use as arguments. In it are **four Port Numbers** that point to places in the Tape the command can use. **the Port does not reset after a command is done.** There is a Port Number Pointer that lets you edit a port Number in Periodically.

There are a few commands to edit The Port. 

`C` and `F` Increment and decrement the Port Number Pointer. `I` and `O` Increment and decrement The Port Number specified with the Port Number Pointer. `Co` resets the entire port.

## Examples:

`ICIICIIICIIIIAs `

This will make your code look sloppy. Glhf. You will see examples for arguments in the next section about "Simple" Math

For example, if you have a command that uses port 0 and port 0 has 3 in it, then it will go to the third index in the tape.

# "Simple" Math

You will not have fun with this.

Simple math in Periodically SUCKS.
