# Skills
*See Also: [Skills of the Core Module](https://github.com/ZAdamMac/Tarnished-Tale/wiki/Skills:-Skills-of-the-Core-Set)*

If aptitudes can be considered the base of most of the character statistics, than skills are perhaps their most important derivative. Skills are, at present, the only stats a character can permanently raise or lower. They're important classifications of specific abilities the character might have, whether used in concert with a capital A-Ability, or simply as a special kind of skill check for a certain type of behaviour.

Even in grindy games, the skills are important as all of the character's To-Hit percentages are found in the relevant weapon skill's score.

## How do skills work?
Essentially, a character's skill is a numerical value from 0 to 99 that represents their percent chance of successfully completing some task, as befits that skill. Since skill checks can be modified by a difficulty factor, this means that even characters with the maximum score of 99 are never guaranteed success.

Each time a skill is used, there is a small percent chance determined in part by the check's difficulty factor and the character's luck that that skill will be permanently increased. These increases are the primary form of character advancement in the game.

## What are the Skills?
The skills are discussed in full across the above link. Other skills may be added to the game by additional modules or sufficiently python-fluent Operators. The skill descriptions and their associated abilities are included in module's `*-skills.dat` file.

## Skills and Abilities
Some skills are described as having certain abilities associated with them - those abilities have special checks that require special commands on the character's part and special coding in the game back end, which is why those skills are best modified rather than removed completely.

The success and failure of a given ability is dependant on the associated skill score. Ability uses allow the same advancement chances as ordinary skill checks. In addition, a player can only use the ability associated with their skill if their score in that skill is greater than 0.

# Setting Skills at Character Creation
Skills are purchased using linear point buy - one skill point for each point purchased. After attribute point buy, the game calculates a character's skill points pool by taking the `Skill Multiplier` and applying it to their score in the INT attribute. By default, this value is 4, yielding a possible range from 32-72.

Before the player begins point buy, the skill base scores are calculated - in several cases these are fixed starting values, but the game also allows them to be multiples of the score of any of the attributes. This is most evident in the case of the weapon skills.

The player may spend as many of their skill points as they like on any of the skills at character creation. However, the skill system has a hard-coded ceiling value of 70 during character creation, meaning that no one skill can be increased above that value.

# Raising Skills during the Game
Skills will rise naturally during the ordinary course of adventuring. Each skill is expected to have a "native rate" at which learning occurs - though this is yet to be coded for in the game. Each time a skill is used, the effective rate of the Native Rate, Difficulty Factor, Skill Score, and Character Luck is taken by a to-be-determined formula, and converted to a percentage value. If a random integer less than the Effective Rate is generated, the skill is advanced by 1 point.