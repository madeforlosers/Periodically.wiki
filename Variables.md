# Variables in Periodically

Variables are stored in a list called the Tape.
The tape starts out with NO variables in it.

to increase the variable length, use `H`. it appends a 0 to the list.

You can see this when you use `As`, the debugging command.

### Examples:

`HAs` Outputs `{ portNum: 0, vars: [ 0 ], port: [ 0, 0, 0, 0 ], layers: [] }`

`As` Outputs `{ portNum: 0, vars: [], port: [ 0, 0, 0, 0 ], layers: [] }`

## Printing

You can output the contents of a variable in the terminal using `Cl`. 

### Examples:

`HCl` Outputs `0`

`Cl` Outputs `undefined`