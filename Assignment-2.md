## Assignment 2 - Objects, Geometry and Bouncing Balls

In this assignment you will start working with **Objects**. You will define **Classes** and instantiate objects of those classes.  The code in this assignment will be used in later assignments.

## Part 1: Geometry

The goal of this part is to develop a program to reason about points, lines, rectangles and their intersection.

You will define three classes: `Point`, `Line`, `Rectangle`.

We suggest that you work incrementally -- whenever you complete a method, see that everything compiles and that the method works as expected.

### 1.1 Point

A point has an `x` and a `y` value, and can measure the distance to other points.

```java
public class Point {
   // constructor
   public Point(double x, double y) { }
 
   // distance -- return the distance of this point to the other point
   public double distance(Point other) { }

   // Return the x and y values of this point
   public double getX() { }
   public double getY() { }
}
```

Remember that the distance between two points `(x1,y1)` and `(x2,y2)` is the square root of:
`((x1-x2)*(x1-x2))+((y1-y2)*(y1-y2))`. You can use the `Math.sqrt` method to get the square root of a number in Java:
```java
double root_of_13 = Math.sqrt(13);
```

### 1.2 Line

A line (actually a line-segment) connects two points -- a start point and an end point.
Lines have lengths, and may intersect with other lines.

```java
public class Line {
   // constructors
   public Line(Point start, Point end) { }
   public Line(double x1, double y1, double x2, double y2) { }
   
   // Return the length of the line
   public double length() { }

   // Returns the middle point of the line
   public Point middle() { }
   
   // Returns the start point of the line
   public Point start() { }
   
   // Returns the end point of the line
   public Point end() { }

   // Returns true if the lines intersect, false otherwise
   public boolean isIntersecting(Line other) { }
  
   // Returns the intersection point if the lines intersect,
   // and null otherwise.
   public Point intersectionWith(Line other) { }
} 
```

The `intersectionWith(Line other)` method is a bit complicated.
You can find some hints about how to calculate the intersection between two line segments [here](http://community.topcoder.com/tc?module=Static&d1=tutorials&d2=geometry2).

### 1.3 Rectangles

We deal only with rectangles which are parallel to the axes. Such rectangles can be defined either by the two points of the upper-left and lower-right corners, or by the upper-left corner, a width and a height.
Rectangles may intersect with lines and with other rectangles.

When implementing rectangles, try to re-use your implementation of Line.

```java
public class Rectangle {
  // constructors
  public Rectangle(Point upleft, Point lowright) { }
  public Rectangle(Point upleft, int width, int height) { }

  // accessors
  public Point getUpperLeft() { }
  public Point getLowerLeft() { }
  public Point getUpperRight() { }
  public Point getLowerRight() { }

  public double getWidth() { }
  public double getHeight() { }

  // Return the lines that the rectangle is made of
  public Line[] getLines() { }

  // Intersection with lines
  public Point[] allIntersectionsWith(Line line) { }

  // Intersection with other rectangle
  public Point[] allInterscectionsWith(Rectangle rec) { }
} 
```

### Testing your code
You can use your code using our provided [GeometryTester](TODO) class.

## Part 2: GUI and Bouncing Balls

In this part, we provide you with some code (the `GUI` class) that handles drawing graphics to a window.
You do not need to understand how the GUI class works, but you do need to understand how to use it.

Here is a simple program that uses the GUI class:
```java
import java.util.Random;

public class SimpleGuiExample {
  
  public void drawRandomCircles() {
    Random rand = new Random(); // create a random-number generator
    // Create a window with the title "Random Circles Example"
    // which is 400 pixels wide and 300 pixels high. 
    GUI gui = new GUI("Random Circles Example", 400, 300);
    while (true) {
       Graphics g = gui.getPaintingArea();
       int x = rand.nextInt(400) + 1; // get integer in range 1-400
       int y = rand.nextInt(300) + 1; // get integer in range 1-300
       int r = 5*(rand.nextInt(4) + 1); // get integer in 5,10,15,20
        
       g.drawCircle
    }   
  }
  
  public static void main(String[] args) {
     SimpleGuiExample example = new SimpleGuiExample();
     example.drawRandomCircles();
  }
}
```
