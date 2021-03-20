GDB is a debugger, a program that specializes in showing what your code “does” while executing and allows you to inspect it when it crashes, which is perfect for finding and fixing bugs. GDB is the go-to Linux debugger, it is included when you install the “build-essential” package.

You can launch the debugger from the terminal by typing:

`gdb <path to executable file>`

<br>

A list of useful commands are:

•	_**Run.**_ `r` Run the program to completion, GDB will notify if a crash occurs, as well as the error and the line where it happened.

•	_**Step.**_ `s` It executes one line of code, if the line is a function call, it will step into the function.

•	**_Next._** `n` It executes one line of code, if the line is a function call, it will run it without stepping into it.

•	**_Breakpoint._** `b` It sets a breakpoint at a line of your choice, can be a number, function call, etc. when running the program, the debugger will stop at the breakpoints.

•	_**Continue.**_ `c` Continues running the program.

•	_**Enable.**_ Enables a Breakpoint.

•	_**Disable.**_ Disables a Breakpoint.

•	_**Backtrace.**_ Used when an error occurs, it returns the methods called and their parameters.

•	_**List.**_ `l` Display the 10 lines of code around the current line.

•	_**Print.**_ `p` Used to display current variable values. 

•	At any point you can type _**quit**_ `q` to exit the debugger.

<br>

Documentation: https://www.gnu.org/software/gdb/documentation/
