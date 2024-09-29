The following are the hashtags that players are allowed to use. Parameters listed inside of parentheses are optional.

# Basic Hashtags

`#roll` `(advantage|disadvantage)` `(dice_value)`<br>
Rolls a die/dice and shows the result. dice_value can be in the following formats 5d20 or d20 or 20


`#generatename` `(male|female)` `(fantasy|modern|scifi|nordic)`<br>
Synonyms: "name", "randomname", "makename", "createname"<br>
Retrieves a random name from a list of names in the specified gender and genre


`#shownotes`<br>
Synonyms: "notes", "viewnotes"<br>
Shows all the notes.


`#note` `message`<br>
Synonyms: "takenote"<br>
Adds the specified message as a note.


`#clearnotes`<br>
Removes all notes.

`#removenote` `value`<br>
Synonyms: "erasenote", "deletenote", "cancelnote"<br>
Removes the specified note as indicated by the number listed in #shownotes.


# Characters
`#setup`<br>
Synonyms: "create", "generate", "start", "begin", "party", "member", "new"<br>
Launches the create character setup.

`#bio`<br>
Synonyms: "bio", "biography", "summary", "character", "charactersheet", "statsheet"<br>
Shows the character's abilities, skills, spells, inventory, and everything else about this character.

`#setclass`<br>
Synonyms: "setclass", "class"<br>
Sets the class of the character for player reference.

`#setsummary`<br>
Synonyms: "setsummary", "summary"<br>
Sets the summary of the character for player reference.

`#sethealth` `value`<br>
Sets the character's health to specified value. It's capped at the character's max health.

`#heal` `value`<br>
Synonyms: "heal", "mend", "restore"<br>
Increases the character's health by the specified value. It's capped at the character's max health.

`#damage` `value`<br>
Synonyms: "damage", "hurt", "harm", "injure"<br>
Decreases the character's health by the specified value. Reaching 0 causes the character to become "unconcious".

`#rest`<br>
Synonyms: "rest", "longrest", "shortrest", "sleep", "nap"<br>
Sets all of the characters' health to their maximums. Use `#shortrest` to only restore half health.

`#setxp` `value`<br>
Synonyms: "setexperience", "setexp", "setxp", "setexperiencepoints"<br>
Sets the character's experience to the specified value.

`#addxp` `value`<br>
Synonyms: "addexperience", "addexp", "addxp", "addexperiencepoints", "experience", "exp", "gainxp", "gainexperience", "xp", "experiencepoints"<br>
Increases the character's experience by the specified value. The player is notified if there is a level up.

`#setautoxp` `value`<br>
Synonyms: "setautoxp", "autoxp"<br>
Automatically increases the experience of all party members when a `#try`, `#attack`, or `#cast` is called. The amount of experience is scaled based on the difficulty class of the check with any check 20 or higher will result in the maximum specified by value. Set to 0 to disable.

`#showautoxp`<br>
Shows the value of the auto xp.

`#levelup`<br>
Synonyms: "levelup", "level"<br>
Increases the character's experience by the exact amount needed to reach the next level.

`#setdefaultdifficulty` `(difficulty_class or effortless|easy|medium|hard|impossible)`<br>
Sets the default difficulty for `#check`, `#try`, `#attack`, and `#cast` when a difficulty is not specified. The normal default is 10 (easy)

`#showdefaultdifficulty`<br>
Synonyms: "setdefaultdifficulty", "defaultdifficulty", "setdefaultdc", "defaultdc", "setdefaultac", "defaultac", "setdifficulty", "difficulty", "dc"<br>
Shows the default difficulty for `#check`, `#try`, `#attack`, and `#cast` when a difficulty is not specified. The normal default is 10 (easy)

`#showcharacters`<br>
Synonyms: "showcharacters", "showparty", "showteam", "characters", "party", "team"<br>
Lists all current characters and their classes/summaries.

`#removecharacter` `name`<br>
Synonyms: "removecharacter", "deletecharacter", "erasecharacter"<br>
Removes the character that has the indicated name.


# Character Checks

