# Introduction

Mastermind is a popular puzzle game dating back to the 1970's. It's a great way to simulate the difficulty of lockpicking, hacking, or whatever task that requires skill in your adventures. I have implemented a simple rendition of it as a minigame for Hashtag DnD.

# The Scenario

Charles has come upon an exceptionally devious lock. It is the only obstacle between him and the beating heart of his zombified girlfriend. Let's help him restore personhood to his beloved!<br>
`#lockpick easy`<br>
The default is easy, but you can specify any difficulty you desire. In order of easiest to most difficult: automatic, effortless, easy, medium, hard, impossible.

The game of Mastermind consists of guessing the right combination of colors in the correct order. You can tell that there are 4 colors that must be guessed and the only possible colors are red, yellow, white, green, orange, and blue. Colors can be repeated. To make a guess, you must type the first letter of each color you wish to try.<br>
`wwrr`<br>
The game responds with the following:<br>
`Correct: 0.    Wrong positions: 1.    11 tries left.`<br>
That means that you got one of the colors right, but it's not in the right position. It could be a white or a red.

To solve the puzzle, you must use logical reasoning to determine the position and colors of each slot.<br>
`rrrr`<br>
The game responds with:<br>
`Correct: 0.    Wrong positions: 0.    10 tries left.`<br>
So that in

# Additional Thoughts