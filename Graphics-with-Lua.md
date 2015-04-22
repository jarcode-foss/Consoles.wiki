Computers also have programmable _screen sessions_, that have ids one through eight. You can toggle between them using `^1`, all the way up to `^8` in your computer. As you can tell, most of them remain unused, except for `^1`, which is your terminal instance, and `^8`, which is used for `view` and `edit`. It's a good idea to avoid trying to set the components for these two sessions, since it would probably break something.

### Colors

Screen pixels are also represented as integers, which correspond to color values for maps in minecraft. You can check out how these color values work here: http://minecraft.gamepedia.com/Map_item_format#Map_colors

### Frames

Frames are the safe, easy way to draw to a screen session. To create a buffer for adding your own frames to, use the following:

    buffer = screenBuffer(index)

Where `index` is the index of the screen session you want to bind to. This will return `nil` if the screen is already allocated.

The `buffer` object that is returned is your way of interacting with this component. There's multiple functions you can use from it:

- `buffer:update(id)` Sets the frame of this buffer and updates the component. More on this below.

- `buffer:poll()` Reads text input from this component, similar to the global `read()` function, except it only reads the text that has been already sent. It will return `nil` if no text has been added since the last time it was polled.

- `buffer:pollCoords()` Reads an `interaction` object from the buffer. This object has a `x()`, `y()`, and `name()` method to get the x coordinate, y coordinate, and the name of the player who interacted, respectively.`nil` is returned if the buffer has not been interacted since the last time is was polled, and should be called in a loop until `nil` is returned from `pollCoords()`.

- `buffer:destroy()` Destroys the buffer and frees the screen index it belonged to. You do not need to do this at the end of your program, it will do this for you.

Once you're created your buffer, you can use `switchSession(index)` to change the index of the screen.

Now, when you want to update the frame of your buffer, you will need to create a `frame` object, whose ID you will need to pass to the `buffer:update(id)` method. This is done using the `screenFrame()` global function, which will return a frame object, with the following functions:

- `frame:set(x, y, c)` Sets the pixel at `(x,y)` to the color `c` (integer).

- `frame:fill(c)` Covers the screen with the given color.

- `frame:write(x, y, text)` Writes the given text on the screen. Color codes can be used.

- `frame:box(x, y, w, h, c)` Draws a box at `(x,y)` with the given width and height, using the color `c`.

- `frame:len(text)` Returns the length (in pixels) of the text. Ignores color codes.

- `frame:id()` Returns the ID of the frame

- `frame:getWidth()` Returns the width of the frame

- `frame:getHeight()` Returns the height of the frame

Modify to your heart's content, and then send it to your buffer using `buffer:update(frame.id())`.

**Note:** since 1.7-alpha, you cannot make `buffer:update(id)` calls less than 100ms apart. If you try doing so, the function will wait until 100ms has passed. This does not mean there is a fixed framerate, the disply is _still_ updated on demand, but instead means the display cannot be updated at more than 10Hz.

### Custom Components (advanced)

Custom component painting must be enabled in the config file for computers before any of the below is possible, otherwise the `paint()` function will not exist in the global mappings. 

It is also recommended you have a decent knowledge of Lua and thread synchronization before doing any of this.

To create your own screen component, you need to register a _paint function_ and a _listener function_, like so:

    function myPaintFunction(g, context)
        -- handle painting
    end
    
    function myListenerFunction(x, y, context)
        -- handle interaction
    end

These functions will be used to handle paint calls and interaction from players. They seem trivial, but the code you will need to write to have _safe_ implementations of these will be extensive. Each of these functions will be called in a separate thread (not a coroutine!), so **you will need to handle synchronization yourself**.

- `g` is a Lua wrapper for `CanvasGraphics` from the Consoles API, and you have full access to every method from that class. Refer to the source code for method information.

- `context` is a string that is simply the name of the player you are handling.

- `x` and `y` are integers that represent the coordinates on the screen that is being interacted with.

You can register these functions with the following code:

    trigger = paint(index, myPaintFunction, myListenerFunction, bg)

- `index` is the index of the screen you are binding a new component to, starting from one and ending at eight (inclusive).

- `myPaintFunction` and `myListenerFunction` are the functions you just made

- `bg` is an integer representing the background color.

Now, `trigger` is an object with only one function, called `repaint()`, which triggers your new component to repaint with new frames.

**Note:** if your function's argument count does not match the expected count, bad things happen.

**Server owners:** this is disabled by default for a reason - the painting code used here is executed on a separate thread painting thread that all consoles depend on, and can be exploited to freeze the server. Only enable this if you want to expose the internals of the Consoles plugin to your players.

**Threading note:** there are some internal threading issues with this method of painting to the screen component.