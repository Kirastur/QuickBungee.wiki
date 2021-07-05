# General Purpose
This little plugin is written for a very specific purpose: I want to initiate a BungeeCord "send" from the minecraft server (Spigot, Paper etc.) using commands. I know there are good full-size plugins available with their own initiators (e.g. BungeeCord send when clicking on a sign or talking to NPCs) but they are oversized for my personal need. So I took the example code from the Spigot/BungeeCord website and wraped a little command handler around it. Nothing more, but simple and effective.

# Usage Exampe
I had setup a quest using BetonQuest and LibSequence, and for one part of the quest the player hat to be sent to another server. So I defined a BetonQuest Event of type "command" where i call this litte plugin to send the player to the other server.

