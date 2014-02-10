## Bouncing Balls

In this assignment, you will draw circles (balls) and move them across the screen.
For this, you will be using a graphical package we provide for you. You do not need to understand how the package work, but you do need to understand how to use it.

### Task 0: Using the graphical package.

@@@ TODO

### Task 1: Static Balls which you can draw.

Our main object will be a `Ball` (actually, a circle). Balls have size (radius), color, and location (an x,y pair). Balls also know how to draw themselves on a DrawSurface.

You need to create a `Ball` class, with at least the following methods:

```java
public class Ball {
   // constructor
   public Ball(int x, int y, int r, java.awt.Color color);

   // accessors
   public int getX();
   public int getY();
   public int getSize();
   public java.awt.Color getColor();

   // draw the ball on the given DrawSurface
   public void drawOn(DrawSurface surface);
}
```

Test your code with the following program, which will create 3 balls and show them on the screen.
```java
import biuoop.GUI2;
import biuoop.DrawSurface;

public class BallsTest1 {
   public static void main(String[] args) {
      GUI2 gui = new GUI2("Balls Test 1", 400, 400);
      DrawSurface d = gui.getDrawSurface();
      
      Ball b1 = new Ball(100,100,30,java.awt.Color.RED);
      Ball b2 = new Ball(100,150,10,java.awt.Color.BLUE);
      Ball b3 = new Ball(80,249,50,java.awt.Color.GREEN);

      b1.drawOn(d);
      b2.drawOn(d);
      b3.drawOn(d);

      gui.show(d);
   }
}
```

### Task 2: A simple animation loop with one ball

Animation is achieved by drawing different pictures on the same area one after the other.
Using our graphical package, we can do animation using a loop such as the following:
```java
      GUI2 gui = new GUI2("title",200,200);
      java.util.Random rand = new java.util.Random();
      while (true) {
         DrawSurface d = gui.getDrawSurface();
         Ball ball = new Ball(rand.nextInt(200), rand.nextInt(200), 30, java.awt.Color.BLACK);
         ball.drawOn(d);
         gui.show(d);
         gui.sleepFor(50);  // wait for 50 milliseconds.
      }
```

Put this into the main method of a class, compile, and run it.

The loop creates an empty drawing surface, create a ball with a random location, draws it on the surface, shows the surface, waits for 50 milliseconds and so on.
Assuming that creating the surface and displaying the ball take roughly zero time, sleeping for 50 milliseconds gets us about 20 frames per second. 

The animation is not really good -- things seem to jump all over the place. The problem is that the different frames are not related to each other.

Lets fix that and create an animation with a moving ball.  In order to do that, we need to give our ball some speed, so add the following methods to the `Ball` class:

```java
public void moveOneStep() {
    this.x = x + this.getXSpeed();
    this.y = y + this.getYSpeed();
}

public void setXSpeed(int dx);
public void setYSpeed(int dy);
public int getXSpeed();
public int getYSpeed();
```

Now change the animation loop from above to:
```java
      GUI2 gui = new GUI2("title",200,200);
      Ball ball = new Ball(0, 0, 30, java.awt.Color.BLACK);
      ball.setXSpeed(2);
      ball.setYSpeed(2);
      while (true) {
         ball.moveOneStep();
         DrawSurface d = gui.getDrawSurface();
         ball.drawOn(d);
         gui.show(d);
         gui.sleepFor(50);  // wait for 50 milliseconds.
      }
```

This is much better!
But the animation is over very quickly, because the ball goes outside of the screen.
Change the updateOneStep() method so that the ball does not go outside of the screen -- when it hits the border to the left or to the right, it should change its horizontal direction, and when it hits the border on the top or the bottom, it should change its vertical direction. (Changing the horizontal direction can be achieved by setting the XSpeed to be -XSpeed).

Create a class called `BouncingBallAnimation` with the main method that runs the bouncing ball animation.

### Task 3: Multiple Balls

One ball is nice, but a bit boring. We want to see many bouncing balls. In this task, you should create a program called `MultipleBouncingBallsAnimation`.
This program is invoked from the commandline, and each argument is a size of a Ball:
```bash
> java MultipleBouncingBallsAnimation 12 2 3 4 2 9
```

This will create an animation with 6 balls, of sizes 12, 2, 3, 4, 2 and 9 respectively.
Each ball will start in a random location on the screen. Each ball will start with a different speed -- we want larger balls to be slower (but balls above size 50 can all have the same slow speed).
Each ball will change direction when hitting the window border.

Notice that the number of balls is not fixed -- use an array to store the balls.

### Task 4: Composite Balls

### Task 5? Gravity??