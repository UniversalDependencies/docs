---
layout: relation
title: 'compound:bv'
shortdef: 'bahuvrīhi compound'
udver: '2'
---

Bahuvrīhi compounds are exocentric compounds indicating a possessive relationship:

~~~ sdparse
sa- devake \n with gods

compound:bv(devake, sa-)
compound:bv(gods, with)
~~~

A negative possessive relationship would also be *bahuvrīhi*:

~~~ sdparse
nip- purisehi \n without men

compound:bv(purisehi, nip-)
compound:bv(men, without)
~~~

We still mark these heads as `NOUN`s rather than changing them to `ADJ`
because we let the `compound:bv` deprel mark that these prefixes shift them to the adjectival interpretation.

Note that compounds like *aḍḍhateḷasāni* ("with-a-half-as-the-thirteenth") get marked as `compound:tp` because its head is already an `ADJ`.

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
