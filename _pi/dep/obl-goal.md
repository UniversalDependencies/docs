---
layout: relation
title: 'obl:goal'
shortdef: 'oblique argument expressing the goal'
udver: '2'
---

Used for an accusative expressing the target or the direction of a movement.

Note that datives of purpose get simply `obl` and **not** `obl:goal`
and that spacial locatives receive `obl:lmod`.

~~~ sdparse
bodhisatto mātukucchiṃ okkami \n Bodisattva mother's-womb descended-into

obl:goal(okkami, mātukucchiṃ)
obl:goal(descended-into, mother's-womb)
~~~

Note that some avyayībhāva compounds express direction and thus also get `obl:goal`:

~~~ sdparse
Na puppha- gandho paṭi- vātam eti \n Not flower scent against wind goes

advmod(eti, Na)
compound:tp(gandho, puppha-)
nsubj(eti, gandho)
compound:av(vātam, paṭi-)
obl:goal(eti, vātam)
~~~

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:39:05 CET -->
