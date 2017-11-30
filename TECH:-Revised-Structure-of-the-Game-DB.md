Tarnished Tale is, like virtually all games of the genre, essentially automation and game refereeing wrapped around - and controlled by - a database, in this case provided by sqlite3 via the python module of the same name.

Early attempts at designing the game relied on faulty assumptions, breaking up the DB into segregated DBs. When this was discovered to be undesirable, they were merged. However, the ad-hoc creation of tables in the DB also proved fruitless and development had to stall until the entire DB could be designed as a whole.

The present DB structure is below, in the form of a list of their names and columns, with pk(Primary Key) and fk(Foreign Key) values noted. This structure is yet another variation on what I suspect is a very common way of drawing up such DBs.

|Name|Primary Key|Additional Fields|Purpose|
|----|-----------|-----------------|-------|
|USERS|userSID(int)|userID(str), hashPWD, isAdmin, isMod, isBanned, banExpy, 2FAEnabled, 2FAToken|A complete accounting aof all users and their access levels and credentials.|
|CHARACTERS|charSID(int)|charName, fk(USERS.userSID), shortDesc, longDesc, Race, Gender, HPMax, HPCur, STR, DEX, WIS, CON, INT, CHA, FOR, WIL, LUCK| Top level character information and ownership controls. Any character data that doesn't rightly belong on another table.|
|SKILLBASE|skillID|skillName, helpText, baseScore| Core rules as relate to skills and their consequential help text data. Defined in $mod-skills.dat|
|SKILLSCORES|N/A|fk(CHARACTERS.charSID), fk(SKILLBASE.skillID), score| Scores of each character in each skill. Populated on generation and updated during the training function|
|SWITCHBASE|switchID|purpose|A database containing all in-game switches designated by ops during game development, with an operator-defined note on their purpose.|
|CHARSWITCHES|N/A|fk(CHARACTERS.charSID), fuk(SWITCHBASE.switchID), bool| A collection of all in-game switches and their states relative to each character. Intended to be used for state control but presently unimplemented|
|CASHBASE|currepID|currepName, helpText|A general holding area for the help information related to all currencies and reputation scores associated with the cost() and reward() functions.|
|CASHSCORES|N/A|fk(CHARACTERS.charSID), fk(CASHBASE.currepID), quantity| Currency and reputation scores for individual characters.|
|ATRIBASE|atribID| atribName, helpText, effects| A complete list of attributes (active and passive) and their help text. "effects" can be NULL or relate to something executable.
|ATRIBSCORES|n/a| fk(ATRIBASE.atribID), fk(CHARACTERS.charSID), expy| The current attributes applied to each and every character and their expiry (if permanent, 0)
|ITEMBASE|itemID|itemName, lookDesc, helpText, startingUses, equipsTo, isWeapon, weaponType, defense, attack, effect| A database of all items in game.
|ITEMSCORE|n/a| fk(CHARACTERS.charSID), fk(ITEMBASE.itemID), quantity, equippedSlot, remainingUses, modDef, modAtk, modEffect| Instantiated inventory of all characters, including fields to allow for modified item scores in the case of equipment enhancements applied.|
|$WORLD|roomSID|name, desc, listContents, listStaticNPCs, listExits, listScripts| A world table is created for each world directory in the game data folder. The design of this table is potentially subject to change as future functions are introduced.| 

*Note: the switch system may go unusued as other methods of story progression tracking exist, but it is a good way to track quest completion and the like so it may remain used regardless*