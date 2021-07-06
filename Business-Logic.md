The problem in the Spigot <=> BungeeCord communication is that minecraft is singethreaded, but the BuneeCord Communications runs asynchronous.

For example if you enter a command and the TabCompleter wants to display the BungeeCord serverlist, it sends a "GetServers" request to BungeeCord, and some times later BungeeCord sends you an answer. But the TabCompleter cannot wait for the minecraft main loop to receive the answer, because it must answer the onTabComplete instantly.

So we decided to setup a local cache of the BungeeCord serverlist. The answers for the _list_ and _info_ commands are taken from the cache. The cache is filled automatically or you can manually trigger a cache refresh using the _refresh_ command.

Since there must be at least on player logged in into the minecraft server to query BungeeCord, the plugin listens to the PlayerJoinEvent and trigger a refresh if a player joins and the cache is still empty. To avoid the gap between the PlayerJoinEvent and the connection established, the refresh request is retarded.

The plugin do not care about different BungeeCords, so if you are using more BungeeCords (e.g. for load balancing), all of them must have the same serverlist.

If no BungeeCord is avail, the plugin tries 15 times (15 seconds) to get the servername and server list.