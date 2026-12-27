---
layout: relation
title: 'nmod:bahuv'
shortdef: 'a nominal bahuvrīhi modifier'
udver: '2'
---

A bahuvrīhi is a nominal compound describing the referent as one who possesses it.

For example, *kata**puññaṃ** kumāraṃ* means "the prince [endowed with] **merit**":

~~~ sdparse
kata-/VERB puññaṃ/NOUN[Bahuvrihi=Yes] kumāraṃ/NOUN \n made merit prince

nmod:bahuv(kumāraṃ, puññaṃ)
compound:kd(puññaṃ, kata-)
nmod:bahuv(prince, merit)
compound:kd(merit, made)
~~~

Bahuvrīhi compounds can also be privative, describing something by what it doesn't have:

~~~ sdparse
nip-/ADP purisehi/NOUN[Bahuvrihi=Yes] tūriyehi/NOUN \n without men musicians

compound:bv(purisehi, nip-)
nmod:bahuv(tūriyehi, purisehi)
compound:bv(men, without)
nmod:bahuv(musicians, men)
~~~