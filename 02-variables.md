View the [source code](/Steve53/examples-c/blob/master/02-variables/variables.c).

Displays Hello World.

Compile

    gcc -c hello-world.c

Link

    gcc hello-world.o -o hello-world.exe

Run

    ./hello-world.exe


Debugging

    gcc -g variables.c -o variables.exe
    gdb variables.exe

Some debugger commands:

* b (breakpoint)
* n (step over)
* info locals

Debugging example:

    (gdb) b main
    Breakpoint 1 at 0x4005f6: file variables.c, line 4.
    (gdb) run
    Starting program: /usr/local/google/home/stevepe/examples-c/02-variables/variables.exe 

    Breakpoint 1, main () at variables.c:4
    4	{
    (gdb) n
    5	      int age = 0;
    (gdb) n
    6	      float price = 0.0;
    (gdb) n
    8	      long x = 12345678912345;

    (gdb) info locals
    age = 0
    price = 0
    x = 140737488345920
    y = 0
    name = " \a@\000\000"

