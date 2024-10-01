# Introduction

Bartering is an excellent way to test your persuasive prowess. It has real ramifications on your adventure as well. For instance, if you fail to get a good deal on supplies, chances are you're going to run out of rations while on the road. What will an empty stomach and compromised morals drive you to do?

# The Scenario

You find yourself in the marketplace. Many slick deals abound. Check your supplies:<br>
`#inv`<br>
The prefab characters come with a variety of equipment. You happen to have 50 gold.

50 gold coins will go a long way unless you have expensive taste. Approach the weapons merchant:<br>
`"How much for the dagger?"`<br>
The merchant responds, `"Aye, a fine dagger. I'll part with it for 15 gold."`

15 gold is highway robbery! Try to persuade him for a better deal:<br>
`#try persuasion to get a better deal`<br>
Success! Good thing your character has high Charisma.

It's time to buy the weapon:<br>
`#buy the dagger for 10 gold`<br>
You can use words like "the" and "for" to make it sound more natural. These are automatically parsed out by the interpreter. If a quantity isn't specified, it is assumed to be 1. 1 dagger is added to your inventory and 10 gold is removed.

You step away from the merchant. Suddenly, you are accosted by a small hooligan:<br>
The hooligan pleads, `"Spare any coin for a hungry child?"`<br>
`#donate 1 gold`<br>
In a thankful tone he says, `"Thanks mister!"` and pats you on the back as he walks away.<br>
There are many synonyms for `#drop` which essentially removes an item/items from your inventory. See the [synonyms listed here](https://github.com/raeleus/Hashtag-DnD/wiki/Hashtags).

You're feeling good about your recent streak of success, however your gold purse runs a little light:<br>
`"Thief! That thief stole my gold!"`<br>
`#lose all gold`<br>
The `all` parameter removes the total quantity of the item.

You chase after him. It turns out he is in league with several brigands! Combat ensues and you emerge victorious. Plunder the loot:<br>
`#take 3 gems`<br>
Plural or singular doesn't matter. The interpreter will adjust accordingly.

You go to the hawker. His gaze is immediately drawn to the glittering gems in your hands. He promises a fair price:<br>
`#sell 3 gems for 100 gold`<br>
`#sell` is pretty much the same as `#buy`, but with the parameters reversed. It removes the gems and adds 100 gold to your inventory.

You spot an enchanted necklace. Buy it:<br>
`buy "enchanted necklace" for 25 gold`<br>
Quotes are necessary for hashtag parameters when the command can be ambiguous. It prevents the interpreter from trying to buy an "enchanted".

You return to your party. Gift the necklace to your beloved:<br>
`#give Piggy "enchanted necklace"`<br>
You may freely exchange items between characters within your party.

Despite your generosity, Piggy simply grunts and trots away. How ungrateful!

# Additional Thoughts