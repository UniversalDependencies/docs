---
layout: relation
title: 'compound:dg'
shortdef: 'dvigu compound'
udver: '2'
---

Dvigu compounds are compounds whose dependent is a cardinal number quantifying the head.

~~~ sdparse
satta- ratanāni \n seven-fold jewels

compound:dg(ratanāni, satta-)
compound:dg(jewels, seven-fold)
~~~

Note that "hundreds" and "thousands" in Pāli are often done in the reverse order, with the number as the final member and the quantified noun modifying it. For such words, the unit gets the [compound:tp]() `deprel`.

Additive numbers (e.g. *aṭṭhasaṭṭhi*, "eight-and-sixty") get the [compound:dv]() relation.

All of these types of numerical relations can appear in a single compound, such as:

~~~ sdparse
eka- navuti- vassa- sahassāni \n 1-and 90 of-rains thousands

compound:dv(navuti-, eka-)
compound:dg(sahassāni, navuti-)
compound:tp(sahassāni, vassa-)
compound:dv(90, 1-and)
compound:dg(thousands, 90)
compound:tp(thousands, of-rains)
~~~
<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
