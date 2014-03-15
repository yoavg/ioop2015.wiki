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

### A Rectangle Class

The first step would be to create a `Rectangle` class, in addition to the `Point` and `Line` classes
you already have.  Our Rectangles will all be aligned with the axes.

The `Rectangle` class should have **at least** the following methods (you can add more, of course):

```java
class Rectangle {

   // Create a new rectangle with location and width/height.
   public Rectangle(Point upperLeft, double width, double height);

   // Return a (possibly empty) List of intersection points
   // with the specified line.
   public java.util.List intersectionPoints(Line line);

   // Return the width and height of the rectangle
   public double getWidth();
   public double getHeight();

   // Returns the upper-left point of the rectangle.
   public Point getUpperLeft();
}
```

In addition, add the following method to `Line`:

```java
public class Line {

   // If this line does not intersect with the rectangle, return null.
   // Otherwise, return the closest intersection point to the
   // start of the line.
   public Point closestIntersectionToStartOfLine(Rectangle rect)
}
```

When creating `Rectangle` and implementing its method, keep in mind that
you can use functionality created in the previous assignment to make your
life easier.

### The Collidable interface

The `Collidable` interface will be used by things that can be collided with.
In this assignment, this means the `Block`s, the `Paddle` and the `Wall`s.
What do we need to know about things we may collide with? First, we need to know
their location and size (to know if we are colliding with it or not). Second, we need
to know what happens when the collision occurs.
In our world, everything that we can collide into is rectangular. Thus, the location
and size will be specified using a Rectangle.
The Collidable interface is the following:

```java

public interface Collidable {
   // Return the "collision shape" of the object. 
   public Rectangle getCollisionRectangle();

   // Notify the object that we collided with it at collisionPoint with
   // a given velocity.
   // The return is the new velocity expected after the hit (based on
   // the force the object inflicted on us). 
   public Velocity hit(Point collisionPoint, Velocity currentVelocity);
}
```

So we have an interface, but be cannot create objects out of it! We know that `Block` is going
to be something we collide into, so let's start there.
This will be a good time to implement a `Block` class implementing the `Collidable` interface.
For now, it is enough to implement only these methods, we will add more methods later.

### GameEnvironment

During the game, there are going to be many objects a Ball can collide with. The `GameEnvironment`
class will be a collection of such things.  The ball will know the game environment, and will
use it to check for collisions and direct its movement.

The GameEnvironment class should include the at least the following methods:

```java
public class GameEnvironment {

   // add the given collidable to the environment.
   public void addCollidable(Collidable c);

   // remove the given collidable from the environment.
   public void removeCollidable(Collidable c);

   // Assume an object moving from line.start() to line.end().
   // If this object will not collide with any of the collidables
   // in this collection, return null. Else, return the information
   // about the closest collision that is going to occur.
   public CollisionInfo getClosestCollision(Line trajectory)

}
```

The `CollisionInfo` class should hold the following information:
```
public class CollisionInfo {
   // the point at which the collision occurs.
   public Point collisionPoint();

   // the collidable object involved in the collision.
   public Collidable collisionObject();
}
```

Finally, the Ball object should change such that its movement will be guided by
the obstacles in the game environment:

1. Change the Ball object to hold a reference to a GameEnvironment.
2. The `moveOneStep()` method should change to support arbitrary collisions.

Here is the movement algorithm the ball should follow (we assume that a ball hits a surface if its center hits a surface, and we assume the ball will be small enough for this to look good):
```
1) compute the ball trajectory (the trajectory is "how the ball will move
 without any obstacles" -- its a line starting at current location, and 
ending where the velocity will take the ball if no collisions will occur).

2) Check (using the game environment) if moving on this trajectory will hit anything.

2.1) If no, then move the ball to the end of the trajectory.

2.2) Otherwise (there is a hit):
2.2.2) move the ball to "almost" the hit point, but just slightly before it.
2.2.3) notify the hit object (using its hit() method) that a collision occurred.
2.2.4) update the velocity to the new velocity returned by the hit() method. 
``` 

### Does it work?

This is a good location to set up a simple program to see if the collision
mechanism and ball movement works! (of course, it would have been a good idea
to perform some extra tests along the way as well...).

We suggest that before proceeding, you create a simple main that does the following:
* Create a `GUI`, a `Ball` and a few `Block`s.
* Add the blocks to a GameEnvironment (make sure the Ball knows about this environment)
* Create an animation loop that:
 * draws the ball and the blocks to the screen (you may want to add a drawOn(DrawSurface d) method to Block, similar to the one you have for ball.
 * move the ball

You may want to have some very wide or tall blocks at the borders of your screen so that the ball does not fall off the borders. Make sure things behave as expected -- the ball should bounce to the correct direction whenever it hits any of the blocks.  The movement should look relatively smooth.

## Part 2 -- the Sprite interface


## Part 3 -- the Paddle

## Part 4 -- putting it all together


