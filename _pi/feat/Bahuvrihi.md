---
layout: feature
title: 'Bahuvrihi'
shortdef: 'bahuvrīhi'
udver: '2'
---

Bahuvrīhi compounds are nominal compounds that describe their referent by what they possess.
For example:

_Bhikkhu **appiccho** hoti_.  "A monk is [one with] **few wishes**."

### <a name="Yes">`Yes`</a>: this is a bahuvrīhi compound

Use `Compound=Yes` on the head of all bahuvrīhi compounds, including privatives:

_vīta**dosaṁ** cittaṁ_  "a mind free of **hate**"

We need this feature, in addition to the [`compound:bv`](../dep/compound-bv.html) and [`nmod:bahuv`](../dep/nmod-bahuv.html) relations because some sentences have bahuvrīhi compounds with neither relation.
Take, for example, the short sentence *Sāriputto khīṇāsavo* "Śāriputra has destroyed the effluents."

~~~ sdparse
Sāriputto/PROPN khīṇ-/VERB[VerbForm=Part] āsavo/NOUN[Bahuvrihi=Yes] \n Śāriputra destroyed effluents

nsubj(āsavo, Sāriputto)
compound:kd(āsavo, khīṇ-)
nsubj(effluents, Śāriputra)
compound:kd(effluents, destroyed)
~~~

Here, the bahuvrīhi compound is the `root` and its prefix ("khīṇ-") is in a descriptive ([`compound:kd`](../dep/compound-kd.html)) relation to its head.
As such, we cannot rely on our bahuvrīhi-specific deprels to mark them and use this `Bahuvrihi=Yes` feature as our canonical marking for all bahuvrīhis.
