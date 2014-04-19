## Introduction

In this assignment we are back to working on the Arkanoid game.

We will continue where we left of on [Assignment-3], so please re-read that assignment (and your code for it) if you are not sure about the details.

We will be adding the following capabilities:

* Removing blocks when they are hit.
* "Killing" the player when all the balls fall of the screen.
* Keeping score.
* Keeping track of number of lives.
* Supporting multiple levels.

In terms of object-oriented techniques, the main new technique we will be using is the `Listener` pattern (also called `Observer`).  You can also use inheritance if you find use for it.

## Part 1 -- Removing Blocks

An essnetial part of the game is to remove blocks that are hit by the ball.

We will begin with the `Game` class from assignment 3:

```java
public class Game {
   private SpriteCollection sprites;
   private GameEnvironment environment;

   public void addCollidable(Collidable c);
   public void addSprite(Sprite s);
   
   // Initialize a new game: create the Blocks and Ball (and Paddle) 
   // and add them to the game.
   public void initialize();
   
   // Run the game -- start the animation loop.
   public void run();
}
```

Currently, the method `initialize()` creates the board game (and populates the `SpriteCollection` and the `GameEnvironment`), and the `run()` method contains a loop that makes a Ball (or several Balls) bounce around the screen.

In order to remove a Block `b` from the game, the following things need to happen:
* `b` should be removed from the `SpriteCollection`.
* `b` should be removed from the `GameEnvironment`.

Add the methods `removeCollidable(Collidable c)` and `removeSprite(Sprite s)` to the `Game` class,
and the method `public removeFromGame(Game game)` to the Block class.

We should now be able to remove a Block `b` from a Game `g` by calling `b.removeFromGame(g)`.

But who will call this method? The method needs to be be called when a ball hits a block, so a good candidate is to call
the `removeFromGame(g)` from within the `hit(...)` method of `Block`. However, notice that we need to supply the remove method
with a `Game` parameter -- which we do not have access to inside the `hit` method. While we could add Game as a member of Block,
this performs a tight couplign between the `Block` and the `Game` classes, and it is also not very flexible.

We will use the `Listener` pattern to decouple the notification of hitting a block from the action to be performed when a block is hit.

The `HitNotifier` interface indicate that objects that implement it send notifications when they are being hit:

```java
public interface HitNotifier {
   // Add hl as a listener to hit events.
   void addHitListener(HitListener hl);
   // Remove hl from the list of listeners to hit events.
   void removeHitListener(HitListener hl);
}
```

Objects that want to be notified of hit events, should implement the `HitListener` interface, and register themselves with a HitNotifier object using its `addHitListener` method.

```java
public interface HitListener {
   // This method is called whenever the beingHit object is hit.
   // The hitter parameter is the Ball that's doing the hitting.
   void hitEvent(Block beingHit, Ball hitter);
}

```

Modify `Block` so that it implements the `HitNotifier` interface. Make sure to also add a `notifyHit(Ball hitter)` method to `Block`, which will be called whenever a `hit()` occurs, and notifiers all of the registered HitListener objects by calling their `hitEvent` method.

```java
public class Block implements Collidable, Sprite, HitNotifier {
   List<HitListener> hitListeners;

   // ... implementation

   private notifyHit(Ball hitter) {
      // Make a copy of the hitListeners before iterating over them.
      List<HitListener> listeners = new ArrayList<HitListener>(this.hitListeners);
      // Notify all listeners about a hit event:
      for (HitListener hl : listeners) {
         hl.notifyHit(this, hitter);
      }
   }

   // Notice that we changed the hit method to include a "Ball hitter" parameter -- update the
   // Collidable interface accordingly.
   Velocity hit(Ball hitter, Point collisionPoint, Velocity currentVelocity) {
      // ... as before.
      this.notifyHit(hitter);
   }

}

```

```
NOTE: why did we copy all the elements before iterating in the notifyAll method?
---------------------------------------------------------------------------------
This is needed because we may be calling the removeHitListener or the addHitListener
method inside the notifyHit method. This means that the hitListeners list will be
changed while it is being iterated -- which will cause an exception. For this reason,
we chose to perform the iteration on a copy of the list instead.
```

### Simple test
In order to see if our listener is working, lets implement a simple HitListener that prints a message to the screen whenever a block is hit.

```java
public class PrintingHitNotifier implements HitNotifier {
   public void hitEvent(Block beingHit, Ball hitter) {
      System.out.println("A Block with " + beingHit.getHitPoints() + " points was hit.");
   }
}
```

Change the `initialize()` method of `Game` to create a `PrintingHitNotifier`, and add it to all the blocks that are being created.
Run a game and verify that you indeed see the message being printed to the console whenever a block is hit.

### Block removal

It is about time to actually be removing blocks. We need a HitNotifier that will remove blocks that are being hit. This notifier needs to hold a reference to the Game object, in order to be able to remove blocks from it. We will also use the notifier to keep track of the remaining number of blocks, so that we could recognize when no more blocks are available.

```java
// a BlockRemover is in charge of removing blocks from the game, as well as keeping count
// of the number of blocks that were removed.
public class BlockRemover implements HitNotifier {
   private Game game;
   private Counter removedBlocks;

   public BlockRemover(Game game, Counter removedBlocks) { ... }

   // Blocks that are hit and reach 0 hit-points should be removed
   // from the game. Remember to remove this listener from the block
   // that is being removed from the game.
   public void hitEvent(Block beingHit, Ball hitter) { ... }
}
```

`Counter` is a simple class that is used for counting things:

```java
public class Counter {
   // add number to current count.
   void increase(int number);
   // subtract number from current count.
   void decrease(int number);
   // get current count.
   int getValue();
}
```

