---
layout: relation
title: 'fixed'
shortdef: 'fixed multi-word expression'
udver: '2'
---

The `fixed` relation serves to connect parts of a fixed multiword expression. The set of expressions that are handled
this way is fairly restricted, as described below. The leftmost word is a technical head and all the other words are
attached as its `fixed` dependents.

**Warning:** At present (UD 2.19), the Spanish treebanks contain many expressions that are annotated as fixed although
they do not meet the conditions outlined below. This will be corrected in the future.

A multiword expression should meet all of the following requirements to qualify as `fixed`:

* It behaves syntactically as one word.
* If it were one word, its part of speech would be one of [ADV](), [ADP](), [SCONJ](), [CCONJ]().
  Accordingly, the incoming relation to the whole expression is typically one of [advmod](), [case](), [mark](), [cc]().
  * The part of speech of the whole expression is annotated at its first word using the [ExtPos]() feature.
* Internal structure of the expression does not fit regular syntactic patterns of the language.

The part-of-speech constraint says that the `fixed` relation focuses on function words and adverbs. There are other
expressions that may appear fixed (such as compound numerals or names) but they should not be analyzed using this
relation.

The as-one-word constraint means that the expression is lexicalized and its elements, although still appearing as
tree nodes (words) in the annotation, cannot be syntactically modified or coordinated. It should not be possible to
insert other words between the words of the expression, even if these other words are attached outside the expression.

For example, one may want to consider _dentro de_ “inside” as a fixed multiword preposition (motivated by the
parallelism with languages like English, where the corresponding form is a single word) but it would be problematic
because of occasional coordination like _dentro o fuera de X_ “inside or outside X”. Similarly, _gracias a X_
“thanks to X” is lexicalized to some degree, yet it is not fully fixed, as we can insert emphasizing expressions in
it: _gracias, en particular, a X_.

~~~ sdparse
Hubo un desliz protocolario , ya/ADV que/SCONJ Arandes y Viñas pasaron la velada en una mesa sin más compañía . \n There.was a breach of.protocol , already that Arandes and Viñas spent the evening at a table without other company .
fixed(ya, que)
mark(pasaron, ya)
fixed(already, that)
mark(spent, already)
~~~

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:45 CET -->
