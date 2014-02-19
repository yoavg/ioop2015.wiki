** These instructions are required for **all** the code you submit **

Please follow them completely, or we will not be able to grade you code, and you will receive a 0 grade for the assignment.

* All your code should reside in a single `.zip` file named `assN.zip` where `N` is the assignment number.
* When the zip file is extracted, it should create a directory called `src`. All your other code should reside under the `src` directory. You can create other directories if you want.
* In the same directory where the zip file is extracted, should be a `makefile` with at least two targets:
   * `compile` will compile the code
   * `run` will run the main class

We should be able to run the following commands (on unix) to run your code:
```bash
unzip ass1.zip
make compile
make run
```

**TIP** you may want to add a `check` target to your makefile, that will run [checkstyle](CodingStyle) on all your code, and verify that `make check` runs smoothly, before you submit.
