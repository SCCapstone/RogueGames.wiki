**Place for weekly meeting logs**
## Team Meeting 29 Sept 2020 Report ##
*Team Meetings are moved to Tuesday, 11:30am EST*

This meeting provided a retrospective on the design milestone and laid out the next two goals for the project. 

Previous week:
Everyone was able to get a fairly in-depth design document for their individual systems. Mark will compile personal logs for Vidal's progress report. 
Additionally, everyone agreed to stay with their design system for proof of concept development.

This week:
Goal one: [Requirements page](https://capstone.cse.sc.edu/milestone/requirements/)
Everyone will have to convert their design documents into a list of goals focusing on how to implement their system. Basically, break down each section of the task, then create a sub-list of how that will be created.
Example: UI/Menus
1. In-game UI (Focus on doing x and y in order to implement)
1.1. health bar (Probably made with an array, or something
1.2. inventory
1.3. sticky notes
2. Pause Menu
2.1. ~
2.2. ~
2.3. ~
3. Main Menu
3.1. ~
3.2. ~
3.3. ~

Make a draft of your design requirements by next Tuesday, so that the group can come together and make a full Proof of Concept requirements list. 

Goal two: [Research](https://capstone.cse.sc.edu/milestone/research/)
This is INDIVIDUALLY GRADED!!!
Everyone will have to [make their own repository](https://capstone.cse.sc.edu/milestone/research/#deliverables) through the capstone site. This repository should contain a basic Unity project with two main things:
1. This should have a movable character. Nothing too complex, just make sure you can work in the environment
2. a basic prototype for your subsystem. Have an initial example of how your system will work to allow you to familiarize yourself with Unity. This prototype doesn't have to be the full system, but it must be more than a 'hello world.'  Take this time to mess around in Unity so that you will know how to contribute to the main project. 

Try to make your GitHub repository and start working on basic movement for this week. You will want a base to work from for developing your prototype in the coming week. 

NOTE: Try to get in touch with Alex by Saturday, preferably when you are writing your personal log. This will allow them to make sure everyone is on track and help out where it is needed. Treat it as a soft-deadline; have as much work done as possible when meeting so that you can discuss and check-in. However, it is understandable when too much happens in a week. Check-ins are so that Alex knows what work you have done and can plan accordingly. 
When contacting Alex, please make a little note:
A. List of what you did/worked on (Its okay to say nothing)
B. List of tasks for you to complete next (there is always something to do)

First priority is the requirements draft, as we need to meet about that. Individual work needs to be done by Oct 11th. 



## Team Meeting 21 Sept 2020 Report ##
This meeting brought together group brainstorms and defined the wireframe project design description the team will use. 

Previous week:
The team brainstormed ideas for mechanics and systems the game will embody, including crafting, combat, interactables, and Menu/UI design. 

Crafting:
After discussing various options, the team decided to go with a hotbar-only inventory and a 'freeform' crafting system. All resources will be stored in small stack sizes, and the player will have to manage their 9-10 slots with which materials they wish to keep. Opening the crafting menu will repesent a freeform workplace where items can be dragged on top of each other and combined, or split (using a double-click?). This would be similar to the old alchemy mobile games without the problem of items getting cluttered there. Items will be returned to the hotbar when the crafting menu is closed. The player will be allowed a few sticky notes with labelled recipes they can follow, and potentially these can have hotkeys to auto-craft them. Additionally, the notebook may be filled out manually by players, allowing them to inscribe sticky notes. THis could be a Completion idea (collect and inscribe all the recipes in game)


Combat:
The combat will be focused on an absolute movement system (using wasd, possibly implementing a polar lock-on system). Enemies will emphasize certain characteristics and have design weaknesses for the player to exploit (low health swarm, slow and bulky, fast and weak, etc). Basic attacking items will include swords, bows/crossbows, and thrown potions. Potions may also be applied to different items to give them effects. 

Interactables:
Interactables will be out-of-combat objects and benefits that the player can use. Ideas include: altars to enhance crafting, locked doors with certain themes, previous bodies of the player, and stairs to the next floor. Additionally, there may be interactables relating to other systems: a scribes desk to record recipes, a crafting bench, a combat challenge, etc. 

Ui/Menu:
The Menu should follow a UX flowchart with similar structure as the analyzed games. This contains a main menu with submenus detailing: Ways to start a new game/continue, Player statistics (deaths, wins, enemies slain, etc), The recipe notebook (list, possibly organized by tags?), game options(graphics, audio, controls), and a quit option. The Pause menu should provide access to the recipe notebook, all options that can be changed in-game, and possibly the player stats. It should also provide a way to exit a run (and maybe save it? to work on later).
The in-game UI should provide a way to access the inventory/hotbar, crafting interface, display the player health/lives, and open the pause menu. 

Design (week 2/2):
For this week, the team should develop wireframe examples of their systems. Assignments are the same as last week (Combat -> logan, Crafting -> lukas,  interactables -> mark, Ui/Menu-> James, Help/Critique-> Alex). Use one of the design systems Vidal has [here](https://capstone.cse.sc.edu/milestone/design/) and use it to develop the wireframe. Additionally, provide text descriptions of how each portion works. The basic idea is that a person could look at this and basically know how the game can be played. For example, the crafting system would show the inventory, the player dragging two items up to the workplace, dragging one item onto another, the items combining, and the player dragging the result back into their inventory. Make sure that the systems will be easy to understand and work on. Refer to [Vidal's requirements](https://capstone.cse.sc.edu/milestone/design/#grading-rubric) for guidelines on what is needed. Please also contact Alex for critique or aid in completing the task. 

Everything should be completed by friday/Saturday and posted in your issue threads. This will allow us to compile the final design wiki page(s) for the deadline by Sunday (sept 27). Also, continue working on Unity tutorials, time permitting. 

## Team Meeting 14 Sept 2020 Report ##

This meeting focused on the next milestone due in 2 weeks: design. Main goals are to get a user-flow down and make sure each gameplay action has an identified procedure.

Previous Week:

The Previous week, we Created our Personas and User Stories, making sure we have proper coverage of potential players. 

Design (week 1/2):

This week will focus on brainstorming and sketching out ideas. We identified 4 main areas to look at:
1. Combat: an essential gameplay loop, this should be easy to glance at and unserstand. Make use of common Archetypes (Knight, archer, thief, mage, etc) and Sillhouettes (Bulky, slim, robed, crouched, etc) to make sure a knowledgeable player can instantly identify enemies, and new players can make easy assumptions. The same idea goes for weapons/systems, though it is less impactful. 

2. Crafting: The other half of our Primary gameplay loop. This should focus on unique resources and logical ways in which they combine. Brainstorm what themes items have. COme up with crafting methods (Minecraft style? Click-and-drag? menu selection?), and prioritize player understanding and interaction. 

3. Interactables: Part of the secondary gameplay loop. WHat does the player do when not fighting? Are there shops? NPCs? Altars? Chests? Locked Doors? WHat does it look like? how does the player interact with it? What will the player assume about it?

4. UI/Menus: Overarching, part of every loop. How does a player see their health (Is it a bar that fills up? Individual life points? does the screen get a red border?), how does a player see resources? (inventory with limited slots? resource counters?) what does the pause menu look like? Main menu? Remember that players may need to come back to a game after a while, but balance that with gameplay concerns. If the pause menu is minimal, players can (and will) abuse that and plan out strategies for the room upon entering. Is that okay?

Deliverables should focus on what a screen looks like. A good idea would be to make a "screenshot" and then sketch how the player moves on it/moves their mouse on it. Collaborate with each other to make sure you dont hog resources unintentionally (I.e. if both crafting and combat are completely mouse based, a player wont be able to do both at the same time. Maybe thats a potential decision in gameplay though?) Sketch up random ideas you have, even if its not what you're mainly going for. 

Additionally, keep working with Unity tutorials to become familiar with coding in it. 


Individual projects:


Alex: Brainstorming over Crafting, Interactables, and combat. Make sure they dont hog attention/resources unintentionally. Throw in different ideas and concepts to spice things up. Provide Individual sketches as well. 

James: Work with UI. Mai deliverables should be a Main menu, settings menu, Pause menu, and basic UI structure. Feel free to check in on combat/crafting and collaborate to make sure it all works together. 

Logan: Brainstorm Combat. Look at different games to come up with specific ideas. Decide how the player will interact (will there be a lot of blocking? dodging? damage tanking? battlefield control? All of them?) Try to sketch out each idea, and rely on sketches where you use arrows/comments to show how a combat should play out. 

Lukas: Brainstorm crafting. Develop different ideas for how crafting can be done, and how the player will interact with them. How will they use resources? Clicking, combining, craftong menus? (work with James on that). 

Mark: Interactables. Come up with basic sketches that deliver a concept (Dark, spiky table with blood on it is easily seen as an altar. Demon with a bag of money and display case is easily seen as a shopkeep. etc). Rely on screenshot style art, with minor sketches to show player motion. 

Next week (Sept 21) we will get together and discuss ideas, see how we can combine our ideas into a single document. 


## Team Meeting 07 Sept 2020 Report ##

The team focused on the next milestone, Personas & User stories, in this meeting. 

Previous Week:

	Alex: Got some unity tutorial done, settled on using issues and wiki pages as main discussion pages for ideas. 

	James: Joined some discord communities that seem excited about playtesting, might have a few other resources to look at. 

	Logan: Got git setup with unity using a few ignores/attributes to help out. 

	Lukas: Looked into some 2d libraries, but most were deprecated. 

	Mark: Made wiki pages from meeting report.

Personas and User stories:

In this Meeting, we decided on 3 persona archetypes and 9 User story ideas to use for our focus on possible user demographics. They are as follows:
P1: College Student, likes to play video games, has small and large chunks of time. 
P2: Streamer, plays/entertains professionally, wants viewers to have fun watching, has large chunks of time
P3: Middle Aged Person, video games to destress, only has small chunks of time. 
Mark, James, and Logan will work on specific Personas, respectively. 


User Stories Will focus on:
1: Responsive/clean controls
2: short, entertaining sessions
3: Intuitive, easy controls
4: Fresh, new situations (roguelike)
5: Able to be explored/experimented with (crafting)
6: Emergent Storytelling (nemesis)
7: interesting skill based challenge
8: Strategy-based problem solving
9: Humor
Alex will work on writing these out

Individual projects:
If a member has finished with their required user stories/Persona, they can then work on and develop their individual projects.

Alex: Become more familair with Unity, Check in with Git, Brainstorm design ideas, Manage Issues, aid in other tasks if needed

James: Begin working with Itch.io (make team account/game page), look into other possible playtesting communities, confirm interest

Logan: Work on git branch management, make sure project is easily accessible, make testing branch and subsequent feature branches for design prototyping. 

Lukas: Work on identifying libraries, work on experimental branches to make sure they are useable, become familiar enough to provide support to other team members

Mark: Make wiki pages for Personas/User Stories, Update report, Make sure Progress report for Vidal will be ready. 


## Team Meeting 31 Aug 2020 Report ##

The team focused on the primary milestones for Forming Teams:
1: Everyone has agreed to use the discord, and has exchanged phone numbers.
Alex Johnson: 720 202 0585 (Requests contact be through discord first)
	jvj1@email.sc.edu
	@LibraryOfAlexandria
James: 803-566-1345
	jameset@email.sc.edu
	@ShadeYuki
Logan: 803-743-7914
	lrcorley@email.sc.edu
	@lrcorley
Lukas: 803-414-8706
	lukasm@email.sc.edu
	@lukasmcclam
Mark:  410-949-4988
	mhmccoy@email.sc.edu
	@sharkymark

2:Everyone agreed that team meetings on monday at noon are the best. Please have an area where you can contribute to the conversation and take occasional notes. 

3: A discord has been created and will be used for basic communication purposes. Feel free to contact Alex if there are any requests for channels/features, or for administrative purposes. 

4: Everyone should check the discord and their emails at least once a day, though prefererably twice a day. Please respond to Discord @s or Text messages as soon as possible. 

5: Project description: The game was agreed to focus on an Action Crafting Roguelike (Its like gungeon with crafting!). Specifically, systems should focus on modularity for ease of development. See below Design Meeting notes for full details and ideas.

6: This project will be made in Unity for Windows systems.

7:Team roles are selected as follows:
Manager: Alex
	Host Team meetings, keep them on track. Identify project goals and prioritize deadlines. Provide a helping hand to other members when desired. Communicate with Class Admin (Vidal & TAs)

Quality Assurance: James
	Get playtesters hunt for bugs. Identify Game development resources for testing/idea gathering. Communicate with users to obtain new ideas/changes. Playtest different systems and assure they are fun and conrtibute to the experience. 

Git Master: Logan
	Manage the GitHub Repository, manage issues/milestones. Help create/manage branches for system development. Resolve merge conflicts, aid in creating playable demo states. 

Research: Lukas
	Identify and familiarize self with common game development libraries/methods. Explore potential systems to add to game. Manage inter-library conflicts. Test new libraries. Serve as knowledgebase for new libraries. 

Editor: Mark
	Assemble and manage wiki pages. Create data collections/user guides. Aid researcher/developers in making easily readable APIs/documentation of created systems. 

Form Teams Deliverables:
Change GitHub Name : Personal basis
Add milestones to Repo: Completed by James
Add wiki page, Create Team Organization/project description: Mark. 

Tasks for the Week:
All: do Unity basic tutorial to gain/refresh familiarity. Simple goal is to make a 2d character walk in 2d. Feel free to elaborate as wished, but remember that it must all fit into one project. You might not be able to simply copy/paste. 

Alex:	Maintain goals for game completion, make sure goals align with Class deliverables. Check in with team to provide assistance/revise goals. 

James: 	Identify community resources (discord, reddit, forums, etc) for game testing and design. Contact and ensure posting our game and asking for playtesting will be allowed. Get confirmations from potential playtesters. 

Logan: 	Create and push basic project to git repo for access by remaining team members. Feel free to push basic 2d movement project. Remember this will serve as basis for future work.

Lukas:	Look up systems/libraries already in Unity or commonly used with Unity for 2d game development, specifically roguelikes. Work within them and obtain a graspo of the basic abilites they provide. 

Mark: Create wiki pages required by milestone deliverables. Please also create personal Log wiki pages, make tutorial on log creation/editing. 

Please make sure all goals are done by Friday, September 4th. If a goal cannot be completed, ask for assistance or revision of goal. 


Design meeting notes:
Development Name: Project Brimstone

Main Idea: Action Crafting 2D roguelike. This game will specifically focus on creating solutions on the fly through a crafting system, and then engaging in a battle with room enemies. 

Primary Gameplay loop:
	A player will enter a room. In the room, there will be various pickups and enemies. A player must dodge/block/avoid attacks and obtain the pickups. The player will then use these pickups to make weapons/armor/items. The players will use these unique items to defeat the enemies, after which their created weapons will break. Players will move to the next room. 

Secondary Gameplay loop:
	The player will manage various resources in order to solve each room. Players can potentially obtain rare resources which make more powerful weapons/armor/items, and they will have to decide where to use them. Completing extra rooms may be a risk/rewards system to obtain more resources.  (trading lives for rare resources? give up all sword material in order to make a nuke? etc)

Tertiary Gameplay loop:
	The player will explore a new floor, bringing a small amount of resources from the previous floor to help them. The final goal will be to obtain powerful enough items/resources to beat a final boss. 

Main systems:
	Movement/Combat: The player should be able to move freely within the room and fight enemies. Basic ideas for this is make a player who can move, swing a sword, shoot a bow, and throw a potion. 

	Crafting: One of the main aspects of the game, this should be a snappy and intuitive system to design. Current Idea is to have maybe 3-4 ways to manipulate an ingredient (hold down click, tap click, combine with another resource, etc) to create something new, i.e. tap on an iron ingot to make a blade, combine with a stick to make a sword.
	Add-ons:
	System might have active attention benefits (Active reload from GearsOfWar, i.e. tap a sword in a perfect beat to make it sharper, hold down on handle and release at a certain tome to get more reach). These should be minor bonuses such that players can still succeed without doing this every time
	Recipe book for discovered combos. When a player crafts a certain item, they might  be able to check a book for these recipes. Allow players to have "sticky notes" they can have (up to 4,5,6?) recipes on screen to reference in combat?


	Enemies: Make unique enemy archetypes with certain weaknesses and attack patterns. A knight might rush a player and attempt to swipe a sword at them, while an archer might hang back and shoot arrows, while a wizard might cast spell effects and hide behind cover. Enemies should have specific weaknesses so as to make the player consider them when crafting (i.e dont make the sword so powerful a player can rush and take down any enemy easily). Main idea is to make lives/health an important resource, so it should be possible to completely dodge enemies with a perfectly skilled player. 
	Add-ons:
	Nemesis System: if player has multiple lives, an enemy might get promoted if they kill a player. Might show up as a miniboss or a boss if died to. Enemy becomes a more powerful version and can be fought. (inter-run adaptation, or just present in a single run?). Enemies might have random names to identify them by. 


Theming: An Alchemist goes through the levels of Hell in Dante's Inferno.
	Player might finish a floor by killing a layer leader. Goes to next leader. Eventually kill main lord of hell.
	Enemies might be demons/devils, and inspired by classical forms of devils. 
	Idea is to have a slightly goofy tone: downplay the darkness of the setting. Maybe a boss can put out lines at the beginning of a fight like "Prepare to di- wait, why do you have a nuke!?" or something similar. 
	
	





















