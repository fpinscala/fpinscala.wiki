### How to use this page

Please help make this page into the very best resource for a reader of this chapter of the book! You can add questions about the chapter's content or about a particular exercise (which you _or_ someone else can answer), link to alternate answers or relevant blog posts, or just help clean up and curate the content on this page. 

Use this top section for any meta-discussion related to management of this wiki.

Unprocessed questions - 

***

__Contents__
* [Exercises](#s1): Listing of exercises with exercise prompts, links to answers (including community provided alternate/corrected answers), and questions about exercises / answers / explanations
* [FAQ](#s2): Questions related to the chapter content, but not associated with any particular exercise
* [Chapter notes](#s3): Official chapter notes
* [Links](#s4): Additional links to further reading, related to the content in this chapter

### <a id="s1"/> Exercises

### <a id="s2"/> FAQ

### <a id="s3"/> Chapter notes

#### Monad laws through `join`

There is a formulation of the monad laws that we don't discuss in the chapter. We talk about the associative law in terms of `flatMap` and `compose` (Kleisli composition), but we can also state it in terms of `join`:

```
join(join(x)) == join(map(x)(join))
```

That is, if we have a value `x` of type `F[F[F[A]]]`, we can `join` twice to get `F[A]`, or we can `map` `join` over the outer `F` and then `join` the result of that.

This is saying that in "flattening" `F[F[F[A]]]` to `F[A]`, it should not matter whether we first join the two "inner" `F`s or the two "outer" `F`s. This is easy to see with the `List` monad. If we have a `List` of `List`s of `List`s, like this...

``` scala
val x: List[List[List[Int]]] =
  List(List(List(1,2), List(3,4)), List(List(5,6), List(7,8)))
```

...it should not matter whether we flatten the inner lists or the outer lists first:

```
scala> val y1 = x.flatten
y1: List[List[Int]] = List(List(1, 2), List(3, 4), List(5, 6), List(7, 8))

scala> val y2 = x.map(_.flatten)
y2: List[List[Int]] = List(List(1, 2, 3, 4), List(5, 6, 7, 8))

scala> y1.flatten
res0: List[Int] = List(1, 2, 3, 4, 5, 6, 7, 8)

scala> y2.flatten
res1: List[Int] = List(1, 2, 3, 4, 5, 6, 7, 8)
```

This is the same as saying that in the expression `((1 + 2) + (3 + 4)) + ((5 + 6) + (7 + 8))`, it doesn't matter whether we remove the inner brackets first to get `(1 + 2 + 3 + 4) + (5 + 6 + 7 + 8)` or the outer brackets first to get `(1 + 2) + (3 + 4) + (5 + 6) + (7 + 8)`. In both cases we end up with `1 + 2 + 3 + 4 + 5 + 6 + 7 + 8`. The reason it doesn't matter is that `+` is _associative_. So then it's easy to see how the monad law is an _associative law_.

The identity laws in terms of `join` are similarly simple:

```
join(unit(x)) == x      // left identity
join(map(x)(unit)) == x // right identity
```

In terms of the list monad as above, the identity laws are saying that we can add brackets either on the inside or the outside. Whichever we do, `join` will behave the same way:

```
scala> val x = List(1,2,3)
x: List[Int] = List(1, 2, 3)

scala> List(x).flatten
res0: List[Int] = List(1, 2, 3)

scala> x.map(List(_)).flatten
res1: List[Int] = List(1, 2, 3)
```

#### Monads in Category Theory

In [Category Theory](http://en.wikipedia.org/wiki/Category_theory), a [Monad](http://en.wikipedia.org/wiki/Monad_%28category_theory%29) is a [functor](http://en.wikipedia.org/wiki/Functor) equipped with a pair of [natural transformations](http://en.wikipedia.org/wiki/Natural_transformation) satisfying the laws of [associativity](http://en.wikipedia.org/wiki/Associativity) and [identity](http://en.wikipedia.org/wiki/Identity_%28mathematics%29).

What does this mean? If we restrict ourselves to the category of Scala types (with Scala types as the objects and functions as the arrows), we can state this in Scala terms.

A `Functor` is just a type constructor for which `map` can be implemented:

``` scala
trait Functor[F[_]] {
  def map[A,B](fa: F[A])(f: A => B): F[B]
}
```

A _natural transformation_ from a functor `F` to a functor `G` is just a polymorphic function:

``` scala
trait Transform[F[_], G[_]] {
  def apply[A](fa: F[A]): G[A]
}
```

The natural transformations that form a _monad_ for `F` are `unit` and `join`:

``` scala
type Id[A] = A

val unit[F](F: Monad[F]) = new Transform[Id, F] {
  def apply(a: A): F[A] = F.unit(a)
}

val join[F](F: Monad[F]) = new Transform[({type f[x] = F[F[x]]})#f, F] {
  def apply(ffa: F[F[A]]): F[A] = F.join(ffa)
}
```

#### Monads and monoids

#### Reader monad

### <a id="s4"/> Links

* [The essence of functional programming](http://www.eliza.ch/doc/wadler92essence_of_FP.pdf)
