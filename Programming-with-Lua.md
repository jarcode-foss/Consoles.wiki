In Consoles, there's programmable computers that have a very simple Lua API and interpreter (implemented via LuaJ), and can be hooked into game world events, and can interact with the computer's file-system, input, screen sessions, and input.

To start programming, make a computer, and place it down. Create a file using the following:

```touch myprogram```

Then you can open up an editor for your new file:

```edit myprogram```

Now, you can write valid Lua code and have _most_ of the core language features work out of the box. This page won't teach you how to program in Lua.

## Arguments, input, and printing

Computers have slightly different input and output handling, this is to allow for interrupting the program with `^c`, regardless of what the program is actually doing.

You can read input using the `read()` function, which reads a single line of text from the terminal that the program belongs to. This works with any input device that has a driver that writes to the terminal. It will block until input is read, and then it is returned as a string.

Arguments to the program are not split or parsed, they are returned as a raw string, which you can obtain by using `args()`. You may handle these arguments with flags, multiple parameters, or any other method that you would like to use in your program - but you'll have to parse it yourself.

You can write to the console using `write(string)` and `print(string)`. These operate the same way that the normal lua `print()` and `write()` functions work, except they **must** take a string, or nil.

Because all functions that call into Java code are mapped to Java types, you will get a runtime error upon passing the wrong argument type, even though passing another type to `print()` or `write()` is perfectly valid lua code. You will find this to be the case with many functions, as they expect certain types in order to be passed to a Java function.

In computers, you can also use `printc(string)`, which allows you to use formatting color code like done here:

```printc("&aLook, I can type in green text!")```

You can also output information in a dialog, however, the dialog is non-blocking. The rest of your programs instructions will execute after the dialog has opened, so it's best to use the dialog for a more sophisticated method of printing the output from one of your programs.

Dialogs are quite simple to use:

```dialog("This is a custom dialog")```

And a dialog with the given text with open, with a button that prints `OK` and will close the dialog when it is clicked.

