---
layout: feature
title: 'Bahuvrihi'
shortdef: 'bahuvrīhi'
udver: '2'
---

Bahuvrīhi compounds are nominal compounds that describe their referent by what it possesses.
For example:

_Gihī pahūta**dhano** hoti_ — "The layman is [one of] abundant **wealth**."

Note that both _gihī_ and _pahūtadhano_ here are declined simply in the nominative case.
Normally this would mean that the layman _is_ wealth!
Here, it is saying he _has_ wealth.
We mark this shift in meaning by adding the feature `Bahuvrihi=Yes` to the head of the compound (in this case, *dhano*).

### <a name="Yes">`Yes`</a>: this is a bahuvrīhi compound

Use `Bahuvrihi=Yes` on the head of all bahuvrīhi compounds, including privatives.

We need this feature in addition to the [`compound:bv`](../dep/compound-bv.html) and [`nmod:bahuv`](../dep/nmod-bahuv.html) relations because some sentences have bahuvrīhi compounds with neither of those relations.

**Note** that lexicalized adjectives like *kāḷakaṇṇī* ("unfortunate"), *dummana* ("sad"), etc. should not be split as compounds at all and do not receive the `Bahuvrihi` feature despite their etymology.

#### Examples

* _vīta**dosaṃ** cittaṃ_ — "a mind free of **hate**"
* _Sāriputto khīṇ**āsavo**_ — "Śāriputra [has] destroyed **effluents**."

~~~ sdparse
Sāriputto/PROPN khīṇ-/VERB[VerbForm=Part] āsavo/NOUN[Bahuvrihi=Yes] \n Śāriputra destroyed effluents

nsubj(āsavo, Sāriputto)
compound:kd(āsavo, khīṇ-)
nsubj(effluents, Śāriputra)
compound:kd(effluents, destroyed)
~~~

In this sentence, the bahuvrīhi compound is the `root` and its first member (*khīṇ-*) is in a descriptive ([`compound:kd`](../dep/compound-kd.html)) relation to its head.
Since neither bahuvrīhi-specific deprel applies here, `Bahuvrihi=Yes` on *āsavo* is the only thing to mark this compound as a bahuvrīhi.

