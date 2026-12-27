---
layout: relation
title: 'compound:bv'
shortdef: 'bahuvrīhi compound prefix'
udver: '2'
---

Bahuvrīhi compounds are exocentric compounds indicating a possessive relationship.

Take *sadevamanusse loke* ("in the world with gods and men") as a prototypical example:

~~~ sdparse
sa-/ADP deva-/NOUN manusse/NOUN[Bahuvrihi=Yes] loke/NOUN \n with gods-and men in-world

compound:bv(manusse, sa-)
compound:dv(manusse, deva-)
nmod:bahuv(loke, manusse)
compound:bv(men, with)
compound:dv(men, gods-and)
nmod:bahuv(in-world, men)
~~~

Notice that the compound head here is a `NOUN` with an [nmod:bahuv]() relation to the noun it is describing.

A privative relationship is also bahuvrīhi, as in *nirāyattavuttī* ("independent"):

~~~ sdparse
nir-/ADP āyatta-/ADJ vuttī/NOUN[Bahuvrihi=Yes] \n without dependent livelihood

compound:bv(vuttī, nir-)
compound:kd(vuttī, āyatta-)
compound:bv(livelihood, without)
compound:kd(livelihood, dependent)
~~~

We **only** use the `compound:bv` relation in split (MWT) bahuvrīhi compounds on the prefixes ***sa-*** (with) and ***nir-***/*ni-*/*nip-*/etc. (without).
Other leading members, such as *bahu-* (many) or *vigata-* (gone), are not directly in a bahuvrīhi relationship with their head.

For example, take the sentence *Ariyasāvako āgataphalo* ("The noble disciple [has] the arrived fruit."):

~~~ sdparse
Ariya-/ADJ sāvako/NOUN āgata-/VERB phalo/NOUN[Bahuvrihi=Yes] \n noble disciple arrived fruit

compound:kd(sāvako, Ariya-)
nsubj(phalo, sāvako)
compound:kd(phalo, āgata-)

compound:kd(disciple, noble)
nsubj(fruit, disciple)
compound:kd(fruit, arrived)
~~~

In this sentence, the relationship between *āgata* and *phalo* is descriptive ([`compound:kd`](../dep/compound-kd.html)) just as the relationship between *ariya* and *sāvako* is.
*Āgataphalo* is bahuvrīhi because of its use, not its internal relation, so the prefix does not receive the `compound:bv` deprel.

As the above sentence shows, the `nmod:bahuv` deprel also cannot always mark a compound as bahuvrīhi.
This is why we always place [the `Bahuvrihi=Yes` feature](../feat/Bahuvrihi.html) on the head of the compound.
That feature alone is the canonical marker of whether a compound should be read as a bahuvrīhi.

**Note** that many terms in *sa-* and *nir-* are lexicalized as adjectives already and thus don't need to be analyzed as productive bahuvrīhi compounds at all.
Words like *sadevaka* ("inhabited by gods"), *nittaṇha* ("freed from craving"), etc. have their own headwords in the *Dictionary of Pāli* and can be given as `ADJ` lemmas directly.
Such words don't need the `Bahuvrihi=Yes` feature nor the `nmod:bahuv` deprel as they are no longer nouns at all (their etymology notwithstanding).


<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
