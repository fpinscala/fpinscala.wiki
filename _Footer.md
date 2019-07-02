All content on this wiki, including code and documentation, is licensed using [the MIT license](http://opensource.org/licenses/MIT). Contributors to this wiki agree to license their contributions using the MIT license.

Can anyone help me finish proving associativity on exercise 12.7.  I have expanded map2 with it's monadic definition, but am having trouble seeing similar structure between monadic associativity law (i.e. x.flatMap(f).flatMap(g) == x.flatMap(a => f(a).flatMap(g)) and fa.flatMap(a => unit(f(a, fb.flatMap(b => fc.flatMap(c => unit(f(b, c))))))), the latter being the expansion of the right hand side of the Applicative Functor associativity law, stated below:

map2(map2(fa, fb), fc) == map2(fa, map2(fb, fc))