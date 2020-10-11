
1. Basic UI - The Game should have a dynamically-updated UI with all relevant information on it. 
- 1.1 Health -> Have 'Hearts' represent current and max health from internal counter
- 1.2 Lives -> Have a counter/meter for lives the player has from internal int. 
- 1.3 Inventory -> Have a hotbar/inventory the player can interact with from an internal linked-list
- 1.4 Weapon use -> Have a display for the current weapon selected from private player object. 

2. Simple Combat - The Player should feel good moving and attacking
- 2.1 Movement -> The player should have crisp and intuitive movement with WASD
- 2.2 Attacking -> The player should be able to attack  and aim with weapons by using Left Mouse
- 2.3 Dodging -> The player should be able to 'dodge', giving them frames of invincibility and a quick speed boost in a single direction
- 2.4 Durability -> Weapons degrade with each use and eventually break

3. Simple Enemies - There should be basic enemies which attack the player and can die
- 3.1 Movement -> The enemies should move aggressively toward the player
- 3.2 Attacking -> The enemies should attack AND damage the player
- 3.3 Death -> The enemies should die after taking a set amount of hits. 

4. Basic Crafting - the player should be able to combine ingredients into simple weapons. 
- 4.1 Ingredients -> The player should be able to walk over ingredients to pick them up and put them in the inventory.
- 4.2 Box Crafting -> The player should be able to drag multiple ingredients in a grid and press a button to combine them, consuming them and creating the new item.
- 4.3 Recipes -> There should be multiple recipes the player can use (5). 
- 4.4 Alchemy crafting -> The player should be able to craft in a freeform style by dragging ingredients onto each other in an open window.

5. Interactables - there should be simple objects in the world the player can use to enhance their character and progress through the game
- 5.1 Skill Increaser -> (Or Altar) The player should be able to interact with this object and have a  pop-up window where they receive some sort of bonus to their stats (i.e. speedup, health up, etc). 
- 5.2 Door & Key -> The player should be able to pick up a key (or more) and then have it be consumed to open up a new path. 

6. Basic Sprites - There should be a unifying style/spritesheet that has images and animations for the current systems
- 6.1 Player sprite
- 6.2 enemy sprite
- 6.3 Wall & floor sprites
- 6.4 Item sprites
- 6.5 Weapon sprites
- 6.6 Interactable sprites

7. Basic sounds - There should be a simple backing track and a few sound effects while playing the game
- 7.1 Backing track -> the game should continuously play a thematic song in the background
- 7.2 Sound effects -> There should be a sound effect when the player attacks, an enemy dies, or something is crafted. 

8. Pause menu - the player should be able to press esc and pause the game with a menu.
- 8.1. Pausing -> Accessed via a dedicated pause button, stops all activity mid-game and allows Player to navigate the menu freely.
- 8.2. Menu options -> List of options and submenus navigated by Up/Down/Enter keys (or whatever controls we settle on).
- 8.3. Notebook -> Unique menu consisting of two arrays/linked lists, one to track all Crafting recipes and one to track the Crafting recipes that the Player has found so far. Allows the Player to scroll through all the recipes in order. (Recipe #7 appears as ???? if undiscovered, shows full recipe if found, located on page two of the Notebook)
* 8.3.1. Possibly a single array/linked list that also has Boolean variables to track if “IfDiscovered” is true or false for each recipe.
- 8.4. Options -> Unique menu consisting of another list of options, connected to game settings such as changing the volume of the game or the screen resolution/display mode.

9. Main Menu - There should be a main menu page to greet players upon opening the game. 
- 9.1. Menu options: List of options and submenus navigated by Up/Down/Enter keys.
- 9.2. Continue?: Submenu option after selecting “Start” option on the MM, appears only when the Player has a run-in-progress saved. Plays a lot into when the Player is allowed to save, puts them back where they were at save/at the beginning of the level they saved on.
- 9.3. Notebook: Unique menu consisting of two arrays/linked lists, one to track all Crafting recipes and one two track the Crafting recipes that the Player has found so far. Allows the Player to scroll through all the recipes in order.
-- 9.3.1. Possibly a single array/linked list that also has Boolean variables to track if “IfDiscovered” is true or false for each recipe.
- 9.4. Stats: Unique menu consisting of a single array/linked list that tracks particular stats pulled from player progress that replaces on higher values. (Play Time: 0:00 -> 1:23 -> 2:34…)
- 9.5. Options: Unique menu consisting of another list of options, connected to game settings such as changing the volume of the game or the screen resolution/display mode. Also features a button to delete all data (along with a confirmation menu or two.)

10. Advanced Crafting - There should be stored recipes and Sticky notes the character can use to craft quickly. 
- 10.1 Recipe book -> store previously made recipes. Include a way to save the recipes the player uses in their runs and add them into the list the player can choose from to bring with them into future runs.
- 10.2 Sticky Notes -> implement x3, pop-up and remain on screen when acquired through gameplay. (Possibly slides off-screen, could be distracting to the player.)
- 10.3 Additional Ingredients and Recipes - there should be more and more recipes and ingredients, with crafting trees to create more complex weapons and items (at least 10-15 ingredients, multiple types and stages of weapons. 

11. Advanced Combat - There should be multiple different types of enemies with differing AI, differing weapons, and a nemesis system. 
- 11.1 Have Multiple enemy types with unique AI (10 to 15)
- 11.2 develop unique sprites for enemies. 
- 11.3 More weapons -> Make at least 3 different types of weapons / damage types to exploit weaknesses. 
- 11.4 Develop Orchestrator -> Make an overarching AI system that controls groups of enemies, maintains challenge for player without overwhelming. Essentially simulate overarching strategy from enemies. 
- 11.5 Develop Nemesis System -> 'Upgrade' enemies which kill the player into mini-bosses and possibly boss monsters. 

12. Advanced Sprites - Make more complex and interesting sprites for monsters, weapons, ingredients, and interactables

13. Advanced Sound/Music - Add more sound effects to enemies, Player, items, interactables, Weapons, etc. 
- 13.1 Sound Effects-> Add sound effects for weapons/enemies/items
- 13.2 Music -> Add more music to the game

14. Advanced Interactables - add more in-world objects for the player to use
- 14.1 The dead body of the player -> placed where the player was killed and randomly have different items from the player's inventory. It would also have a key if the player died with the key to the next door. It would be a use button to interact with and automatically places the items in the players inventory.
- 14.2 Crafting Interactable -> An interactable crafting item in some rooms that hints at new crafting recipes. Something like a crafting table with a sketch and one ingredient already present. For example, a sketch of a steel sword with one piece of steel in requiring the player to add a plank and another piece of steel.

The proof of Concept will cover 1 through 7. Further systems can be developed in the future. 