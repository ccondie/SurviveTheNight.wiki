# User

## Choose Gender
* Currently: choose between male or female
* Consider: instead of gender, players choose between 6 different colors of hair (red, yellow, green, blue, black, white), and there can't be duplicate colors in the same game

## Join Game
* Currently: join a game

## Create Game
* Currently: user becomes host and creates a game

## Leave Game
* Currently: user leaves the game. If the host leaves the game, everyone gets kicked out, but the game can be resumed later

## Load Game
* Currently: not a thing
* Consider: host revives old game and starts him out as the sole player, with others having the option to join

# Player

## Move To Location
* Currently: move to where user clicks. Single click to walk, double click to run.
* Consider: 
  * make sure the "move button" is different than the "shoot" button, to avoid walking right up to a zombie if the user simply mis-clicks
  * hold down space bar to run. This prevents client from having to wait ~300ms every click to determine if it was a double click.

## Attack
* Currently: left-click on zombie to attack. Player will move just inside the required range (determined by his current weapon) to attack
* Consider:
  * give margin of error for user mis-clicking on zombie (if they mean to shoot a zombie with a long-range weapon but accidentally click right next to it, they will move right next to the zombie)
  * make move button different that shoot button (e.g. left click to move, right click to shoot)
  * player shoots in straight vector towards where they click, whether there is a zombie there or not. Guns hit first object in path, while grenades get lobbed directly to where they click. This implies a different moving button and shooting button

## Receive Damage
* Currently: whenever zombie occupies adjacent square

## Collect Item
* Currently: single click on item, then it goes to player inventory

## Craft Item
* Currently: right click on item in inventory to show menu of items it can be crafted into. Newly crafted items go into the inventory.

## Drop Item
* Currently: right click on item in inventory to show menu of options, one option will be to drop the item. The item will appear on the map in front of the player.

## Arrange Items in Inventory
* Currently:
  * Move item from inventory to belt (and vice versa)
  * Move item from inventory to equipment (and vice versa)
  * Rearrange order of belt
  * Cycle active item in belt
* Consider: hot keys for cycling active item in belt (e.g. Q and E)

## Place Item
* Currently: not the same as dropping, "placing" means putting an item on the map that others can interact with, but not pick up (like a turret, a newly crafted door, etc.)

## Interact With Item
* Currently:
  * Left clicking on item performs default action
  * Right clicking on item prompts menu of options for interaction (if there is more than one)

# Stamina
* Currently: not defined
* Consider:
  * Stamina works as a "boost". Players use stamina to do "extra" tasks like running. Once stamina runs out, they can no longer perform extra tasks. Stamina recharges slowly and steadily of its own volition.
  * Stamina restricts all movement. Players use more stamina running than walking. Stamina recharges slowly and steadily of its own volition. However, after the player has moved, stamina waits 2-3 seconds before starting to recharge.

# Game Mechanics

## Switching to day
* Currently: not defined
* Consider:
  * once the last zombie is killed
  * after a certain time limit

## Switching to night
* Currently: one daytime timer runs out
* Consider: how long is this timer?

## Zombie movement
* Currently:
  * Zombies move in random vectors
  * Zombies are attracted to sound, sight, and smell

# Layout of Menus on Screen
