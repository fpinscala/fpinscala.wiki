### How to use this page

Please help make this page into the very best resource for a reader of this chapter of the book! You can add questions about the chapter's content or about a particular exercise (which you _or_ someone else can answer), link to alternate answers or relevant blog posts, or just help clean up and curate the content on this page. 

Use this top section for any meta-discussion related to management of this wiki.

Unprocessed questions - 


***

__Contents__
* [Exercises](#s1): Listing of exercises with exercise prompts, links to answers (including community provided alternate/corrected answers), and questions about exercises / answers / explanations
* [FAQ](#s2): Questions related to the chapter content, but not associated with any particular exercise
* [Notes](#s3): Chapter notes and links to further reading related to the content in this chapter

### <a id="s1"/> Exercises

EXERCISE 1: Write a function to get the nth Fibonacci number. The first two Fibonacci numbers are 0 and 1, and the next number is always the sum of the previous two. Your definition should use a local tail-recursive function. (Note that the nth Fibonacci number has a [closed form solution](http://en.wikipedia.org/wiki/Fibonacci_number#Closed-form_expression). Using that would be cheating; the point here is just to get some practice writing loops using tail-recursive functions.)

``` scala
def fib(n: Int): Int
```

[Official answer](/pchiusano/fpinscala/blob/master/answers/src/main/scala/fpinscala/gettingstarted/GettingStarted.scala#L37)

EXERCISE 2: Implement isSorted, which checks whether an Array[A] is sorted according to a given comparison function.

``` scala
def isSorted[A](as: Array[A], gt: (A,A) => Boolean): Boolean
```

[Official answer](https://github.com/pchiusano/fpinscala/blob/master/answers/src/main/scala/fpinscala/gettingstarted/GettingStarted.scala#L139)

### <a id="s2"/> FAQ

##### Are tail calls optimized if the `@annotation.tailrec` annotation isn't there?
They are still optimized, but the compiler won't warn you if it can't do the tail call optimization. 

##### Is there a list of other annotation types somewhere? 
See the [Scaladoc for the Annotation class](http://www.scala-lang.org/api/current/index.html#scala.annotation.Annotation), and expand the 'known subclasses section'. 

##### Is the common style to define loops using local function, rather than a (private) standalone function? 
Yes, this is much more common. There's no need to pollute the namespace with helper functions you aren't expecting to be called by anyone. 

could replace book answer for isSorted to use length < 2 || go(0)
interesting fact a || go(x) is tail recursive, likewise for a && go(x)

### <a id="s3"/> Notes

{Scala documentation}
We assume in this chapter that you have the Scala compiler and interpreter already up and running. See [the documentation page of Scala's website](http://www.scala-lang.org/documentation/) for more details about how to get Scala set up and links to lots of supplementary material about Scala itself.

#### Factorial and Fibonacci ####

{factorial} {Fibonacci sequence}
We also assume some familiarity with the [factorial function](http://en.wikipedia.org/wiki/Factorial) and we give only a brief explanation of the [Fibonacci sequence](http://en.wikipedia.org/wiki/Fibonacci_number).

#### Lambda calculus ####

{lambda calculus}
The notions of first-class and higher-order functions are formalized by the [lambda calculus](http://en.wikipedia.org/wiki/Lambda_calculus).

#### Parametric polymorphism ####

{parametric polymorphism}
For more on parametric polymorphism, see [the Wikipedia article.](http://en.wikipedia.org/wiki/Type_variable)

#### Parametricity ####

{parametricity} {Wadler, Philip}
When we can "follow the type" of a function to derive the only possible implementation, we say that the definition is _given by parametricity_. See [the Wikipedia article on parametricity](http://en.wikipedia.org/wiki/Parametricity), and Philip Wadler's paper [Theorems for free!](http://homepages.inf.ed.ac.uk/wadler/topics/parametricity.html)

#### Curry ####

{currying} {Curry, Haskell} {Curry-Howard isomorphism}
The idea of [Currying](http://en.wikipedia.org/wiki/Currying) is named after the mathematician [Haskell Curry.](http://en.wikipedia.org/wiki/Haskell_Curry) He also discovered one of the most important results in computer science, the [Curry-Howard isomorphism](http://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence) which says that _a program is a logical proof, and the hypothesis that it proves is its type_.

#### Function composition ####

{composition of functions}
Function composition in functional programming is closely related to [function composition in mathematics.](http://en.wikipedia.org/wiki/Function_composition)