Notice that the Counter is passed to the BlockRemover on its constructor, and so it can
also be accessed from outside of the BlockRemover.

Modify the Game class to include a member of type `Counter`, keeping track of the number of removed (or remaining) blocks.
Implement the BlockRemover, create a BlockRemover object that holds a reference to the counter, and register the block remover object as a listener to all the blocks. 
Run a game, and verify that blocks that reach 0 hit-points are indeed being removed.
Now, change the `run()` method of Game so that it will exit (`return`) when no more blocks are available. Run a game and verify that it works.

## Part 2 -- "Killing" the player when all the balls fall from the screen

Now that we can remove blocks, it is time to make the game more "fair" and allow the player
to "die" as well. We will need to identify when a ball reaches the bottom of the screen, and remove it from the game. When all the balls reach the bottom of the screen, we need to end the game (return from the `run` method).

We will again use the Listener pattern. We will create a HitListener called `BallRemover` that will be in charge of removing balls, and updating a availabe-balls counter. 
Create a special block that will sit at (or slightly below) the bottom of the screen, and will function as a "death region".  Register the BallRemover as a listener of the death-region block, so that BallRemover will be notified whenever a ball hits the death-region.
Whenever this happens, the BallRemover will remove the ball from the game (you will need to add a `removeFromGame(Game g)` method to Ball) and update the balls counter.

### What to do

Implement the strategy described above:

* Implement the `BallRemover`.
* Put a death-region block at (or below) the bottom of the screen, and make sure to register the BallsTracker class as a listener of the death-region.
* Add a `Counter` member to Game to keep track of the number of available balls.
* Update the `run()` method of `Game` so that it will exit (`return`) when there are either no more blocks or no more balls.

Start a Game with 3 balls, and verify that the balls are ideed removed from the game when
they hit the death-region at the bottom of the screen, and that the game exits when all the
balls fall of the bottom of the screen.

```
An Opportunity
--------------
If you are adventerous and want your game to be even harder than it currently is,
you could create a special "killing block" that will sit among the regular blocks
and will remove balls that hit it.

With some more effort, you could also add a special kind of block that will introduce
a new ball whenever it is being hit.

You can do these things quite easily without changing the implementation of Block.
How?

(you are not required to actually implement this, but think of how you could implement
 it if we asked you to)
```

## Part 3 -- Keeping track of scores

We would like to be able keep a score - the player should receive some points whenever
the ball hits a block. We will implement the following scoring rule: hitting a block is worth 5 points, and destroying a block is worth and additional 10 points. Clearning an entire level (destroying all blocks) is worth another 100 points.

### Keeping track of scores

We will add a Counter called score as a member of Game.

We will implement a HitListener called `ScoreTrackingListener` to update this counter when
blocks are being hit and removed.

```java
public class ScoreTrackingListener implements HitListener {
   private Counter currentScore;
   
   public class ScoreTracker(Counter scoreCounter) {
      this.currentScore = counter;
   }

   void hitEvent(Block beingHit, Ball hitter) {
       ...
   }
}
```

**Remember to also add 100 points when all the blocks are removed** (this will happen outside of
the ScoreTrackingListener).

### Displaying the score

We would like to display the scores at the top of the screen, similar to the following screenshot:

@@TODO@@

Displaying a score is achieved by creating a sprite called `ScoreIndicator` which will be in charge of displaying the current score. The ScoreIndicator will hold a reference to the scores counter, and will be added to the game as a sprite positioned at the top of the screen.

Run a game and verify that the score is being displayed and updated as blocks are being hit and removed.

## Part 4 -- Multpile Lives

At this stage we will add support for "lives". Currently, the game ends whenever all the balls fall from the screen.  We want to change the behavior to the following:

* The game starts with k lives.
* When all the balls fall from the screen:
   * one life is lost
   * the paddle is removed to the center of the screen
   * the game continues
* When the player has 0 lives, or when there are no more blocks, the game ends

This behavior will be implemented as follows:

* Add a number-of-lives counter to the Game.
* Create a `LivesIndicator` sprite that will sit at the top of the screen and indicate the number of lives.
* Rename the `run()` method of Game to `playOneTurn()`.
   * The `playOneTurn()` method should return when either there are no more balls or no more blocks (as it is currently doing).
   * Make sure that `playOneTurn()` starts by creating balls and putting the paddle at the bottom of the screen.
   * Note that `playOneTurn()` should not create new blocks, this should still happen in the initialize method.
* Create a new `run()` method that will:
   * call `playOneTurn()`.
   * Update the number of lives.
   * If there are more lives left, call `playOneTurn` again, else exit (`return`). 

Run a game with 4 lives and 2 balls in each life. Verify that lives decrease when all the balls fall from the screen, and that the game ends when all the lives are lost.

## Part 5 -- Reorganization and a small rest.

We will now perform some code reorganization which will be useful soon.

### Extracting the Loop code from Game to its own class.

@@ TODO

### A few seconds to breath.

@@ TODO

## Part 6 -- Multiple Levels

@@ TODO

### Rename Game to GameLevel.

At this point, we realize that the Game class is actually just playing a single level, not
an entire game. Therefor, now will be a good point to rename the `Game` class to `GameLevel`.
In general, whenever we realize that we chose a wrong name for a class or an interface, it is a good idea to think of a better name, and just rename it.
(renaming a class is a bit tedious, but not very hard. In addition, IDEs such as Eclipse have tools to make this task even easier).

### The LevelInformation interface

@@ TODO

the interface

initalization

### The GameFlow class

### Loose-ends

The _score_ and _lives_ should be kept across levels, throughout the entire game. They should be created and kept at the GameFlow, not the GameLevel, and only passed to the game level as parameters so it could update them.

## Part 7 -- End Screen


## Finally

## What to Submit
