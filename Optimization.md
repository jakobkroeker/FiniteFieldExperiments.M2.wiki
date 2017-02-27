 -best : implement common functionality in C++ in a way that a full experiment run  can be done in C++ without interaction,
that is, 
```
valuesAt
jacobianAt,
rankJacobianAt,
JetAt,
interpolatedComponentsAt
```
We did this ( except  `interpolatedComponentsAt`) for the centerfocus problem

If a user provides an (evaluation) function in Macaulay2, this can only be done in case it is possible to compile that  function on the fly to something fast.

partial improvements:
- support implementation of fast computing in Ring[eps]/eps^precision in Macaulay2 kernel


- Advanced: 
redesign the algorithms in such a way that (parts of them) are implementable on graphic cards or 
is able to utilise SIMD-features of a modern CPU (sse instructions)
(Algorithmus muss fliessbandfähig werden oder in Matrix-Matrix operationen umschreibbar, das heisst
simpleinstruction Multiple data muss anwendbar werden..)

Proposal for centerfocus: for example, one thread computes the focal values s1 for a bunch of points, then another thread kicks out points where s1 is zero (result ist L1). the third tread computes s2 for the points in L1 and so on.
- read how to design algorithms for graphic cards.


- the centerfocus implementation in C++ shows that if a cas/implementation is not well suited for a certain task, 
or does not utilize the hardware specifics (e.g. sse operations) it mostly produces heat. But the speed is not for free. The question is, is an optimization worthwhile? I do not know...


