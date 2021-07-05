# BetonQuest
Let's make a practical example. You are using BetonQuest, and as part of the quest the player has to find a hidden door. When he finds the door and opens it, the player should be sent to another server.

The main world the player is in is called "forest", and the target world is named "dungeon" (yes, this doesn't make sense, but this is an example and perhaps "forest" and "dungeon" have a different set of plugins).

Now we set up a BetonQuest Event:

### events.yml
    sendto_dungeon: "command quickbungee send %player% dungeon"

Next we define a BetonQuest objective that detects when the player opens the door:

### objectives.yml
    hidden_door: "action right OAK_DOOR loc:150;96;30;world range:5 events:sendto_dungeon"

Ths example assumes you are using an OAK_DOOR and the coordinates of the door are round about 150;96;30. Please remember the BungeeCord name of the server and the minecraft worldname are different, here we use the default worldname "world".

If you want the player to get ported regardless if he has the special quest (which means the door is a general way between the two worlds) you can use:

    hidden_door: "action right OAK_DOOR loc:150;96;30;world range:5 events:sendto_dungeon global persistent"

**Hint:** To avoid that the player can use the normal BungeeCord "/send" command on his client breaking the storyline, you shoud remove the default permissions in the BungeeCord _config.yml_

# LibSequence
In our next example we have a sequence running (a sequence is an ordered list of actions with predefined waits between each step), and as before the player shold be sent to the "dungeon" server. 


    to_dungeon:
        1:
            action: notify
            message: You will now be ported to the dungeon
            include_initiator: true
        2:
            action: command
            command: "quickbungee send %name% dungeon"
            sender: console

Please remember to use the placeholder _%name%_ here, because we need the real name of the palyer, not his displayname.

It is important that the player who should get ported must be the initiator of the sequence, for example if he executes the command to start the sequence, or a chain resolver rule gets applied (Player => Button => Command Block => `/sequence` command).