`#check` `(ability|skill)` `(advantage|disadvantage)` `(difficulty_class or effortless|easy|medium|hard|impossible)`<br>
Rolls a d20 and compares the result (modified by the character's ability/skill) to the specified difficulty

`#try` `(ability|skill)` `(advantage|disadvantage)` `(difficulty_class or effortless|easy|medium|hard|impossible)` `task`<br>
Attempts to do the task based on the character's ability/skill against the specified difficulty.

`#attack` `(ranged)` `(advantage|disadvantage)` `(ac or effortless|easy|medium|hard|impossible)` `target`<br>
Attacks the specified target with a melee (the default) or ranged attack. The roll is compared against the specified AC which will determine if the attack succeeds or misses.

`#cast` `(advantage|disadvantage)` `(difficulty_class or effortless|easy|medium|hard|impossible)` `spell` `(target)`<br>
Character will cast the indicated spell if the spell is in their spellbook. It will be a targeted spell if a target is indicated. The roll is modified by the spell casting ability of the character. You may type a phrase without quotes for spell such as "cast fire bolt at the giant chicken"


# Abilities
`#setability` `ability` `value`<br>
Adds the ability to the character if necessary and sets it to the specified value.

`#showabilities`<br>
Shows the character's list of abilities.

`#removeability` `ability`<br>
Removes the ability from the character's list of abilities.

`#clearabilities`
Removes all abilities from the character.

`#setspellability` `ability`<br>
Sets the ability that affects the modifier for #cast.

`#setmeleeability` `ability`<br>
Sets the character's ability modifier that affects melee attacks.

`#setrangedability` `ability`<br>
Sets the character's ability modifier that affects ranged attacks.


# Skills
`#setskill` `skill` `(ability)` `value`<br>
Adds the skill to the character if necessary, and associates it with the specified ability and value. The ability is optional only if this is an existing skill. New skills need an ability specified.

`#showskills`<br>
Shows the character's list of skills

`#removeskill`<br>
Removes the skill from the character's list of skills.

`#clearskills`<br>
Removes all skills from the character.


# Inventory
`#take` `(quantity)` `item`<br>
Adds the specified quantity of item to the character's inventory. If a quantity is omitted, it's assumed to be 1. The words the, a, and an are ignored.

`#buy` `(buy_quantity)` `buy_item` `(sell_quantity)` `sell_item`<br>
Adds the specified buy_quantity of the buy_item to the character's inventory and also removes the sell_quantity of sell_item. If quantities are omitted, they are assumed to be 1. Quotes are necessary for items with spaces. The words for, with, the, a, and an are ignored.

`#sell` `(sell_quantity)` `sell_item` `(buy_quantity)` `buy_item`<br>
Just like `#buy`, but with the parameters reversed. Adds the specified buy_quantity of the buy_item to the character's inventory and also removes the sell_quantity of sell_item. If quantities are omitted, they are assumed to be 1. The words for, with, the, a, and an are ignored.

`#drop` `(quantity or all|every)` `item`<br>
Removes the specified quantity of item from the character's inventory. If a quantity is omitted, it's assumed to be 1. The words the, a, and an are ignored.

`#give` `other_character` `(quantity or all|every)` `item`<br>
Removes the quantity of item from the character's inventory and adds it to the other_character's inventory. If a quantity is omitted, it's assumed to be 1. The words the, a, and an are ignored.

`#inventory`<br>
Shows the items in the inventory of the character.

`#clearinventory`<br>
Removes all items from the character's inventory.


# Spells
`#learnspell` `spell`<br>
Adds the specified spell to the character's spellbook. Creates a story card if necessary.

`#forgetSpell`<br>
Removes the specified spell from the character's spellbook

`#clearspells`<br>
Removes all spells from the character's spellbook.

`#spellbook`<br>
Shows the list of spells that the character has learned.


# Danger Zone
`#reset`<br>
Removes all characters and changes all settings to their defaults. Use with caution!


# Other
`#help`<br>
The long ass help menu with all the hashtags. I am paid by lines of codes.