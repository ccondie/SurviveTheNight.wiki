## View Screens Overview
The game will have the following view screens: 
* Map Screen
* Inventory Screen
* Select Item Screen
* Belt Screen (which is in the bottom left corner of both the Inventory and Map Screens)
* Main Menu Screen.

## Map

In the Map Screen, the user can double left click to move the character to a certain tile, or as close as possible. Right click will open a context menu on that tile from which interaction options can be selected. Single left click will cause the user to use their primary item(s) in the direction clicked. All buttons will only require a single left click.

The user can click the Inventory button to open the Inventory Screen and the Main Menu button to open the Main Menu Screen. If the user is standing on top of an item, the Take Item button will appear. The user can click it to take the item instead of moving and right-clicking. Should the user ever attempt to take an item that is actually a stack of items, the Select Item Screen will appear so the user can choose how many of the items to take.

An early concept of the Map Screen can be seen below, first out of context, and then in context. The Belt Screen is in the bottom left corner, and above it are the user's health and stamina bars.

[[https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/ui/in_game_ui.png]]

[[https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/ui/in_game_ui_in_context.png]]

## Belt

The Belt will consist of 6 items which can be single left clicked to make the player use the item clicked when in the Map Screen. The buttons can also be left dragged to reorder them.

## Inventory

In the Inventory a player can click an item to select it. Selected items will display items available to be crafted from them in the Crafting Section. The player can also left drag items to exchange them with Belt Screen. The player can also drag items onto the Equipment Section to exchange them as well.

## Main Menu

The Main Menu will consist of a black screen with a column of buttons in the middle. Depending on if a game is open or not, some of the buttons will be enabled or disabled.

## Select Item

The Select Item screen will be a modal overlay on the Map Screen that shows the items available to be taken, a Select Button or a Cancel button. Clicking an item type will toggle it as selected or not selected. If an item type is selected, +/- buttons will be available on the side for the player to chose how many of that item to take if more than one is available. Everything available will be toggled selected on default. The weight of the items selected will also be displayed.

## Inventory Interface
[[https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/ui/inventory_ui_equip_mock.png]]
Above is the inventory UI. It provides a space for item storage and avatar equipment selection.

### Inventory UI in context
[[https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/ui/inventory_ui_in_context.png]]

