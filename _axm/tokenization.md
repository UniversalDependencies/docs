---
layout: base
title:  'Tokenization'
udver: '2'
---

# Tokenization

The basic tokenization principles adopted for the UD Middle Armenian treebank are generally consistent with those used for the Eastern and Western Armenian treebanks, with certain adaptations to account for the historical, orthographic, and morphosyntactic characteristics of Middle Armenian.

* In general, tokens are delimited by whitespace.
* Punctuation marks conventionally written adjacent to the preceding or following word are separated during tokenization.
* Orthographic words consisting of more than one syntactic word are represented as multi-word tokens and segmented according to the principles described below.

### Multi-word tokens

Words, containing internal punctuation (e.g. question, exclamation, emphasis and Middle Armenian abbreviation marks, contracted forms with an apostrophe), as in *ընդո՞ր = ընդոր + ՞* “where to? which way?”, *'ւ = ու/եւ*, *ա՟ծ = ած + ՟* are treated as multi-word tokens and segmented to individual syntactic words.

### Clitics and word segmentation

Middle Armenian has both proclitic and enclitic elements. Proclitics include certain prepositions, such as _զ-_/_z-_, _ց-_/_cʼ-_, and _յ-_/_y-_ (the variant of the preposition _ի_/_i_ occurring before vowel-initial words). Enclitics include the demonstrative and person-indexing articles _-ս_/_-s_, _-դ_/_-d_, and _-ն_/_-n_, which may also express possession.
Although both types of clitics are orthographically attached to their host words, they are treated differently in tokenization.

**Proclitic prepositions**

Orthographically attached prepositions are separated from their host words and treated as independent syntactic words. They are tagged as ADP and generally attached to their nominal heads via the case relation.

#### Examples:

* _բանայ զբերանն_/_banay zberann_ “opens his/her mouth” → _բանայ զ բերանն_/_banay z berann_
* _յաւուրս_/_yawowrs_ “in the days” → _յ աւուրս_/_y awowrs_

The original orthographic word is represented as a multi-word token.

**Enclitic articles**

The demonstrative, person-indexing, and possessive articles _-ս_/_-s_, _-դ_/_-d_, and _-ն_/_-n_ are generally not tokenized separately. They are retained as part of their host words, and their functions are represented by the corresponding morphological features.

The diglossic situation of the Middle Armenian period is reflected in the surviving written sources, in which Classical Armenian and Middle Armenian grammatical patterns coexist, sometimes within the same text.

An exception is made only for the article _-ն_/_-n_ in distinctly Classical Armenian usages, which are identified by the language code `xcl`. In such cases, the article is tokenized separately, tagged as [DET](), and attached to its nominal head via the `det` relation, in accordance with the annotation conventions of the Classical Armenian treebank. This approach ensures consistency across the two treebanks when annotating Classical Armenian grammatical patterns.

#### Example:

* _հանդէպ լերինն_/_handēp lerinn_ “opposite the mountain” → _հանդէպ լերին <b>ն</b>_/_handēp lerin <b>n</b>_

The orthographic word _լերինն_ is thus represented as a multi-word token consisting of two syntactic words.

### Verb forms, analytical grammatical forms, negation

In negative present-tense forms following the Classical Armenian morphological pattern, the negative particle _չ-_/_čʼ-_ is tokenized separately from the verb and assigned the lemma _ոչ_/_očʼ_.
In negative forms of the subjunctive mood, by contrast, _չ-_/_čʼ-_ is not tokenized separately, since the particle _ոչ_/_očʼ_ is not used to negate subjunctive forms. In these cases, _չ-_/_čʼ-_ is treated as a morphological marker of verbal negation rather than as an independent negative particle. The verb is accordingly annotated with `Polarity=Neg`.

# Sentence splitting

Each sentence contains only one root.
Splitting is usually performed after an end-of-sentence full stop or after a dot, ellipsis or colon when these punctuation marks separate unrelated subparts of a sentence. Items in a list may sometimes be rendered as separate sentences.
