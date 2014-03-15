# Collision Detection, Paddle and Blocks

In the previous assignment, you were introduced to the biuoop classes.
You created a Ball object that bounces around the screen, changing direction
as it hits the boundaries.

The Ball is the first component of our Arkanoid game.
In this assignment you will build two additional components: `Block`s, that are
obstacles on the screen, and `Paddle` which is the "player" -- a block controlled
by the keyboard. When the ball hits either the blocks or the paddle, it will change
its direction. In this assignment, the blocks will remain on the screen after being hit --
we will deal with block removal in future assignments.

A new Object-oriented construct we will use are Interfaces.

## Part 1 -- Collision Detection

In the previous assignment, your Ball bounced whenever it crossed the screen boundary.
In this assignment, it should bounce whenever it hits a `Collidable` object, such
as a Block or a Paddle (or the edges of the screen). In order to identify collisions,
we will need a simple **collision-detection** algorithm.
