**notice:** As of version `1.7-beta`, there is documentation for functions and types built into the computers. Use `man [function/type]` for up-to-date information. For a full function list, use the `functions` program.

## Arguments, input, and printing

Computers have slightly different input and output handling than normal in Lua, this is to allow for interrupting the program with `^c`, regardless of what the program is actually doing.

You can read input using the `read()` function, which reads a single line of text from the terminal that the program belongs to. This works with any input device that has a driver that writes to the terminal. It will block until input is read, and then it is returned as a string.

Arguments to the program are not split or parsed, they are returned as a raw string, which you can obtain by using `args()`. You may handle these arguments with flags, multiple parameters, or any other method that you would like to use in your program - but you'll have to parse it yourself.

You can write to the console using `write(string)` and `print(string)`. These operate the same way that the normal lua `print()` and `write()` functions work, except they **must** take a string, or nil.

Because all functions that call into Java code are mapped to Java types, you will get a runtime error upon passing the wrong argument type, even though passing another type to `print()` or `write()` is perfectly valid lua code. You will find this to be the case with many functions, as they expect certain types in order to be passed to a Java function.

In computers, you can also use `printc(string)`, which allows you to use formatting color codes like done here:

```printc("&aLook, I can type in green text!")```

You can also output information in a dialog, however, the dialog is non-blocking. The rest of your programs instructions will execute after the dialog has opened, so it's best to use the dialog for a more sophisticated method of printing the output from one of your programs.

Dialogs are quite simple to use:

```dialog("This is a custom dialog")```

And a dialog with the given text with open, with a button that prints `OK` and will close the dialog when it is clicked.

## Redstone

Redstone is relatively simple to setup, but this is the programming section, so we're going to have to program for it!

First off, you will need to place a block of redstone somewhere behind the computer. Once you do that, the computer can use that for an output with the redstone functions, by turning it to glass and then back to redstone.

Then you can set the output of various redstone outputs. If you have multiple redstone blocks behind your computer, that's fine, they just have different _indexes_. Here's what that means:

    redstone(0, true)
    redstone(1, false)

This sets the first redstone block to active (redstone), and the second one to inactive (glass). The first redstone block will always start at zero, and the next blocks always incrementing up by one.

You can see how many redstone blocks you have hooked up by using `redstoneLength()`

**Redstone input (version 1.4-beta and higher)**

Grabbing redstone input is just as easy as setting outputs. You can check for redstone inputs using:

    on = redstoneInput(0)

Which would check the _first solid block_ behind the computer, returning true if has redstone input, otherwise false. You can see the amount of blocks that can be powered that are behind your computer using `redstoneInputLength()`

## Sounds

You may make the computer make noises! In fact, you can make the computer create _any_ noise in minecraft:

    sound("ANVIL_LAND", 2.0, 1.0)

`ANVIL_LAND` is a qualified `Sound` enum name from the Bukkit API itself, you can check out all the sounds on the [API docs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html), as you'll be able to use the same values here.

`2.0` is the volume, and `1.0` is the pitch. You can play with these values to obtain the desired effect - maybe create some music!

You can also get a list of sounds using:

    sounds = soundList()

where `sounds` will be an array of Strings for all the available sounds.

## Chest Programming

You can hook up chests to your computer and manipulate, and even _craft_ with the items in linked chests. 

To have a computer access a chest, place a chest directly behind the computer, then use:

    chest = getChest(0)

The `chest(int)` function obtains the first chest linked to the computer (0, 1, 2, and so on), similarly to redstone blocks hooked up to a computer.

The returned object has lots of cool functions, here they are:

- `chest:amountAt(int)` returns the amount of items at the given inventory slot
- `chest:typeAt(int)` returns the type of the item (as a string) at the given slot
- `chest:size()` returns the amount of slots in the chest
- `chest:move(int, chest)` moves the items from the given slot to another chest
- `chest:move(int, chest, int)` does the same, but with an added parameter for the amount of items to move
- `chest:craft(string)` attempts to craft the given item type with the materials in the chest
- `chest:craft(string, int)` does the same, but with an added damage value parameter to further specify the item

Chest slots start at the index 0, and all the way up to the size of the chest itself, minus one. So a chest with 27 slots will have values `0, 1, 2 ... 24, 25, 26`.

The `move` and `craft` functions also have some special return values for what happened after these functions were executed:

**move:**

- returns `-1` is there is no item at the given slot
- returns `-2` for invalid parameters
- otherwise, it will return the amount of items moved

**craft:**

- returns `-1` for an invalid item name
- returns `-2` for a item that exists, but is not craftable
- returns `-3` for an item with an irregular crafting recipe (very rare, may happen with plugin conflicts)
- returns `0` if there is not enough materials to craft the item
- returns `1` if the item was successfully crafted

Item names are fully-qualified Bukkit `Material` names, you can find a list of the names for these [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

## Waiting

Sometimes you'll want to wait a while before executing another task. If you want to do this, you can use `sleep(integer)`, like `sleep(100)` to sleep for 100 miliseconds. Note that there is a minimum sleep period of ~10ms, and that the sleep isn't guaranteed to be very accurate (depends on the server OS).

Also, an important note is that programs will terminate automatically if they are caught running for too long without waiting - so if you have an intensive program, make sure to set intervals where your program can sleep!

## Filesystem Programming

Filesystem access is extremely simple. You can write and read from files, query folders, and delete blocks on the filesystem.

Files and folders are _objects_ in Lua, so you have to retrieve an object of the file or folder in interest if you want to do something with it. There's a few ways to do this:

- `resolveFile(string)` attempts to find a file from the current or root directory.
- `resolveFolder(string)` same thing, except instead tries to resolve a folder.
- `touch(string)` creates a new file and returns it, if it exists
- `mkdir(string)` creates a new directory and returns it

All of the operations will return `nil` if they fail in any way. If they succeed, they will return a _filsystem block_ object that is either a file or folder. They have the following functions:

blocks (folders and files): 

- `delete()` - deletes the block
- `getPath()` - returns the path to the block

files (IO is encoded in UTF-8):

- `append(string)` - appends the given text to the file
- `write(string)` - replaces the file contents with the given text
- `read()` - reads the file contents into a string

folders:

- `list()` - returns an array of names of files and folders contained in this folder
- `files()` - returns file objects for all the files in this folder (ignores folders)

You would perform these operations on the blocks using the `:` operator in Lua, like `file:write("Hello World!")`

You can also obtain information about the location of the program itself, using `programPath()` and `programDir()`, which both return strings for the path and directory of the program's location in the filesystem, respectively.

## Default Lua Packages

By default, there is the `string`, `math` and `table` library, which are standard to Lua. The only additions are a handful of functions from Consoles and LuaJ for the math lib.

There is no library for coroutines, and there will never be a coroutine library. These are simply not needed and expose the possibility of resource leaks on computers, so I've decided not to allow these.

## Require

The `require(string)` function allows you to compile and include a block of lua elsewhere on the computer. This function will first look in the `/lib` directory of the computer, and then will resort to looking in the folder that the current program is in.

The require function, by default, will execute the main chunk of the file you include, so all function declarations, global variables, and other code that belongs to the root chunk of that file are executed. This is the same behaviour as the `require` function in normal Lua code.

## Ignore Termination

For password locks and other security-based applications, you might want to stop users from just typing `^c` to terminate your program. You can do this with:

    ignoreTerminate(true)

This will ignore termination signals from all devices, the only exception being the owner of the computer still being able to send `^c` codes themselves.