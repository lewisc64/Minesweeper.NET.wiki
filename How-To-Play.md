#Basic Rules
Every number on the grid represents the number of mines around it in a 3x3 square.
Consider the following example:

![](https://www.dropbox.com/s/gnurjek2i3uazbd/gridexample.png?dl=1)

Observe the "1" in the centre. That means there is one mine in the 8 surrounding squares.
There is only one unknown tile, and so we flag it.

The next example shows this applied.

![](https://www.dropbox.com/s/0cul5ikwk92a4w9/gridexample2.png?dl=1)

Using the information we know for certain, we can determine the location of 3 mines right off the bat. Now that the "3" has three flags around it, we know that any other tiles around it must be safe. This is where you can [[Chord|Controls]] to dig a 3x3 in one click if the numbers are satisfied with the correct number of flags around it.