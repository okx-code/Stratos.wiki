To evaluate programs, Stratos has three types of tokens, nilads, monads, and dyads.

To evaluate a program, it takes the **right-most dyad**, recursively evaluates the left and right side (note: the left side is evaluated first), and passes that into the dyad.

Monads simply evaluate everything after themselves, up to a dyad, and applies that to the monad.

Nilads don't take any arguments, and just output a value.

If there is a missing value, it is taken from the "implicit argument stack", but if there are no elements in there, it takes a line of input and uses that. Stratos programs can be multi-line programs, and at the end of each line, the output of that line is added to the "implicit argument stack". At the end of the program, the "implicit argument stack" is printed.

Therefore, the program `<monad a><dyad c><nilad d>\n<dyad e>` is evaluated as `((a <input>) c (d)) e <input>`.