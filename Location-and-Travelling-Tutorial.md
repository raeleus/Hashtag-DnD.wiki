# Introduction
This tutorial will teach you how to take full advantage of locations and travelling in Hashtag DnD!

# The Scenario
Move the party to the coordinates (0,0):<br>
`#goto 0 0`

This is the party's home base, Eldrid's Haven:<br>
`#createlocation here Eldrid's Haven`

You need to stop by the armory. But where is it?<br>
`#createlocation Armory`<br>
This creates the armory in a random location close by (within 10 units of where the party is). In this case, it's at (5,3).

Next door to the armory is the library. How convenient!<br>
`#createlocation 4 3 Library`

Let's see what locations are visible in the map:<br>
`#map`

Let's go to the library:<br>
`#goto Library`<br>
We can just go directly there because it's a named location.

After reading some ancient texts, you learn that there is an undiscovered temple very far away:<br>
`#createlocation far Ancient Temple`<br>
It was created at (36,54). The first value is the x-coordinate and the second is the y-coordinate. A positive number indicates that it's somewhere down south.

No self respecting adventurer travels south. Let's revise history and change its location:<br>
`#createlocation 36 -54 Ancient Temple`

You say "I decree that we shall plunder this temple!" You realize that it will take some time to travel that far, however. Travel a ways, then make camp:<br>
`#gonorth 10`

If we push the horses, we can go just a little bit more:<br>
`#gonorth`<br>
You move north by 1 unit.

After traveling for several days, you've finally made it.
`#goto Ancient Temple`



# Additional Thoughts

make an image yourself