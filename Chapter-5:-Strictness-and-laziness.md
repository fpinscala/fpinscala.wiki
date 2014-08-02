### How to use this page

Please help make this page into the very best resource for a reader of this chapter of the book! You can add questions about the chapter's content or about a particular exercise (which you _or_ someone else can answer), link to alternate answers or relevant blog posts, or just help clean up and curate the content on this page. 

Use this top section for any meta-discussion related to management of this wiki.

Unprocessed questions - 

***

__Contents__
* [Exercises](#s1): Listing of exercises with exercise prompts, links to answers (including community provided alternate/corrected answers), and questions about exercises / answers / explanations
* [FAQ](#s2): Questions related to the chapter content, but not associated with any particular exercise
* [Notes](#s3): Official chapter notes
* [Links](#s4): Additional links to further reading, related to the content in this chapter

### <a id="s1"/> Exercises

### <a id="s2"/> FAQ

### <a id="s3"/> Notes

#### Non-strictness vs laziness

[The Haskell website](http://www.haskell.org/haskellwiki/Lazy_vs._non-strict) has a good explanation of the difference between _non-strictness_ and _laziness_.

In short, "non-strict" just means "not strict". There are many possible [evaluation strategies](http://en.wikipedia.org/wiki/Evaluation_strategy) one could employ when evaluating a program, and [strict evaluation](http://en.wikipedia.org/wiki/Strict_evaluation) is one of them. [Non-strict evaluation](http://en.wikipedia.org/wiki/Non-strict_evaluation#Non-strict_evaluation) is a _class_ of evaluation strategies, and [lazy evaluation](http://en.wikipedia.org/wiki/Lazy_evaluation) is one non-strict strategy (also known as "call-by-need").

In Scala, non-strict arguments are sometimes called "by name" arguments, in reference to the fact that the evaluation strategy Scala employs for those arguments is [call-by-name](http://en.wikipedia.org/wiki/Call_by_name#Call_by_name). We can turn an argument into call-by-need by caching it in a `lazy val` inside the function:

``` scala
def pairIf[A](b: Boolean, x: => A) = {
  lazy val y = x
  if (b) (y, y)
}
```

This function will evaluate `x` only once, or never if the boolean `b` is `false`. If we said `(x, x)` instead of `(y, y)`, it would evaluate `x` twice.

#### Corecursion and codata

The [Wikipedia article on corecursion](http://en.wikipedia.org/wiki/Corecursion) is a good starting point for understanding the concept.

The article on [Coinduction](http://en.wikipedia.org/wiki/Coinduction) has some further links. Dan Piponi's article ["Data and Codata"](http://blog.sigfpe.com/2007/07/data-and-codata.html) talks about corecursion as "guarded" recursion.

Ralf Hinze's paper ["Reasoning about Codata"](http://www.cs.ox.ac.uk/ralf.hinze/publications/CEFP09.pdf) brings equational reasoning to corecursive programs by employing applicative functors. Hinze's paper will be more comprehensible to readers who have finished part 3 of our book.

#### Tying the knot

Non-strictness allows us to create cyclic streams such as:

``` scala
val cyclic: Stream[Int] = 0 #:: 1 #:: cyclic
```

This may seem like it shouldn't work. The stream is referencing itself in its own tail! But the trick is that the `#::` constructor is non-strict in its second argument. The evaluation of `cyclic` will stop without expanding the expression `1 #:: cyclic`. It's not until somebody takes the `tail` of the `tail` of `cyclic` that the recursive reference is expanded, and again it expands only one element at a time, allowing for an infinite, cyclic stream.

Note that the `cyclic` stream is reusing its own structure. `cyclic.tail.tail` is not a new stream that looks like `cyclic`. It really is the same object as `cyclic` in every sense:

```
scala> cyclic.tail.tail eq cyclic
res0: Boolean = true
```

This technique is sometimes called "Tying the Knot". For more information see the [Haskell.org article](http://www.haskell.org/haskellwiki/Tying_the_Knot).

However, be careful of creating such structures using the Scala standard library's `Stream`. They can be quite fragile.

### <a id="s4"/> Links