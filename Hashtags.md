--Basic Hashtags--
`#roll` `(advantage|disadvantage)` `(dice_value)`
    Rolls a die/dice and shows the result. dice_value can be in the following formats 5d20 or d20 or 20
#generatename (male|female) (fantasy|modern|scifi|nordic)
    Retrieves a random name from a list of names in the specified gender and genre
#shownotes
    Shows all the notes.
#note message
    Adds the specified message as a note.
#clearnotes
    Removes all notes.
#removenote value
    Removes the specified note as indicated by the number listed in #shownotes.

--Characters--
#setup
    Launches the create character setup.
#bio
    Shows the character's abilities, skills, spells, inventory, and everything else about this character.
#setclass
    Sets the class of the character for player reference.
#setsummary
    Sets the summary of the character for player reference.
#sethealth value
    Sets the character's health to specified value. It's capped at the character's max health.
#heal value
    Increases the character's health by the specified value. It's capped at the character's max health.
#damage value
    Decreases the character's health by the specified value. Reaching 0 causes the character to become "unconcious".
#rest
    Sets all of the characters' health to their maximums. Use #shortrest to only restore half health.
#setxp value
    Sets the character's experience to the specified value.
#addxp value
    Increases the character's experience by the specified value. The player is notified if there is a level up.
#setautoxp value
    Automatically increases the experience of all party members when a #try, #attack, or #cast is called. The amount of experience is scaled based on the difficulty class of the check with any check 20 or higher will result in the maximum specified by value. Set to 0 to disable.
#showautoxp
    Shows the value of the auto xp.
#levelup
    Increases the character's experience by the exact amount needed to reach the next level.
#setdefaultdifficulty (difficulty_class or effortless|easy|medium|hard|impossible)
    Sets the default difficulty for #check, #try, #attack, and #cast when a difficulty is not specified. The normal default is 10 (easy)
#showdefaultdifficulty
    Shows the default difficulty for #check, #try, #attack, and #cast when a difficulty is not specified. The normal default is 10 (easy)
#showcharacters
    Lists all current characters and their classes/summaries.
#removecharacter name
    Removes the character that has the indicated name.

--Character Checks--
#check (ability|skill) (advantage|disadvantage) (difficulty_class or effortless|easy|medium|hard|impossible)
    Rolls a d20 and compares the result (modified by the character's ability/skill) to the specified difficulty
#try (ability|skill) (advantage|disadvantage) (difficulty_class or effortless|easy|medium|hard|impossible) task
    Attempts to do the task based on the character's ability/skill against the specified difficulty.
#attack (ranged) (advantage|disadvantage) (ac or effortless|easy|medium|hard|impossible) target
    Attacks the specified target with a melee (the default) or ranged attack. The roll is compared against the specified AC which will determine if the attack succeeds or misses.
#cast (advantage|disadvantage) (difficulty_class or effortless|easy|medium|hard|impossible) spell(target)
    Character will cast the indicated spell if the spell is in their spellbook. It will be a targeted spell if a target is indicated. The roll is modified by the spell casting ability of the character. You may type a phrase without quotes for spell such as "cast fire bolt at the giant chicken"

--Abilities--
#setability ability value
    Adds the ability to the character if necessary and sets it to the specified value.
#showabilities
    Shows the character's list of abilities.
#removeability ability
    Removes the ability from the character's list of abilities.
#clearabilities
    Removes all abilities from the character.
#setspellability ability
    Sets the ability that affects the modifier for #cast.
#setmeleeability ability
    Sets the character's ability modifier that affects melee attacks.
#setrangedability ability
    Sets the character's ability modifier that affects ranged attacks.

--Skills--
#setskill skill (ability) value
    Adds the skill to the character if necessary, and associates it with the specified ability and value. The ability is optional only if this is an existing skill. New skills need an ability specified.
#showskills
    Shows the character's list of skills
#removeskill
    Removes the skill from the character's list of skills.
#clearskills
    Removes all skills from the character.

--Inventory--
#take (quantity) item
    Adds the specified quantity of item to the character's inventory. If a quantity is omitted, it's assumed to be 1. The words the, a, and an are ignored.
#buy (buy_quantity) buy_item (sell_quantity) sell_item
    Adds the specified buy_quantity of the buy_item to the character's inventory and also removes the sell_quantity of sell_item. If quantities are omitted, they are assumed to be 1. Quotes are necessary for items with spaces. The words for, with, the, a, and an are ignored.
#sell (sell_quantity) sell_item (buy_quantity) buy_item
    Just like #buy, but with the parameters reversed. Adds the specified buy_quantity of the buy_item to the character's inventory and also removes the sell_quantity of sell_item. If quantities are omitted, they are assumed to be 1. The words for, with, the, a, and an are ignored.
#drop (quantity or all|every) item
    Removes the specified quantity of item from the character's inventory. If a quantity is omitted, it's assumed to be 1. The words the, a, and an are ignored.
#give other_character (quantity or all|every) item
    Removes the quantity of item from the character's inventory and adds it to the other_character's inventory. If a quantity is omitted, it's assumed to be 1. The words the, a, and an are ignored.
#inventory
    Shows the items in the inventory of the character.
#clearinventory
    Removes all items from the character's inventory.

--Spells--
#learnspell spell
    Adds the specified spell to the character's spellbook. Creates a story card if necessary.
#forgetSpell
    Removes the specified spell from the character's spellbook
#clearspells
    Removes all spells from the character's spellbook.
#spellbook
    Shows the list of spells that the character has learned.

--Danger Zone--
#reset
    Removes all characters and changes all settings to their defaults. Use with caution!

--Other--
#help
    This long ass help menu. I am paid by lines of codes.