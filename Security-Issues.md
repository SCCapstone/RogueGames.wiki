Our app, as a separate, offline executable, will not directly look to interact with our User's personal data, nor will it seek to modify any portion of their computer hardware beyond installation and internal memory storage. However, it is still important to identify if any opportunities in the app will arise to interact with this data and make sure they cannot be abused.

Unity itself is a tried and tested development environment that has been affected by very few security issues over the years; however, they do still occur. Developers in RogueGames should:

* Make sure to use updated versions of the Unity Editor
* Keep up with official warnings and documents about possible attack vectors
* Follow the ([Unity Best practices](https://github.com/UnityTech/unity-ssdlc/blob/master/Overview.md)) in their Secure Software Development Lifecycle (SSDLC)

When developing portions of the game that store information such as profile completion, inventory, recipes found, etc., Developers should make sure Information is stored safely and effectively so as to not access unwarranted locations. Additionally, make sure to be transparent when saving data such that the users will know what data belongs to the game. Keep in mind:
* Structure code to prevent memory leakage
* Gracefully close the process under extreme loads
* Only interact with game-relevant data

Additionally, watch out for User input. Make sure to:
* Sanitize any input users might provide
* Watch out for and prevent crashes from odd behavior in-game
* Identify where users may unintentionally place sensitive data

Make sure to keep in mind that security is a huge demand of any application, and cannot be taken lightly. 