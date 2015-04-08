
Any code called outside of the `jarcode.consoles.api` package is not guaranteed to provide any sort of version compatibility, and the method/class structure may change at any time. It is recommended that you only use API classes and functionality.

### Class structure:

- Every `Canvas` belongs to a `Console`, which translate to `ConsoleRenderer` and `ManagedConsole` internally.

- The `Canvas`, `CanvasComponent`, and `CanvasContainer` interfaces cannot be extended to overload methods. These interfaces provide abstraction for the internal code, and will throw lots of `ClassCastException`s if you try to implement these yourself. Use `CustomComponent` and `CustomContainer` to overload methods with your own functionality.

- Every `CanvasContainer` can be assumed to be a `CanvasComponent` as well. You will need to cast these yourself, they are both interfaces, not abstract classes.

- `WrappedComponent`, `RootComponent` and `PreparedComponent` are interfaces for internal use. Even though they are in the API package, they should not be implemented by any of your classes.

### Internals:

It is not recommended to use internal classes. They can change and have terrible documentation. Regardless, here's a brief overview:

- A `ManagedConsole` is a `ConsoleRenderer` that is simply managed by `ConsoleHandler`.

- Every `ConsoleRenderer` has a `ConsolePixelBuffer`, which holds buffers for every context (player).

- Buffers are already segmented into 128x128 sections, even when being written to. This removes the need to copy any section of the buffer when sending map update packets

- A `ConsoleMapRenderer` exists for every buffer section, which has its own switches and information, and is responsible for sending and deciding when to send packets.

- The rest of the classes in the `jarcode.consoles` package are self explanatory, most of while are other console components or handlers.

- The `MapInjector` utility class contains static methods for ensuring that the default map renderers in the minecraft server will not send packets or process anything.

- The `NetworkManagerWrapper`, `PacketUtils` and `CustomPacketListener` classes are used for listening to incoming and outgoing packets for individual players, and are used to translate map IDs.

- Each player has their own set of map IDs, and entity metadata packets and map update packets are send according to the maps ids for specific players. Player-specific IDs change when a player respawns or changes dimensions to avoid a map bug with the Minecraft client.