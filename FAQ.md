**"Where are the computers? They are not working!"**

Make sure you installed both the `consoles-core` _and_ the `consoles-computers` plugin.

**"This plugin doesn't work on \<version\> of the server! Can you add support for my outdated server version?"**

This plugin is very difficult to update for older server versions (due significant changes in NMS code), I have done extensive work to help with supporting multiple versions, but servers older than 1.8.3 will not get supported.

**The `consoles-computers` plugin does not work on Windows!**

Too bad - most servers are running Linux and there are a few issues with porting:

- the native code uses pthreads, windows not not have POSIX threads.
- the native code uses linux-specific library functions (`dlfcn.h`)
- various gcc-specific attributes are used (and relied on) in the code
- I couldn't care less about windows users

If someone is interested in adding Windows support, I have added the necessary support on the Java side of things, but you will need to create your own build scripts and library/thread handling in C.

**"The computers sometimes get stuck and I can't see it updating the screen, how can I fix this?"**

If you are running BungeeCord, you need to setup the plugin specifically for BungeeCord servers. Please see the home wiki page for information.

If you already configured Bungee forwarding for Consoles, and you're still running into occasional map glitches, try changing the starting-map-index value in the config.yml to a larger value. If you're running multiple servers with Consoles, make sure each server has a starting index at least 5000 apart.

If you are not running BungeeCord, this is a bug, and you should find a way to reproduce it and report it!

Technical note: this is a client-sided bug that the Consoles bukkit and bungee plugins attempts at circumventing. It is very difficult to fix this issue completely on BungeeCord servers.

**"This plugin broke all my maps! I hate you!"**

This plugin replaces map functionality - so, normal maps will not work with this plugin, alongside any other plugins that use maps. You can, however, use the map program built into the computers.

**"I'm having troubles interacting with the computer, it doesn't register at some spots, why?"**

This happens when you try to interact at the map borders with nothing in your hand while there is nothing behind your computer (this is an issue with the client not sending interact events). Try placing some blocks behind your computer or interacting with an item in your hand.

**"Can I make a paid and/or closed-source plugin using Consoles?"**

If you are using the `consoles-api` module in your own code, you are free to keep your code closed-source and may sell the final product, as `consoles-api` is licensed under LGPL.

If you are linking directly under `consoles-core` or `consoles-computers`, then you are obligated to release your source code along with your binaries, as per the GPL requirements:

> If the program dynamically links plug-ins, and they make function calls to each other and share data structures, we believe they form a single program, which must be treated as an extension of both the main program and the plug-ins. In order to use the GPL-covered plug-ins, the main program must be released under the GPL or a GPL-compatible free software license, and that the terms of the GPL must be followed when the main program is distributed for use with these plug-ins.

However, you are allowed to sell your code regardless of what module you link against.