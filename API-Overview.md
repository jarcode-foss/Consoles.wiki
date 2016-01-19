# Consoles API

This API is a very simplified, component-based graphics system. Everything that paints to a console (with the exception for background data) is done by components. Components can either belong to the root console, or a container (which may have layout managers, depending on the container).

### Using the API

Make sure you are using the `consoles-api` module in your maven project, or just import the jar as a library in your project. Make sure that you *don't* package any of these API classes in your jar file, otherwise you will run into problems!

If you want to make sure that the `consoles-core` plugin is installed on the server, you have two options:

**Method 1 (reccomended)** - Use the [ConsolesFetcher](https://github.com/wacossusca34/Consoles/blob/master/consoles-fetcher/src/main/java/ca/jarcode/fetcher/ConsolesFetcher.java) class in you own code (just copy it over!) and run `ConsolesFetcher.install(plugin, "1.0")`. This will install a specific version of `consoles-core` if one doesn't already exist.

**Method 2** - Use `depend: [ConsolesCore]` in your `plugin.yml`. This will guarantee that your plugin loads after the core Consoles plugin does, and will prevent your plugin from loading if `consoles-core` is not installed.

**Method 3** - Check if the plugin is running by calling `Bukkit.getPluginManager().getPlugin("ConsolesCore")` - if it returns `null`, the plugin isn't there! This method should work fine, but if you are using `load: STARTUP` in your `plugin.yml`, you should use the second method in case the plugins load out of order.

### Coordinate system

The coordinate system for consoles is simple. The origin is positioned at the top left corner, with positive `x` and `y` values going across and downwards. Each item frame contains a 128 x 128 pixel area, making canvas dimensions multiples of 128.

### Creating your own console

Creating a blank console is simple:

```java
Console console = new Console(BlockFace.NORTH, location, 4, 6);
console.create();
```

Let's break this down:

- `BlockFace.NORTH` is the direction this console is facing
- `location` is a bukkit location for the origin of this console
- `4` is the width (in item frames) of our console
- `6` is the height (again, in item frames) of the console

Finally, `console.create()` puts this all together and spawns the console in our world.

### Creating a custom component

Components are created using a `CanvasComponentBuilder`, which helps make the creation of custom components more linear. There's lots you can do with component builders, so make sure to check out the API documentation as well.

Here's a simple example of a custom component:

```java
byte[] colors = new byte[4];
CanvasComponent comp = console.newComponent(50, 60).listen((x, y, player) ->
		Bukkit.getLogger().info(String.format("%s interacted with a console at (%d, %d)", player, x, y))
).construct(component -> {
	Random random = new Random();
	for (int index = 0; index < 4; index++)
		colors[index] = (byte) (random.nextInt(139) + 4);
}).painter((g, context) -> {
	for (int x = 0; x < g.getWidth(); x++) {
		for (int y = 0; y < g.getHeight(); y++) {
			g.draw(x, y, colors[x % 4]);
		}
	}
}).create();
```

This component paints a pattern of vertical lines, cycling through four random colours, and listens to player interaction. Let's briefly break this down:

```java
console.newComponent(50, 60)
```

This creates a new component builder for a component that is 50 x 60 pixels.

```java
.listen((x, y, player) ->
		Bukkit.getLogger().info(String.format("%s interacted with a console at (%d, %d)", player.getName(), x, y))
)
```

This registers a listener that logs a message when the player interacts with the console, using a lambda.

```java
.construct(component -> {
	Random random = new Random();
	for (int index = 0; index < 4; index++)
		colors[index] = (byte) (random.nextInt(139) + 4);
})
```

This registers _construction_ code, which is ran when the component is instantiated. In this lambda, we select four random colors and store them in the `colors` byte array. There are 139 colors for maps in minecraft, and they are offset by 4.

```java
.painter((g, context) -> {
	for (int x = 0; x < g.getWidth(); x++) {
		for (int y = 0; y < g.getHeight(); y++) {
			g.draw(x, y, colors[x % 4]);
		}
	}
})
```

And here's where the work is done. This registers a `CanvasPainter` for this component builder. In this painter, we use `CanvasGraphis`'s methods, `getHeight()` and `getWidth()`, to iterate through the component's area. Then we use `draw(x, y, colors[x % 4])` to draw at position (x, y) with the given color.

There's a _lot_ more useful methods in the `CanvasGraphics` instance, so make sure to check those out.

We finish off our component with `create()`, and that's it! You may have noticed that we use bytes for colors, this is because the maps in Minecraft [use a small set of ids to represent colors](http://minecraft.gamepedia.com/Map_item_format#Map_colors).

Once you've created your new custom component, you can add it to the console by accessing its `Canvas`:

```java
console.getCanvas().putComponent(10, 20, comp);
```

This would place your new component at (10, 20) on your console, all you need to call is `console.repaint()`, and you're good to go!

**Note:** repainting your console is expensive! Only use this when the content on your console changes.

### Alternative component and container creation

You can just extend `CustomComponent` or `CustomContainer` to be able to override methods instead, but these just internally call a component builder when they are added to a canvas, so they do the same thing with more code.