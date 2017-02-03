# Product Overview

__Survive the Night__ is a multiplayer survival game. To be continued...

## Audience
  
# Scope

These requirements cover what we expect to produce by the end of the semester.

#Features

1. Large Fixed Map
  
  * The map will be sufficiently large for 5 players to cohabitate. The map will have an initial token state. Although the map tokens can change in game, every game will have the same inital token state. The map's terrain will not change in-game and will always be the same.
  
2. Combat
  
  * Combat involves a player and an enemy trading amounts of damage to HP (Health Points). The damage dealt, time between attacks, range of attack, and scope of attack can vary depending on: weapon type, enemy type, equipment, and the map. This combat format will also be extended to Enemy vs. Structure and Player vs. Structure situations.
  
3. Real-time Movement

  * Movement will not be turn-based but real-time. However, the amount of movement and actions a player can perform in a given day will be limited by a Stamina meter.
  
4. Multiplayer
  
  * Up to 5 players will be able to play the game concurrently. Players can cooperate with each other and also impede each other. If no other players join, the game will also function perfectly well as a single-player game.
  
  * Players can join the game halfway through. Only one player is needed to start the game.
  
  * Players can leave the game at will. However, the game will continue to run unless the player that created the game decides to shut it off. When a player who is not the original player returns to the game, their inventory, equipment, belt, level, HP, and stamina will all be the same. The will also return to the closest available location from where they left. However, the game may have changed drastically in the time they were absent.

  * A player can quit the game, in which case their information will not be saved if they try and return. This is equivalent to being killed.

  * The 5 player limit is on players that are alive in a game. For example, if 5 players have joined a game, but 4 have currently left the game, new players cannot join the game unless one of the other players quits or dies.

  * Should the main player shut down the game, the game will pause, force all other players to leave the game, and will not continue to simulate days. The game will return exactly as it was when the main player turns it back on, with the exception that all the other players have been forced to leave and will have to return to continue playing.
  
5. Day/Night Cycle
  * Zombies will randomly generate at night time.
6. Item Collection
7. Inventory
8. Item Crafting
9. Construction 
10. Player Levels

# User Interface 

The user interface will be as described.

[[User Interface]]      

# Technical Requirements:

## Platform

* Game will operate as an executable file for versions of Windows from Windows 7 onward.

## Performance

* When the server is running, the game's lag won't be more than 3 seconds.

## Safety

* Only the official clients can interact with the server's API in a way that will affect the game.

## Usability

* The game can be played with only a mouse.
* Game mechanics could be easily ported to mobile devices.
* On-screen instructions will help first-time users quickly understand gameplay.
* All menus should be simple and easy to understand
* Additional information about menus and game pieces and will be provided to the user with mouse rollover.

## Reliability

* Server will be backed up so that it can be restarted upon crash or closure

# Priorities
  
# Aesthetics

The game will be played in an eagle-eye view similar to what is seen.
  
[[Visual Style Reference]]
  
# Use Cases

[[https://en.wikipedia.org/wiki/Use_case]]

# Out of Scope Features

We have decided not to include these features for this semester.

* Customize your character
* Server optimization to 100 players
* Sound FX
* Music
* Animation
* Chat
* Player vs. Player Combat
* World Generation
* Additional Combat Actions
* Skill Influence