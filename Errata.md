Official list of errata:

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