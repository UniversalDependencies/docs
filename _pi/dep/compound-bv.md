---
layout: relation
title: 'compound:bv'
shortdef: 'bahuvrīhi compound'
udver: '2'
---

Bahuvrīhi compounds are exocentric compounds whose head takes on a possessive (descriptive) meaning.

We still choose to mark the heads of these compounds as `NOUN`s rather than changing them to `ADJ`.
We use the `compound:bv` deprel to mark that the prefix shifted its head to a possessive (`nmod`) interpretation.

Take, for example, *sadevamanussāya loke* ("in the world of gods and men"):

~~~ sdparse
sa-/ADP deva-/NOUN manussāya/NOUN loke/NOUN \n with gods-and men in-world

compound:bv(manussāya, sa-)
compound:dv(manussāya, deva-)
nmod(loke, manussāya)
compound:bv(men, with)
compound:dv(men, gods-and)
nmod(in-world, men)
~~~

Without the `compound:bv` to modify it, we might read the subsequent noun as an `appos` to the compound head noun.
This function of the prefix modifying our interpretation of the head is marked with `compound:bv`.

### When not to use `compound:bv` in a compound

In traditional, Sanskritic grammar, any compound can be called "*bahuvrīhi*" when used in a possessive or a descriptive sense.

Compounds like *aḍḍhateḷasāni* ("with-a-half-as-the-thirteenth") whose head is already an `ADJ` or compounds like *sotukāma* ("desiring to hear") whose head is already a `VERB`,
such compounds are not transformed into being descriptive by virtue of their prefix.
Their heads are already descriptive.

While such compounds are traditionally described as "*bahuvrīhi*" because of their overall function,
**in UD we do not** give their prefixes (*aḍḍha-*, *sotu-*, etc) the `compound:bv` deprel
as it doesn't describe _their_ relationship to the head.

### When to use `compound:bv` in a compound

When the compound prefix itself transforms the `NOUN` head to a possessive meaning, that's when to use `compound:bv`.

We've already above seen one example in *sa-*, which is the most common `compound:bv` prefix.

Negative possessive relationships in *nir-* are also marked as *bahuvrīhi*:

~~~ sdparse
nip- purisa \n without men

compound:bv(purisa, nip-)
compound:bv(men, without)
~~~

~~~ sdparse
nir-/ADP āyatta-/ADJ vuttī/NOUN \n without dependent livelihood

compound:bv(vuttī, nir-)
compound:kd(vuttī, āyatta-)
compound:bv(livelihood, without)
compound:kd(livelihood, dependency)
~~~

This includes compounds made privative via a participial prefix:

~~~ sdparse
vīta-/VERB rāga/NOUN \n freed-from passion

compound:bv(rāga, vīta-)
compound:bv(passion, freed-from)
~~~

Ornative, participial prefixes also get `compound:bv`.
For example, in the sentence *Ariyasāvako āgataphalo* ("The noble disciple has arrived at the fruit.")

~~~ sdparse
ariya-/ADJ sāvako/NOUN āgata-/VERB phalo/NOUN \n noble disciple arrived-at fruit

compound:kd(sāvako, ariya-)
nsubj(phalo, sāvako)
compound:bv(phalo, āgata-)

compound:kd(disciple, noble)
nsubj(fruit, disciple)
compound:bv(fruit, arrived-at)
~~~

Or in the phrase *kumāro katapuñño* ("the price full of merit"):

~~~ sdparse
kumāro/NOUN kata-/VERB puñño/NOUN \n prince has-made merit

nmod(kumāro, puñño)
compound:bv(puñña, kata-)
nmod(prince, merit)
compound:bv(merit, has-made)
~~~

These prefixes all get `compound:bv` to mark the possessive nature of the target `NOUN` heads.

### Lexicalized adjectives: When to not use a compound at all

Many adjectives in *sa-*, and most in *nir-*, are lexicalized and thus don't need to be analyzed as productive compounds at all.

Adjectives like *sadevaka* ("inhabited by gods"), *nittaṇha* ("freed from craving"), etc have their own headwords in the Dictionary of Pāli and can be given as a lemma directly.

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
