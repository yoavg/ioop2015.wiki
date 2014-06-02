# Code Reuse - Space Invaders

## Introduction

This assignment builds on top of the code that you developed for the Arakanoid game.
However, rather than adding features to the nice game we have, we will implement a brand new game.

We will be implementing a version of the classic 80s game [Space Invaders](http://en.wikipedia.org/wiki/Space_Invaders).

![space invaders](ass7/space-invaders.jpg) @@some picture of the space-invaders game@@

Unlike the previous assignments in which we directed you in every step of the way, in this assignment you are on your own in terms of design. We only provide the requirements, and a few hints below.

## Requirements

You are expected to implement a game with the same functionality as the game in this example [jar](ass7/space-invaders.jar) file.

**Specifically**:

* There is a space-ship that moves left and right at the bottom of the screen.
* Above the space-ship, there are "shields" that are slowly destroyed when they got shot.
* Above the shields, there are aliens.
   * The aliens move in a group.
   * When the group hits the left or right side of the screen, the aliens in the group (a) go down; (b) change direction; and (c) increase their speed by @@@.  The group is considered to hit the side of the screen when the left-most (or right-most) alien in the group hits the side of the screen.
   * When the lowest alien in the group reaches the height of the shields (or where the shields were, if all shields are destroyed), the player loses a life, and the level restarts.
* Aliens can shoot bullets. 
    * When the bullet hits the shield, it puts a small hole in it. When the bullet hits the space-ship, the player dies (and, if the player has life left, the game continues from the same aliens position).
    * Each alien shoots a bullet with probability @@@
* The player can also shoot bullets. When the bullets hit the shields, it puts a small hole in them. When the bullet hits an alien, the alien dies.
    * **The player can only shoot a bullet every @@@ seconds**
* When all the aliens die, the player wins.
* The player starts the game with @@@ lives.
* Scoring:
  * Each alien is worth @@ points.

* Levels:
   * ??

## Hints

* You can re-use many of the classes you wrote for the Arkanoid game, without changing their code.

* In particular, you can reuse the blocks, balls, sprites and notification mechanisms. Think of what game elements can be blocks. Remember that blocks can be very small.

* Aliens move in a group. Consider creating a new class (or more than one) to coordinate the group's movement.

## What to submit:

@@@@