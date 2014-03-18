### How to use this page

Please help make this page into the very best resource for a reader of this chapter of the book! You can add questions about the chapter's content or about a particular exercise (which you _or_ someone else can answer), link to alternate answers or relevant blog posts, or just help clean up and curate the content on this page. 

Use this top section for any meta-discussion related to management of this wiki.

***

__Contents__
* [Exercises](#s1): Listing of exercises with exercise prompts, links to answers (including community provided alternate/corrected answers), and questions about exercises / answers / explanations
* [FAQ](#s2): Questions related to the chapter content, but not associated with any particular exercise
* [Notes](#s3): Official chapter notes and discussion about chapter content
* [Links](#s4): Links to further reading, related to the content in this chapter

### <a id="s1"/> Exercises

### <a id="s2"/> FAQ

### <a id="s3"/> Notes

Todo: mention partiality, dependent types, and total functional programming.
Better explanation of `[B >: A]` variance annotations, positive and negative position.
More on for comprehension desugaring, full explanation

Old sidebar on variance:

Recall that the `+A` in `Option[+A]` declares that, for example, `Option[Dog]` is a subtype of `Option[Animal]` (and that `None`, having type `Option[Nothing]`, is a subtype of any `Option[A]`). But why are we forced to accept a _supertype_ of `A` (as indicated by the `[B >: A]`) in `getOrElse` and `orElse`? This is a subtle issue, and understanding it isn't essential for our purposes, though we provide a brief explanation here. Also see the chapter notes for further reading.

Another way to state the `+A` annotation is that we're telling Scala that in _all contexts_ it's safe to convert this `A` to a supertype of `A`--`Dog` may be converted to `Animal`, for instance. Scala (correctly) won't let us provide this annotation unless all members of a type _agree_ it's safe to do this conversion. Let's see the contradiction if `orElse` had the following (simpler) signature:

```scala
trait Option[+A] {
  def orElse(o: Option[A]): Option[A]
  ...
}
```

This is problematic--since `orElse` is a function accepting an `Option[A]` as an argument, this is a place where we may only convert `A` to a _subtype_ of `A`. Why? Like any function, `orElse` must be passed a subtype of the type of argument it accepts--a `Dog => R` can be called with a `Poodle` or `Dog`, not an arbitrary `Animal`. (We therefore say that such functions are _contravariant_ in their argument type.) But the fact that we have a member of `Option[A]` that only allows subtypes of `A` contradicts the `+A` in `Option[A]`, which says that in _all contexts_ we can convert this `A` to any _supertype_ of `A`. Contradictions like this will result in a compile error like `"covariant type A occurs in contravariant position"`. Scala must enforce that no such contradictions exist, or we could circumvent the type-checker and easily write programs that gave a type error at runtime, in the form of a `ClassCastException`.

The more complicated signature fixes the contradiction by not mentioning `A` in any of the function arguments:

```
def orElse[B >: A](o: Option[B]): Option[B]
```

### <a id="s4"/> Links
* [Total Functional Programming](http://www.jucs.org/jucs_10_7/total_functional_programming/jucs_10_07_0751_0768_turner.pdf)