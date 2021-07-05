This plugin has a simple API. The API can be used to call quickbungee from other plugins.

Before you can use the QuickBungeeAPI, you must fetch the QuickBungeeAPI-Object first.

    QuickBungeeAPI quickBungeeAPI = QuickBaungeeProvider.getAPI();


### getServerName
    public String getServerName()
Get the name of the server you are currently on. If the string is empty, the automatic refresh has not fetched the servername from BungeeCord, so you can request a manual refresh using the "requestRefresh" function.

### getServerList
    public List<String> getServerList()
Get the list of all servers configured on the BungeeCord server. If the list is empty, the automatic refresh has not fetched the serverlist from BungeeCord, so you can request a manual refresh using the "requestRefresh" function.

### requestConnect
    public boolean requestConnect(Player player, String serverName)
Send the player to the given server. If the result ist false, one of the prevalidation checks has failed (unknown serverName, or the target server is the same as the player is currently on), otherwise it is true. A true does not realy mean that the player was ported, it does only indicate that the command was successfully sent to the BungeeCord server.

### requestRefresh
    public void requestRefresh(Player player)
Try to refresh the local cache (servername and serverlist) by querying the BungeeCord server.
