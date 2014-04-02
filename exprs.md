## Mathematical Expressions, Automatic Differentiation and Algebraic Simplification

In this assignment we will put aside our game for a little while, and delve instead
into the magical world of mathematics. We will implement a system that can represent
complex mathematical expressions that include variables, evaluate their values
for specific variable assignments, differentiate them, and simplify the results.

In doing so we will work in a recursive framework, see some more examples of
polymorphism, and practice the use of inheritance and class hierarchies for
sharing of common code.

## Part 1 -- Mathematical Expressions

### Introduction:

Our goal is to represent mathematical expressions such as:

sin(((2x + y) * 4)^x)

Where the `^` symbol denotes the "power" operator, and `x` and `y` are variables.

Note that this relatively complex expression is composed of atomic expressions which are either binary or unary, arranged in a tree structure. The expression itself is the root of the tree.

The unary expressions are:

* `Var("x")` indicating that `x` is a variable.
* `Sin(x)` indicating the sinus of the value of x.

The binary expressions are:

* `Plus(x,y)` indicating the addition of `x` and `y`
* `Mul(x,y)` indicating the multiplication of `x` and `y`
* `Pow(x,y)` indicating raising `x` to the `y` power.

We also have a `Num(4)` expression indicating the number 4.

Assuming we represent each of the atomic expressions as a Class of the same name that take its arguments in the constructor, we can create the expression above
in java using:

```java
Expression e = new Sin(
                     new Pow(
                        new Mul(
                           new Plus(
                              new Mul(new Num(2), new Var("x")),
                              new Var("y")),
                           new Num(4)),
                     new Var("x")))
```

Similarly, we could represent `(x + y)^2` as:

```java
Expression e2 = new Pow(new Plus(new Var("x"), new Var("y")), new Num("2"));
```

Once we have an expression, we would like to be able to:

* Get a nice and readable string representation:
```java
String s = e2.toString();
System.out.println(s);
```
Should print ```((x + y)^2)```

* Ask about the variables in the expression:
```java
List<String> vars = e2.getVariables();
for (String v : vars) {
   System.out.println(v);
}   
```
Should print
```
x
y
```

* Evaluate its value for a given variable assignment:
```java
Map<String, Double> assignment = new TreeMap<String, Double>();
assignment.put("x", 2);
assignment.put("y", 4);
double value = e2.evaluate(assignment);
System.out.println("The result is: " + value);
```
Should print `The result is: 36`

In this last example, we make use of the `Map` interface for mapping keys to values. You can read more about it [here](Map). We created a map called `assignment` mapping the value `"x"` to `2` and the value
`"y"` to `4`, and then evaluated the expression `e2` with these values, resulting in (2 + 4)^2, which is 36.

### The actual code

In the first part,we begin with a simple interface called `Expression`:

```java
public interface Expression {
   // Evaluate the expression using the variable values provided
   // in the assignment, and return the result.  If the expression
   // contains a variable which is not in the assignment, an exception
   // is thrown. 
   double evaluate(Map<String, Double> assignment) throws Exception;

   // A convenience method. Like the `evaluate(assignment)` method above,
   // but uses an empty assignment.
   double evaluate() throws Exception;

   // Returns a list of the variables in the expression.
   List<String> getVariables();

   // Returns a nice string representation of the expression.
   String toString();
}
```

You should write following classes, each of them corresponding to an atomic expression, and each of them should implement the Expression interface.
* `Num`, `Var` -- representing numbers and variables.
* Unary expressions: `Sin`, `Cos`, `Neg`.
* Binary expressions: `Plus`, `Minus`, `Mult`, `Div`, `Pow`, `Log`.

The `Log(b, x)` function is the log of `x` in base `b`, for example Log(2,8) = 3.

`Num` should have a constructor accepting a `double`.
`Var` should have a constructor accepting a `String`.
The unary expressions should have a constructor accepting an `Expression`.
The binary expressions should have a constructor accepting two `Expression`s. 
 
* You should also implement the abstract base classes `BaseExpression`, `UnaryExpression` and `BinaryExpression`, and have the different expression classes inherit from them, according to the
following hierarchy:

Try to put shared code in the base classes instead of the leaf classes. Example for candidate methods
that can be in the base classes are `double evaluate()` and `List<String> getVariables()`.
You can add whatever non-public methods you want to the base or to the non-abstract classes in order to help with code sharing.


