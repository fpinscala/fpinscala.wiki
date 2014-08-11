### Notes

As mentioned in the text, an I/O monad is a kind of lowest common denominator for embedding externally-interpreted effects in a pure language--the model when programming _within_ `IO` is much the same as ordinary imperative programming. Hence, ever since the `IO` monad was first introduced in the early 1990s, functional programmers have been interested in finding more compositional ways of assembling programs that talk to the external world.

For a while, lazy I/O was still quite commonly used, despite its problems. Oleg Kiselyov, a prominent Haskell programmer and researcher, was very vocal in [pointing out the problems with lazy I/O](http://okmij.org/ftp/Haskell/Iteratee/Lazy-vs-correct.txt), and popularized the concept of _iteratees_, which is an early "ancestor" of the library we developed in this chapter. For more background, see [Oleg's page on stream processing](http://okmij.org/ftp/Streams.html). For a gentler exposition to iteratees, also see "Iteratee: Teaching an old fold new tricks" in [Issue 16 of The Monad Reader](http://themonadreader.files.wordpress.com/2010/05/issue16.pdf). [Oleg's site](http://okmij.org/ftp/) is a treasure trove of resources covering various aspects of FP, we highly recommend spending some time there.

In the past 5 years or so, there have been a number of variations developed on the basic idea of iteratees, generally aimed at making simpler to use and/or more expressive libraries. In Haskell, see the [conduit](https://www.fpcomplete.com/user/snoyberg/library-documentation/conduit-overview) and [pipes](https://hackage.haskell.org/package/pipes-4.1.2/docs/Pipes-Tutorial.html) packages, as well as Edward Kmett's [machines](https://hackage.haskell.org/package/machines) package, which is the library which most closely related to the one in this chapter. 

There's been some pushback in the Haskell community that the conduit and pipes packages are overly complicated, and this has led to the development of [io-streams](http://hackage.haskell.org/package/io-streams-1.0.1.0/docs/System-IO-Streams-Tutorial.html) package. The library is simpler in the sense that it is specialized to `IO` and bakes certain features directly into the basic stream types used, but in our opinion, this library isn't really a full replacement for a library like conduit, pipes, or machines. An important goal of a stream processing library is to allow for pure stream processing logic (often a majority of processing logic) to be defined separately from any I/O. Although having a more convenient abstraction for I/O streams is useful, more general purpose, abstract libraries are still important.

In the Scala world, the [scalaz-stream library](https://github.com/scalaz/scalaz-stream) developed out of work on [machines](https://hackage.haskell.org/package/machines) and the library developed here. Prior to that, there were ports of iteratees in the core [scalaz library](https://github.com/scalaz/scalaz).

#### Functional reactive programming ####

Streaming processing and incremental I/O might not seem to have much to do with UI programming, but the problems are related.

TODO

### FAQ

Feel free to add questions (and answers) here relevant to the chapter.