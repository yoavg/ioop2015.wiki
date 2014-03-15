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


