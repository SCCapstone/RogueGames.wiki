## Crafting 
1 At least 10 crafting recipes with materials obtainable in game. Planned recipes for now include stone sword, iron sword, steel sword, bow, stone arrow, iron arrow, steel arrow, backpack, torch, book.
*   1.1 Ability to craft in grid style and alchemy style. Can put items in a square to combine and can put them on each other to combine.
*   1.2 Ability to switch from grid crafting to alchemy style. Have a key such as “b” set to switch the grid at the bottom to a bubble where two 
*   materials can be combined at a time.
*   1.3 Hotkey working for instant crafting. Players can choose recipes that they can make with one button as long as they have materials in their 
*   hotbar.
*   1.4 An interactable crafting item in some rooms that hints at new crafting recipes. Something like a crafting table with a sketch and one ingredient 
*   already present. For example, a sketch of a steel sword with one piece of steel in requiring the player to add a plank and another piece of steel.
*   1.5 Recipe book to store previously made recipes. Include a way to save the recipes the player uses in their runs and add them into the list the 
*   player can choose from to bring with them into future runs.

## Combat
1 Player controls
   * 1.1 Movement with WASD or analog stick
*    1.2 Attacking with mouse or analog stick (melee and ranged)
*    1.3 Dodging into current movement direction with lctrl or button
*    1.4 Picking up items found in the level into the hotbar
*    (later goal?) 1.5 Locking on to enemies will keep the player aimed at that enemy
2 Enemy behavior
*    2.1 Enemies will move around the level and about the player based on
*    their different AI schemes
*    2.2 Enemies will attack the player based on their AI scheme (multiple fast
*     melee attacks, slow ranged attack, etc.)
*    2.3 Enemies will be orchestrated by an aggression system that monitors
*    combat factors (player health, enemy count, etc.) and controls when
*    enemies move and attack
*    2.4 Enemies will spawn at stable rates so the player isn't overwhelmed
*    in levels where spawning occurs
*    2.5 Different enemy types will be used together to balance combat in
*    a level to keep the player occupied
*    2.6 Enemy stats will be reflected in their behaviours (speed, damage
*    of attacks, resistance to effects, health, etc.)
3 Weapons
*    3.1 Both melee, ranged, and AOE weapons will work correctly
*    3.2 Weapon damage and effects will be calculated when attacking enemies
*    (base damage, multipliers, debuffs, etc.)
*    3.3 Weapon attack speed will control how frequently a player can attack
*    (later goal?) 3.4 Weapons will deteriorate with each successful attack

## Interactables
1 At least five interactable items for the player in the world this would be an alter, door, chest, dead body and crafting item:
*    1-1: The alter would be an interactable that would be where the player upgrades their ability and would have an ability tree
*    that is persistent till a new game. And when interacted with would pause the game and open a menu for the skill tree.
*    1-2: The door would be locked for the player till they either clear the room of all enemies or find a key and open the door.
*    The door would be a simply use button to press to interact with. Once open it will remain open
*    1-3: The chest is the location of the key in the room to move to the next level. At least three different designs for the chest
*    for the different themes of levels. It would be an interact button which would give them a key variable as true but not be an
*    item that takes up space
*    1-4: The dead body of the player will be placed where the player was killed and randomly have different items from the
*    player's inventory. It would also have a key if the player died with the key to the next door. It would be a use button to
*    interact with and automatically places the items in the players inventory.
*    1-5: The crafting interactable would be as described in crafting requirements 1-1 section

## UI
1. In-game UI
* 1.1. Health points: Measured by a counter variable, -X on hit. (Each heart = 2 points)
* 1.2. Philosopher stones: Measured by a counter variable, -X on use or death.
* 1.3. Inventory: Object array or linked list, begins empty but slots fill up with new item X or adds +1 to existing item Y if the item is already carried.
* 1.4. Weapon: Object variable, begins null but is replaced with the last weapon crafted by the player.
* 1.5. Sticky Notes: implement x3, pop-up and remain on screen when acquired through gameplay. (Possibly slides off-screen, could be distracting to the player.)
* 1.6. Crafting square: Interface for the Player to access the Crafting system, heavily dependent on how the Crafting system is implemented.
* 1.7. Location: Location label variable (basic String) appears in a pop-up when idle or entering a new area.
2. Pause Menu
* 2.1. Pausing: Accessed via a dedicated pause button, stops all activity mid-game and allows Player to navigate the menu freely.
* 2.2. Menu options: List of options and submenus navigated by Up/Down/Enter keys (or whatever controls we settle on).
* 2.3. Notebook: Unique menu consisting of two arrays/linked lists, one to track all Crafting recipes and one to track the Crafting recipes that the Player has found so far. Allows the Player to scroll through all the recipes in order. (Recipe #7 appears as ???? if undiscovered, shows full recipe if found, located on page two of the Notebook)
* -- 2.3.1. Possibly a single array/linked list that also has Boolean variables to track if “IfDiscovered” is true or false for each recipe.
* 2.4. Options: Unique menu consisting of another list of options, connected to game settings such as changing the volume of the game or the screen resolution/display mode.
3. Main Menu
* 3.1. Menu options: List of options and submenus navigated by Up/Down/Enter keys.
* 3.2. Continue?: Submenu option after selecting “Start” option on the MM, appears only when the Player has a run-in-progress saved. Plays a lot into when the Player is allowed to save, puts them back where they were at save/at the beginning of the level they saved on.
* 3.3. Notebook: Unique menu consisting of two arrays/linked lists, one to track all Crafting recipes and one two track the Crafting recipes that the Player has found so far. Allows the Player to scroll through all the recipes in order.
* -- 3.3.1. Possibly a single array/linked list that also has Boolean variables to track if “IfDiscovered” is true or false for each recipe.
* 3.4. Stats: Unique menu consisting of a single array/linked list that tracks particular stats pulled from player progress that replaces on higher values. (Play Time: 0:00 -> 1:23 -> 2:34…)
* 3.5. Options: Unique menu consisting of another list of options, connected to game settings such as changing the volume of the game or the screen resolution/display mode. Also features a button to delete all data (along with a confirmation menu or two.)