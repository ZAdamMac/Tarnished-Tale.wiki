While user registration is a relatively simple process - so simple it was the first feature implemented after the websockets server loop - generation of new in-game characters turned out to be a little more finicky. The first attempt at a character generation process involved an unweildy, 300+-line class that behaved as a character sheet, which a special function would modify programatically before calling a method on the characterSheet class which would cause it to dump all of its data into the database.

While the Character Sheet Paradigm makes a lot of sense from the perspective of translating pen and paper mechanics into a computer-adjudicated game, this turned out to be the Wrong Thing. Thus, a new method of handling the problem is being used instead.

# Character Generation - A Programmatic Look
## How do we know who is doing what?
Under the old method, the character-generation task was passed the socket object that represented the connection between the user and the server. It was thought that doing this would hold enough state information to allow taskCharacterGenerator to have exclusive control over the connection, thereby implicitly leaving the user in the Character Generation state. This approach was never proved nor disproved to work.

However, a simpler-to-debug solution would be to create a dictionary in the `server` process which holds the state of each character - technically, this dictionary already exists in the form of the massive socket-to-user dictionary. Simply changing the username to be a single value in a tuple which also includes a state indicator string would be sufficient for this purpose.

For example, when parsing a user's input, the function responsible could check to see the user's state in order to simplify searching for the right function to call to deal with their input.

Such a string could also be used to figure out where in the character generation process the user is, this allowing a simpler handler design.

## The Character Generation Process as Seen By The User
### Step 1: Character Naming
The first step will be to name the character. This is a simple step that would require only to fetch the character's name, and confirm it is unique by checking to see if it is already present in the database. If desired this could even be done with a config flag to obviate the check for uniqueness - the structure of the game DB is such that the character's names are not necessarily unique values (there is a characterSID unique key instead).
### Step 2: Selection of Race
If multiple races have been loaded into the game database the next step would be for the player to select their race. When entering this step the user would have to be presented with a list of races to choose from. A command would be necessary to display the specifics of each race (their aptitude changes, flavour text, etc). Another command would then set the race and begin step three.
### Step 3: Aptitude Point Buy
Aptitudes are assigned by point buy by default. In order to do this effectively the APB system would have to both display their current values, some information on cost, and allow a simple way to add and subtract points from each aptitude. This was previously coded on the dev branch to some satisfaction, but as the changes have been reverted I'm no longer certain the code is still accessable.
### Step 4: Skill Point Buy
Essentially the same as Aptitude Point Buy, simply handling a different set of values and using different math.
### Step 5: Fetch Flavour Information
We need to offer the user an opportunity to set the long and short values, set their pronouns and gender string, and some other flavour values stored in the database.
### Step 6: Final commit
While changes were being written to the database as the player went through the chargen process, a final step would be for them to commit to their decisions before kicking them out of the character generation process permanently and locking their changes in. This step would also calculate their derived statistics and commit those.

## Ancilliary Considerations
- How are skill, aptitude, and race descriptions loaded into the Database?
- How are the above displayed?
- How are the pointbuy values and ranges stored?
- How are other multipliers stored?