Tarnished Tale is, like virtually all games of the genre, essentially automation and game refereeing wrapped around - and controlled by - a database, in this case provided by sqlite3 via the python module of the same name.

Early attempts at designing the game relied on faulty assumptions, breaking up the DB into segregated DBs. When this was discovered to be undesirable, they were merged. However, the ad-hoc creation of tables in the DB also proved fruitless and development had to stall until the entire DB could be designed as a whole.

The present DB structure is below, in the form of a list of their names and columns, with pk(Primary Key) and fk(Foreign Key) values noted. This structure is yet another variation on what I suspect is a very common way of drawing up such DBs.

# TABLE users
A basic user credential and information management table used mostly for authentication queries.

|Column|Description|
|------|-----------|
|userSID|(PRIMARY) A serial identifier for use as a foreign key on other tables|
|userID|Unique, smashed-case username string. Casing for display purposes is provided as typed on login.|
|passHash|bCrypt-provided string given the uniquely-salted hash of the user's corresponding password.|
|isAdmin|Boolean-as-byte giving the account admin privledges (used in server.py's authAdmin())|
|isBanned|Boolean-as-byte giving the account's ban status|
|banExpy|UNIX timestamp of the moment the ban expires (midnight on day of expiry). May be replaced in a future disciplinary auditing update|
|MFAEnabled|(unimplemented)Boolean-as-byte giving whether or not this account is enabled for MFA.|
|token|The corresponding MFA secret.|

# TABLE characters
A character ownership table giving the list of characters, uniquely-identified, with some of their basic attributes and their corresponding user.

|Column|Description|
|---|---|
|characterSID|(PRIMARY) A serial identifier for use as a foreign key on other tables|
|nameCharacter|The character's name, smashed case. Casing is provided by the user's input on WAKE for display purposes.|
|ownerSID|(FOREIGN users(userSID)) The fk corresponding to the owner on the users table. This is a many-to-one relationship - multiple characters can be owned by a single user.|
|shortDesc|The short description string provided by the character manager and returned whenever a room in which the character exists is subject to a LOOK.|
|longDesc|The long description string provided when the character is specifically LOOKed at.|
|raceSID|(FOREIGN races(raceSID)) The fk corresponding to the character's race in the races table. Multiple characters can all share a common race.|
|gender|The string providing gender for some look calculations and other calls.|
|HPMax|The character's maximum Hit Point score as an integer.|
|HPcurrent|The character's last known hit point value (should be extremely current as all effects that affect this value are meant to commit immediately)|
|STR|The score of the Strength(STR) Aptitude, used in various calculations.|
|DEX|The score of the Dexterity Aptitude, used in various calculations.|
|CON|The score of the Constitution Aptitude, used in various calculations.|
|INT|The score of the Intelligence Aptitude, used in various calculations.|
|WIS|The score of the Wisdom Aptitude, used in various calculations.|
|CHA|The score of the Charisma Aptitude, used in various calculations.|
|FOR|The derived score "Fortitude", used to determine resistance to poison and other effects.|
|WIL|The derived score "Will", used to calculate resistance to shock and other effects.|
|Luck|The base luck score, used to affect, among other things, critical success and failure.|
|factorDef|The sum value of the all inputs to the Defense Factor calculation at the last train(), attribute change, or EQUIP call.|
|dodgeChance|The sum value of all inputs to the Dodge Chance calculation at the last train(), attribute change, or EQUIP call.|

# TABLE skillbase
A simple table of basic skill rule information regenerated on server.py launch.

|Column|Description|
|---|---|
|skillSID|(PRIMARY)Serial identifier of the skill in question.|
|nameSkill|The proper name of the skill. Retained in original case as entered in the relevant *-skills.dat file.|
|desc|The HELP description of the skill in question.|
|strAbilities|A serialized list of the abilities associated with this skill. (To Be Depricated?)|
|scoreBase|A string denoting the formula (in appropriate notation) that will calculate a new character's base score in the skill on character generation.|

# TABLE skillscores
A linked table of skill scores-per-character to be used for the skillcheck functions.

|Column|Description|
|---|---|
|character|(FOREIGN characters(characterSID))|
|skill|(FOREIGN skillbase(skillSID)|
|score|The integer value of character's score in skill.|

# TABLE races
A special table holding all races. Because races directly impact character generation (beyond simply being a factor in skill point distribution) this had to be added to the core game instead of being a module. To be controlled by a *-races.dat file similar to the *-skills.dat file. As few as (1) races may be used in a given implementation.

|Column|Description|
|---|---|
|raceSID|(Primary)Serial identifier of the race in question.|
|raceName|In-character name of the race in question, as it appears in the .dat file.|
|helpText|String to display when HELP RACES $race is called.|
|dSTR|Change to the base STR score to be applied during character generation.|
|dDEX|Change to the base DEX score to be applied during character generation.|
|dCON|Change to the base CON score to be applied during character generation.|
|dINT|Change to the base INT score to be applied during character generation.|
|dWIS|Change to the base WIS score to be applied during character generation.|
|dCHA|Change to the base CHA score to be applied during character generation.|
|nativeAttributes|Serialized String of attributes(SIDs?) to apply to characters with this race immediately upon generation.|

# TABLES switchbase and switchscores
As skillbase and skillscore, these tables (virtually identically laid out) link a database of switches and their purposes with the boolean `state` of each switch for a given character. The code responsible for parsing these is unimplemented, but intends to fail-false.

# TABLE cashbase and cashscores.
A table of currencies, reptuations, and other non-item (but arbitrarily-scaled numeric) properties of a character, the balances of each being stored on cashscores.

# TABLE attribase and atribscores
Virtually the same as skillbase and skillscores, however, attributes, instead of `score`, possess the `expy` property, which is a timestamp of the moment at which they expire.

# TABLE itembase
A large table of all items in the game (see the corresponding *-items.dat file) and their basic rules. Likely subject to revisions in the future as absolutely none of the item management system is actually implemented yet.

|Column|Description|
|---|---|
|itemSID|(PRIMARY) Item type serial number.| 
|itemName|The basic name of the item for the sake of the inventory pretty-printing function and so on.|
|lookDesc|A description to display when the item is LOOKed at.|
|helpText|A description to display when returning HELP ITEM $item|
|startingUses|The base number of uses an item has until it is consumed/destroyed.|
|equipsTo|A slot on the character to which the item equips.|
|isWeapon|A boolean indicating whether or not you can WEILD the item|
|attack|The base damage score of the item in question (usually only populated if a weapon)
|defense|The base input to the Defense Factor Calculation provided by this item, if equipped.
|stringEffects|A seralized string of datfile arguments indicating the effect, if any, the item has when used.|

# TABLE itemscore
A table of instantiated items, likely to be obscenely large. This includes all items that have been instanced by either being placed into a room or a player inventory. A purge is to be implemented during Global Refresh and system boot which shortens the list according to some rules yet to be determined.

|Column|Description|
|---|---|
|itemInstanceID|(PRIMARY) Serial identifier of this exact instance of item.
|item|(FOREIGN itembase(itemSID))
|owner|(FOREIGN characters(characterSID)) If set, indicates that the item is in the inventory of a character.
|location|(FOREIGN rooms(roomUUID)) If set, indicates that the item is loose in a given room, and can be a GET target.
|remainingUses|Uses remaining until the item is destroyed.
|equippedSlot|Slot in which the item is currently equipped, or FALSE
|modDef|This instance's Defense Factor modifier, including other modifying effects upon it.
|modAtk|This instance's damage range, including any subsequent modifiers.
|modEffects|The stringEffects value from itembase, modified according to any changes since the item was instanced.

The remaining tables coded for will be enumerated in this guide as the features they enable are implemented.