# Product Overview

__Survive the Night__ is a multiplayer [survival game](https://en.wikipedia.org/wiki/Survival_game).

## Audience

This game is to be targeted at an English speaking community of people with Windows PCs and internet access that enjoy playing survival games or enjoy online multiplayer games.

The game will be designed to be easy to expand the audience to other platforms and languages.
  
# Scope

These requirements cover what we expect to produce by the end of the semester.

#Features

1. Large Fixed Map
  
  1.1.  The map will be sufficiently large for 5 players to cohabitate. The map will have an initial token state. Although the map tokens can change in game, every game will have the same inital token state. The map's terrain will not change in-game and will always be the same.
  
2. Combat
  
  2.1. Combat involves a player and an enemy trading amounts of damage to HP (Health Points). The damage dealt, time between attacks, range of attack, and scope of attack can vary depending on: weapon type, enemy type, equipment, and the map. This combat format will also be extended to Enemy vs. Structure and Player vs. Structure situations.

  2.2. All players have a default attack with their fists.

  2.3. Left-clicking on an enemy will cause the player to attack. If the player's current weapon is a melee weapon, the player will move to an adjacent square before attacking. If the current weapon is a ranged weapon, and the player is within range, he will fire from where he stands. If the player is not within range, he will move to be just within the range of the enemy and fire.
  
3. Real-time Movement

  3.1. Movement will not be turn-based but real-time. However, the amount of movement and actions a player can perform in a given day will be limited by a Stamina meter.

  3.2. The user will click on the square they want to move to. Double clicking will cause the player to run to that square. Clicking on an item on the map (e.g. a door) will cause the player to move to an adjacent square and perform the default interaction with that item.

  3.3. If two players try to move into the same square at the same (or close to the same) time, the server will allow the first player to occupy the desired square, and inform the second player that they will occupy their original square.
  
4. Multiplayer
  
  4.1. Up to 5 players will be able to play the game concurrently. Players can cooperate with each other and also impede each other. If no other players join, the game will also function perfectly well as a single-player game.
  
  4.2. Players can join the game halfway through. Only one player is needed to start the game.
  
  4.3. Players can leave the game at will. However, the game will continue to run unless the player that created the game decides to shut it off. When a player who is not the original player returns to the game, their inventory, equipment, belt, level, HP, and stamina will all be the same. The will also return to the closest available location from where they left. However, the game may have changed drastically in the time they were absent.

  4.4. A player can quit the game, in which case their information will not be saved if they try and return. This is equivalent to being killed.

  4.5. The 5 player limit is on players that are alive in a game. For example, if 5 players have joined a game, but 4 have currently left the game, new players cannot join the game unless one of the other players quits or dies.

  4.6. Should the main player shut down the game, the game will pause, force all other players to leave the game, and will not continue to simulate days. The game will return exactly as it was when the main player turns it back on, with the exception that all the other players have been forced to leave and will have to return to continue playing.
  
5. Day/Night Cycle

  5.1. Cycles are a fixed length of time, no longer than several minutes. The cycle happens in real-time and is the same for all players.

  5.2. Zombies will randomly generate at nighttime. Their movements will be random vectors, however they can be attracted by things (typically players) in their vicinity.
  
6. Item Collection

  6.1. Items that are on the map can be picked up when clicked on and the player moves to the position. These items are automatically added to the player's inventory.

7. Inventory

  7.1. Players can view their inventory. Items can be dropped from their inventory to the map if there is space on the map.

  7.2. Players also have a belt of ten items. Items can be moved from their inventory to their belt or rearranged on their belt at any time. Players can only use items in their belt when in gameplay. The first item in their belt is what is rendered on their character and is the item they use for default actions. Players can easily cycle through their belt items.

  7.3. Players are also equipped with wearable items. The equipment screen is seen with the inventory screen and players can change their equipment at any time. The equipment will affect their abilities in combat

8. Item Crafting

  8.1. Players can, from the inventory screen, use their items to craft new ones. 

9. Construction 

  9.1. Players can build structures on the map with the required items.

10. Item interaction

  10.1. Players can interact with certain items on the map

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.1.1. Open/close/lock/unlock doors

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.1.2. When there are more possible actions than just one default action, right clicking on &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;an item will cause a menu to appear, from which the user can select their desired action

11. Player Levels

  11.1. Players can increase in level with combat victories, time, and experience building and crafting. Higher levels give advantages in HP, Stamina, and Item abilities. However, as time goes on, the enemies can also increase in level.

12. Gender Selection
  
  12.1. When joining a game for the first time the player can select the gender of their avatar.

# Minimum Viable Product

Before adding any other features, we will produce a very simple working version of the game. Once this is done, we can add the other features to it. This minimum viable product will have the following features:

1. Ability to load/control character for single-player game

2. Mouse interaction

  2.1. Left click to move

  2.2. Left click on enemy in adjacent tile to attack

3. Fixed Map -- No bigger than can be seen all at once

  3.1. Grid where each member (wall, player, window, zombie) is one block

4. Map obstacles

  4.1. Walls

    * Indestructible

    * Impassable

  4.2. Doors

    * Indestructible

    * Conditionally passable blocks

5. Zombies

  5.1. Spawn zombies

  5.2. Simple zombie movement A.I.

  5.3. Zombies can attack player in adjacent tile.

6. Turn control

  6.1. Player actions will cost stamina

  6.2. A slowly re-filling stamina meter will keep track of player stamina

# User Interface 

The user interface will be as described.

[[User Interface]]      

# Technical Requirements:

## Platform

* Game will operate as an executable file for versions of Windows from Windows 7 onward.

## Performance

* When the server is running, the game's lag won't be more than 3 seconds.

## Security

* Only the official clients can interact with the server's API in a way that will affect the game.

## Usability

* The game can be played with only a mouse.
* Game mechanics could be easily ported to mobile devices.
* On-screen instructions will help first-time users quickly understand gameplay.
* All menus should be simple and easy to understand
* Additional information about menus and game pieces and will be provided to the user with mouse rollover.

## Reliability

* Server will be backed up so that it can be restarted upon crash or closure

## Quality

* The user will not detect any bugs in their gameplay experience.

# Graphics

The game will be played in a 2D bird's-eye view similar to what is seen.
  
[[Visual Style Reference]]
  
# Priorities

## High Priority
 * Map
 * Real-time Movement
 * Multiplayer
 * Day/Night Cycle
 * Combat
 * Quality
 * User Interface

## Medium Priority
 * Item Collection
 * Inventory
 * Belt
 * Performance
 * Usability
 * Graphics
 * Item interaction

## Low Priority
 * Item Crafting
 * Construction
 * Equipment
 * Gender Selection
 * Safety
 * Player Levels
 * Reliability

# Out of Scope Features

We have decided not to include these features for this semester.

* Customize your character (appearance and occupation)
* Server optimization to 100 players
* Sound FX
* Music
* Animation
* Chat
* Player vs. Player Combat
* World Generation
* Additional Combat Actions
* Skill Influence