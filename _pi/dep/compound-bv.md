---
layout: relation
title: 'compound:bv'
shortdef: 'bahuvrīhi compound'
udver: '2'
---

Bahuvrīhi compounds are exocentric compounds indicating a possessive relationship:

~~~ sdparse
sa-/ADP deva-/NOUN manussāya/NOUN \n with gods-and men

compound:bv(manussāya, sa-)
compound:dv(manussāya, deva-)
compound:bv(men, with)
compound:dv(men, gods-and)
~~~

A negative possessive relationship would also be *bahuvrīhi*:

~~~ sdparse
nir-/ADP āyatta-/ADJ vuttī/NOUN \n without dependent livelihood

compound:bv(vuttī, nir-)
compound:kd(vuttī, āyatta-)
compound:bv(livelihood, without)
compound:kd(livelihood, dependency)
~~~

We still mark these heads as `NOUN`s rather than changing them to `ADJ`
because we let the `compound:bv` deprel mark that these prefixes shift them to the adjectival interpretation.

Note that compounds like *aḍḍhateḷasāni* ("with-a-half-as-the-thirteenth") get marked as `compound:tp` because its head is already an `ADJ`.

### Important caveat on lexicalized adjectives

Many adjectives in *sa-* / *nir-* have been lexicalized and thus don't need to be analyzed as (productive) compounds at all.
Words like *sadevaka* ("inhabited by gods"), *nippurisa* ("entirely women"), etc are in the PTS dictionaries as their own words and need not be split.

Because of the above restrictions, we use `compound:bv` somewhat rarely.

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
