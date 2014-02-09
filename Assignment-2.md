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
   public Point(float x, float y) { }
 
   // distance -- return the distance of this point to the other point
   public float distance(Point other) { }

   // Return the x and y values of this point
   public float getX() { }
   public float getY() { }
}
```

### 1.2 Line

A line (actually a line-segment) connects two points -- a start point and an end point.
Lines have lengths, and may intersect with other lines.

```java
public class Line {
   // constructors
   public Line(Point start, Point end) { }
   public Line(float x1, float y1, float x2, float y2) { }
   
   // Return the length of the line
   public float length() { }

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

@@ TODO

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

