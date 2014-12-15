Official list of errata:

_Pg xviii in About this Book_: URL is incorrectly listed as https://github.com/fpinscala/fpinscla (note missing 'a'), should be https://github.com/fpinscala/fpinscala

_Pg 82_: `Int.MaxValue` is incorrectly capitalized as `Int.maxValue` in the exercise prompt for `6.1`

_Pg 86_: Definition of `nonNegativeLessThan` at bottom of page incorrectly reuses `rng` variable for recursive call. Definition should be: 

```Scala
def nonNegativeLessThan(n: Int): Rand[Int] = { rng => 
  val (i, rng2) = nonNegativeInt(rng)
  val mod = i % n
  if (i + (n-1) - mod >= 0)
    (mod, rng2)
  else nonNegativeLessThan(n)(rng2)
}
```

_Pg 74_: Figure contains a typo, "strean elements" instead of "stream elements"

_Pg 150_: Listing 9.1 has a gratuitous nonstrict function argument in the definition of `|` in `ParserOps`. The definition should be:

```Scala
case class ParserOps[A](p: Parser[A]) {
  def |[B>:A](p2: Parser[B]): Parser[B] = self.or(p,p2) 
  def or[B>:A](p2: Parser[B]): Parser[B] = self.or(p,p2)
}
```

_Pg 150_: Examples given for `listOfN` are incorrect. Should be:

```Scala
run(listOfN(3, "ab" | "cad"))("ababcad") == Right(List("ab","ab","cad"))
run(listOfN(3, "ab" | "cad"))("cadabab") == Right(List("cad","ab","ab"))
run(listOfN(3, "ab" | "cad"))("ababab") == Right(List("ab","ab","ab"))
```