---
layout: relation
title: 'compound:bv'
shortdef: 'bahuvrīhi compound'
udver: '2'
---

Bahuvrīhi compounds are exocentric compounds whose head takes on a possessive (descriptive) meaning.

We still choose to mark the heads of these compounds as `NOUN`s rather than changing them to `ADJ`.
We use the `compound:bv` deprel to mark that the prefix shifts its head to a possessive interpretation.

Take, for example, *sadevamanusse loke* ("in the world with gods and men"):

~~~ sdparse
sa-/ADP deva-/NOUN manusse/NOUN loke/NOUN \n with gods-and men in-world

compound:bv(manusse, sa-)
compound:dv(manusse, deva-)
nmod(loke, manusse)
compound:bv(men, with)
compound:dv(men, gods-and)
nmod(in-world, men)
~~~

Without the `compound:bv` prefix, *manusse* and *loke* would simply be two nouns in apposition.
It's the `compound:bv` here that explains how *manusse* modifies *loke*.

### When not to use `compound:bv` in a compound

In traditional Sanskritic grammar, any compound can be called "*bahuvrīhi*" when used in a possessive or a descriptive sense.

Compounds like *aḍḍhateḷasāni* ("with-a-half-as-the-thirteenth") or *sotukāma* ("desiring to hear") are not made descriptive by virtue of their prefix.
Their heads are already adjectives.

While such compounds are traditionally described as "*bahuvrīhi*" because of their overall descriptive function,
**in UD we do not** give their prefixes (*aḍḍha-*, *sotu-*, etc) the `compound:bv` deprel
as it doesn't accurately describe _their_ relationship to the head (even if it accurately describes the compound as a whole).

### When to use `compound:bv` in a compound

Use `compound:bv` when the prefix itself transforms the `NOUN` head to a possessive meaning.

We've already seen one example above in *sa-*, which is the most common `compound:bv` prefix.

Negative possessive relationships in *nir-* are also marked as *bahuvrīhi*:

~~~ sdparse
nip-/ADP purisa/NOUN \n without men

compound:bv(purisa, nip-)
compound:bv(men, without)
~~~

~~~ sdparse
nir-/ADP āyatta-/ADJ vuttī/NOUN \n without dependent livelihood

compound:bv(vuttī, nir-)
compound:kd(vuttī, āyatta-)
compound:bv(livelihood, without)
compound:kd(livelihood, dependent)
~~~

This includes compounds made privative via a participial prefix:

~~~ sdparse
vīta-/VERB rāga/NOUN \n freed-from passion

compound:bv(rāga, vīta-)
compound:bv(passion, freed-from)
~~~

Similarly, compounds given a positive possessive meaning via a participial prefix also get `compound:bv`.
For example, in the sentence *Ariyasāvako āgataphalo* ("The noble disciple has arrived at the fruit."):

~~~ sdparse
ariya-/ADJ sāvako/NOUN āgata-/VERB phalo/NOUN \n noble disciple arrived-at fruit

compound:kd(sāvako, ariya-)
nsubj(phalo, sāvako)
compound:bv(phalo, āgata-)

compound:kd(disciple, noble)
nsubj(fruit, disciple)
compound:bv(fruit, arrived-at)
~~~

Or in the phrase *kumāro katapuñño* ("the prince full of merit"):

~~~ sdparse
kumāro/NOUN kata-/VERB puñño/NOUN \n prince has-made merit

nmod(kumāro, puñño)
compound:bv(puñño, kata-)
nmod(prince, merit)
compound:bv(merit, has-made)
~~~

These prefixes all get `compound:bv` to mark the possessive nature of the target `NOUN` heads.

### When not to use a compound at all

Remember that many adjectives in *sa-* and *nir-* are lexicalized and thus don't need to be analyzed as productive compounds at all.

Adjectives like *sadevaka* ("inhabited by gods"), *nittaṇha* ("freed from craving"), etc have their own headwords in the Dictionary of Pāli and can be given as lemmas directly.

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
