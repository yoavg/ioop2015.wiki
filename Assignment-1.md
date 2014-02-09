## Assignment 1 - Java for C programmers

In this assignment you will write a few simple java programs in a procedural (**not** Object Oriented) style.
The purpose of this assignment is to refresh your memory on the *Intro to CS* course material, get you up to speed with the basic java syntax.

### 1. Factorial

Write a program for calculating the factorial function. Your code should reside in a file named `Factorial.java`. The program will read a number `n` from the commandline, and will then calculate `n!` twice, once using a recursive definition, and once using an iterative procedure, and print out the result.

For example, invocation of your program should look like this:
```
> java Factorial 5
recursive: 120
iterative: 120
```

(lines starting with `>` are what you write to the shell, other lines are expected output).

Your `main(String[] args)` method will read the input number from the `args` array and convert it from a string to an integer.  It will then call the two methods:
```java
public static long factorialIter(long n);
public static long factorialRecursive(long n);
```
and print the results.

### 