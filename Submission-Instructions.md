**These instructions are required for ALL the code you submit**

Please follow them completely, or we will not be able to grade you code, and you will receive a 0 grade for the assignment.

* All your code should reside in a single `.zip` file named `assN.zip` where `N` is the assignment number.
* When the zip file is extracted, it should create a directory called `src`. All your other code should reside under the `src` directory. You can create other directories if you want.
* The `src` directory should include a `makefile` with at least two targets:
   * `compile` will compile the code
   * `run` will run the main class
      * In case there are several tasks with runnable parts, you should have one target for each task, called runX or runX-Y where X and X-Y are the task numbers. For example `run2` or `run2-1`.
      * In case the task requires commandline parameters, your run target should supply parameters with reasonable values.  We may later run your code with other values.

We should be able to run the following commands (on unix) to run your code:
```bash
unzip ass1.zip
cd src
make compile
make run
```

**TIP** you may want to add a `check` target to your makefile, that will run [checkstyle](CodingStyle) on all your code, and verify that `make check` runs smoothly, before you submit.

### A note on build systems

Note that `make` is not the preferred way to build java projects. We chose to use `make` because you are familiar with it from the intro course. The standard build tools for java are [ant](http://ant.apache.org/) and [maven](http://maven.apache.org/).

Those of you who prefer to use `ant` or `maven` instead of `make` are allowed to do so. Just supply the appropriate build file, and make sure the above commands work if we replace `make` but `ant` or `maven`.  