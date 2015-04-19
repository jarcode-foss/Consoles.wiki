### Computers

To create a computer, you will need to craft it. The recipe looks like this:
    
    S | S | S
    --|---|--
    D | R | D
    --|---|--
    S | S | S
    
    S = stone block
    D = diamond
    R = redstone block

Once you've got that, you can place down the computer wherever you want, and start typing commands into it. Commands are only handled for the computer when you're looking at it, and you just put a `/` in front of your command as if it were a normal server command.

### Players

- **[[Getting Started with Lua|Getting-Started-with-Lua]]**

- **[[Lua Functions|Lua-Functions]]**

- **[[Text Editing|Text-Editor]]**

- **[[Graphics Programming|Graphics-with-Lua]]**

### Developers

- **[[API Overview|API-Overview]]**

- **[[API Structure|API-Structure]]**

- **[[Java/Lua Hooks|Java-Lua-Hooks]]**

### Server Owners

Installation on normal servers is as simple as throwing the plugin jar into your plugins folder, you don't have to configure anything.

For servers linked with BungeeCord, you will need to set `bungee-forward` in the `config.yml` to true, and then you will need to install the BungeeCord plugin build, and put that in your BungeeCord plugins folder. If you ignore this, your consoles will stop updating and bug out on clients that switch servers. This is due to a bug with the client that is circumvented by circulating and tracking different map IDs for each client.

