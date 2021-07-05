This plugin has a simple API. The API can be used to call quickbungee from other plugins.

Get the API object with _`QuickBungeeAPI quickBungeeAPI = QuickBaungeeProvider.getAPI();`_


boolean performBlessing(World)
Executes the blessing, the same as calling the "/alveran" command. (return: true=OK, false=ERROR)

boolean unblessPlayer(Player, Boolean supressWarnings)
Removes the blessing from the given player. (return: true=OK, false=ERROR)

boolean isPlayerBlessed(Player)
return: true = Player has blessing (is groupmember), false = has not