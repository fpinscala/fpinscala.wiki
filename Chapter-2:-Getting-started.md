### How to use this page

Please help make this page into the very best resource for a reader of this chapter of the book! You can add questions about the chapter's content or about a particular exercise (which you _or_ someone else can answer), link to alternate answers or relevant blog posts, or just help clean up and curate the content on this page. 

Use this top section for any meta-discussion related to management of this wiki.

Unprocessed questions - 


***

__Contents__
* [Exercises](#s1): Listing of exercises with exercise prompts, links to answers (including community provided alternate/corrected answers), and questions about exercises / answers / explanations
* [FAQ](#s2): Questions related to the chapter content, but not associated with any particular exercise
* [Links](#s3): Links to further reading, related to the content in this chapter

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

### <a id="s3"/> Links