__Contents__
* [Notes](#notes): Chapter notes and links to further reading related to the content in this chapter
* [FAQ](#faq): Questions related to the chapter content. Feel free to add questions and/or answers here related to the chapter.

### Notes

We assume in this chapter that you have the Scala compiler and interpreter already up and running. See [the documentation page of Scala's website](http://www.scala-lang.org/documentation/) for more details about how to get Scala set up and links to lots of supplementary material about Scala itself.

#### Factorial and Fibonacci ####

We also assume some familiarity with the [factorial function](http://en.wikipedia.org/wiki/Factorial) and we give only a brief explanation of the [Fibonacci sequence](http://en.wikipedia.org/wiki/Fibonacci_number).

A reader has suggested that when asking for the nth fibonacci number it should be based from 1, not 0 like the current solution. i.e.
```
def fib(n: Int): Int = {
    @annotation.tailrec
    def loop(n: Int, prev: Int, curr: Int): Int =
      if (n <= 1) prev   //instead of n == 0. Really n at 0 should be undefined but I'm just returning 0 here...
      else loop(n-1, curr, prev + curr)
      
    loop(n, 0, 1)
  }
```

#### Lambda calculus ####

The notions of first-class and higher-order functions are formalized by the [lambda calculus](http://en.wikipedia.org/wiki/Lambda_calculus).

#### Parametric polymorphism ####

For more on parametric polymorphism, see [the Wikipedia article.](http://en.wikipedia.org/wiki/Type_variable)

#### Parametricity ####

When we can "follow the type" of a function to derive the only possible implementation, we say that the definition is _given by parametricity_. See [the Wikipedia article on parametricity](http://en.wikipedia.org/wiki/Parametricity), and Philip Wadler's excellent paper [Theorems for free!](http://homepages.inf.ed.ac.uk/wadler/topics/parametricity.html)

#### Curry ####

The idea of [Currying](http://en.wikipedia.org/wiki/Currying) is named after the mathematician [Haskell Curry.](http://en.wikipedia.org/wiki/Haskell_Curry) He also discovered one of the most important results in computer science, the [Curry-Howard isomorphism](http://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence) which says that _a program is a logical proof, and the hypothesis that it proves is its type_.

#### Function composition ####

Function composition in functional programming is closely related to [function composition in mathematics.](http://en.wikipedia.org/wiki/Function_composition)

### Tests

The tests for all public methods can be found here: [unit-tests](https://github.com/artemkorsakov/fpinscala/tree/second-edition/exercises/src/test/scala/fpinscala)

There is a test for each public function written in the exercises. The test for file `package.file.scala` is in file `package.fileSuite.scala`. E.g. the test for file `fpinscala.gettingstarted.GettingStarted.scala` is in file `fpinscala.gettingstarted.GettingStartedSuite.scala`.

To run a test, e.g. `test("MyProgram.abs")`, just run test method `fpinscala.gettingstarted.GettingStartedSuite.test("MyProgram.abs")`.

To run all test just run command `sbt test` or `test` in sbt console.

To run all test in only one Suite run command `sbt testOnly fpinscala.gettingstarted.GettingStartedSuite` or `testOnly fpinscala.gettingstarted.GettingStartedSuite` in sbt console.

If a tests is successful, then output is produced like this:
```
[info] Tests: succeeded 34, failed 0, canceled 0, ignored 0, pending 0
[info] All tests passed.
``` 

If any one of the test's assertions fails, then the message associated with the first such failing assertion is output. e.g. 

`> testOnly fpinscala.gettingstarted.GettingStartedSuite`
```
...
[info] - List.appendViaFoldRight *** FAILED ***
[info]   Cons(1,Cons(2,Cons(3,Cons(4,Cons(1,Nil))))) did not equal Cons(1,Cons(1,Cons(2,Cons(3,Cons(4,Nil))))) (ListSuite.scala:168)
...
```

If you run a test method before implementing the function that it tests, e.g. `incrementEach`, then you'll get output of the following form: 

```
...
[info] - List.incrementEach *** FAILED ***
[info]   scala.NotImplementedError: an implementation is missing
...
```

### FAQ

##### Are tail calls optimized if the `@annotation.tailrec` annotation isn't there?
They are still optimized, but the compiler won't warn you if it can't do the tail call optimization. 

##### Is there a list of other annotation types somewhere? 
See the [Scaladoc for the Annotation class](http://www.scala-lang.org/api/current/index.html#scala.annotation.Annotation), and expand the "known subclasses" section. 

##### Is the common style to define loops using local functions, rather than (private) standalone functions? 
Yes, this is much more common. There's no need to pollute the namespace with helper functions you don't expect anyone to call. 

##### Is `a || go(x)` considered a tail call? What about `a && go(x)`?
Yes