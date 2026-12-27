---
layout: relation
title: 'nmod:bahuv'
shortdef: 'nominal bahuvrīhi modifier'
udver: '2'
---

The `nmod:bahuv` relation attaches the nominal head of an attributive compound (marked with [`Bahuvrihi=Yes`](../feat/Bahuvrihi.html)) to the noun it modifies.
Because the compound head remains a NOUN, we use `nmod:bahuv` rather than `amod` to capture the nuance of this possessive ("having X") relationship.

For example, *kata**puññaṃ** kumāraṃ* means "the prince [endowed with] accumulated **merit**":

~~~ sdparse
kata-/VERB puññaṃ/NOUN[Bahuvrihi=Yes] kumāraṃ/NOUN \n made merit prince

nmod:bahuv(kumāraṃ, puññaṃ)
compound:kd(puññaṃ, kata-)
nmod:bahuv(prince, merit)
compound:kd(merit, made)
~~~

Bahuvrīhi compounds can also be privative, describing something by what it doesn't have:

~~~ sdparse
nip-/ADP purisehi/NOUN[Bahuvrihi=Yes] tūriyehi/NOUN \n without men music

compound:bv(purisehi, nip-)
nmod:bahuv(tūriyehi, purisehi)
compound:bv(men, without)
nmod:bahuv(music, men)
~~~
