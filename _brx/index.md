---
layout: base
title:  'Bodo UD'
udver: '2'
---

# UD for Bodo <span class="flagspan"><img class="flag" src="../../flags/svg/IN.svg" /></span>

Bodo (also Boro; ISO 639-3 `brx`) is a Sino-Tibetan language of the Bodo-Garo group, spoken mainly in Assam, India, and one of the 22 scheduled languages of India. It is written in Devanagari. Bodo is agglutinative and verb-final (SOV). Case, number, tense, aspect, mood, negation and discourse particles are all expressed by affixes, which can stack.

## Tokenization and Word Segmentation

* Words are delimited by whitespace and punctuation. The text is never changed: a spelling or spacing that differs from the standard is kept as written.
* Suffixes stay inside the word, including the focus, emphasis and question particles (-बो, -नो, -सो, -मा, -हाय, -ना and others). They are not split off as separate syntactic words. Their meaning goes into features (see [Clitic](feat/Clitic.html) and `Mood=Int`).
* The only multiword tokens are the complementiser दि "that" when it is written joined to the word before it. The token is split into the host word and दि (SCONJ, `mark`).
* Hyphenated and slashed tokens (गाव-गाव, बार/गोब्राब) stay one word.
* When a particle that is normally a suffix is written as a separate word (for example emphatic नो after an imperative, or plural फोरा after a bracket), the text's two tokens are kept, and the detached part is tagged PART.
* There are no words with spaces.

## Morphology

### Lemmas

* The lemma is the bare dictionary form of the same word class. Most lemmas are spelled as the main entry of the Bodo lexicon, but some keep a variant spelling used in the text.
* Inflectional suffixes go into features: नायबायना "did (you) see?" → lemma नाय "see", `Mood=Int|Tense=Past|VerbForm=Fin`.
* A suffix that changes the word class makes a new lemma. For example, adverbs in -ऐ (मोजाङै "well") and adjectives in -थावना are their own lemmas.
* Serial-verb (V2) and modal derivational suffixes (-फै, -हर, -लां, -जेन, -थार, -सार and others) are taken off the lemma. They get no feature, with three exceptions: -बाव and -फिन "again" give `Aspect=Iter`, productive causative -हो gives `Voice=Cau`, and verbal -थाव "might" gives `Mood=Pot`. The suffix -स्लाय, which makes a new verb (थिसनस्लाय "replace"), stays in the lemma. Verbs where another such suffix is lexicalised with its own meaning (खुंजेन "begin", जागायजेन "inaugurate", फैफिन "come back") keep it in the lemma.
* Misspelled words keep their form, take the intended word as lemma, and get `Typo=Yes`.

### Tags

* All 17 UPOS tags are available. SYM is rare. X is used for URLs and similar strings.
* **NOUN / PROPN:** common nouns and names. Acronyms are NOUN or PROPN with `Abbr=Yes`. Foreign-language titles (for example Hindi film titles) are PROPN with `Foreign=Yes`.
* **PRON vs DET:** a demonstrative, quantifier or question word before a noun is DET, with `det` (माबा प्लेन "any plans?", गासै भारत "all of India"). The same word standing on its own is PRON (बेयो "this one").
* **NUM:** cardinal numbers, including the fused classifier + numeral words such as सानथाम "three days" (lemma = the whole word). Ordinals (स्निथि "seventh", 4थि) are ADJ with `NumType=Ord`. A classifier written apart from the numeral is NOUN with `clf`.
* **ADP:** postpositions written as separate words (महरै "in the form of", बायदि "like", अनगायै "except", लोगो "with"). Case suffixes are not separate words.
* **AUX:** Bodo has no copula. Equational clauses have no verb. AUX is used only for these auxiliaries:
  * था in V-बाय था "keep on V-ing"
  * दं in V-गासिनो दं "is V-ing" and converb + दं "be in a state of V-ing"
  * जा in the periphrastic passive V-नाय जा (`aux:pass`) and in epistemic जानांगौ "must (have)"
  * खा in खालाम खाबाय "have done"
* **ADJ:** adjectives. Adjectives that take verbal tense suffixes (गोजोनबाय "became peaceful") are VERB.
* **VERB:** lexical verbs, including the existential/locational verb दं "be present, exist, have" and its suppletive negative गैया "not exist". दं is a defective stative verb: it takes tense (दंमोन past, दंगोन future, दंफायो present), the conditional converb (दङब्ला) and question and clitic suffixes, but no negative (गैया is used instead) and no imperative. Unlike other verbs, its bare form is present indicative (`Tense=Pres|VerbForm=Fin`), not imperative.
* **ADV:** adverbs, including the derived -ऐ adverbs.
* **PART:** discourse and confirmation particles (होमब्ला "right?", दा), the negative imperative दा when written separately, approximative सो, and detached suffixes (see Tokenization).
* **SCONJ:** दि "that", मानोना "because", जेब्ला "when", जेरै "as" when it introduces a clause.
* **CCONJ:** आरो "and", नाथाय "but", ना "or".
* **INTJ:** greetings and interjections (खुलुमबाय, ओइ "hi", हा हा).
* **Verbal nouns and participles:** verbs in -नाय stay VERB. With a case suffix, or as a predicate, they are `VerbForm=Vnoun`. Before a noun they are `VerbForm=Part`. Only -नाय words that have their own entry as nouns in the lexicon (साननाय, गाखोनाय) are tagged NOUN.

### Features

Bare nouns get no Case and no Number: only an overt suffix produces a feature. Pronouns always carry Person, Number and Case.

**Nominal features**

| Suffix | Feature |
|---|---|
| -आ | `Case=Nom` |
| -खौ | `Case=Acc` |
| -नि | `Case=Gen` |
| -नो | `Case=Dat` |
| -आव, -नाव | `Case=Loc` |
| -निफ्राय | `Case=Abl` "from"; `Case=Cmp` when it marks the standard of comparison |
| -निख्रुइ | `Case=Cmp` "than" |
| -हा | `Case=All` "towards"; `Case=Com` on pronouns (आंहा "with me, I have") |
| -थिं, -निथिं | `Case=Lat` |
| -जों | `Case=Ins` |
| -सिम, -हालागै | `Case=Ter` "up to" |
| -नायलाय, -नायखाय | `Case=Cau` "because of" (on verbal nouns) |
| -फ्रोम | `Case=Dis` "each" |
| -फोर | `Number=Plur` |

When case suffixes stack, only the outermost one (the one that sets the word's function) is annotated.

Pronouns also use `Person` (1, 2, 3), `Number`, `PronType` (Prs, Dem, Int, Ind, Tot, Rel, Emp), `Reflex=Yes` (गाव "self") and `Polite=Elev` (honorific -थां forms).

**Verbal features**

| Suffix | Feature |
|---|---|
| -ो | `Tense=Pres` |
| -बाय | `Tense=Past` |
| -गोन | `Tense=Fut` |
| -बायमोन | `Tense=Pqp` |
| -ोमोन | `Aspect=Hab\|Tense=Past` |
| -दों | `Aspect=Prog` |
| -सै | `Aspect=Prosp` |
| -बाव, -फिन "again" | `Aspect=Iter` |
| -आ | `Polarity=Neg` (also -आखै `Tense=Past`, -आसै `Aspect=Prog`) |
| दा- | `Mood=Imp\|Polarity=Neg` |
| bare stem | `Mood=Imp` |
| -दʼ, -दो | `Mood=Imp\|Polite=Form` |
| -लाय (imperative) | `Mood=Imp\|Urge=Yes` (see [Urge](feat/Urge.html)) |
| -नि, -नोसै "let's" | `Mood=Jus` |
| -गौ | `Mood=Cnd` |
| -थाव "might" | `Mood=Pot` |
| -नां | `Mood=Nec` |
| -थों | `Mood=Opt` |
| question particles (-ना, -दिया, -से, -थाय, …) | `Mood=Int` |
| -ला, -लिया "no longer" | `Cess=Yes` (see [Cess](feat/Cess.html)) |
| -जा | `Voice=Pass` |
| -हो (productive) | `Voice=Cau` |
| -लाय (reciprocal) | `Voice=Rcp` |
| -नो | `VerbForm=Inf` |
| -नानै, -ना | `VerbForm=Conv` |
| -बा, -ब्ला "if" | `VerbForm=Conv\|Mood=Cnd` |
| -नाय | `VerbForm=Vnoun` or `VerbForm=Part` |
| -यै | `VerbForm=Part\|Polarity=Neg` |

Finite verbs get `VerbForm=Fin`. Moods can combine (`Mood=Cnd,Nec` for -नांगौ, `Mood=Cnd,Pot` for -थावगौ).

**Other features**

* [Clitic](feat/Clitic.html): focus and emphasis particles attached to any word, valued by the particle's roman form (`Clitic=Bw` for -बो "also, even", `Clitic=Nw` for emphatic -नो, `Clitic=Sw` for -सो, and so on).
* Nominal predicates take the verbal suffixes they carry, for example -मोन `Tense=Past` on a noun predicate.
* `Degree=Cmp` (-सिन), `NumType=Ord`, `Foreign=Yes`, `Abbr=Yes`, `Typo=Yes`.

## Syntax

### Core arguments

* Word order is SOV. Arguments can drop, and order can vary for topic and focus.
* The subject is unmarked or nominative -आ, and attaches as `nsubj`. A verbal-noun subject with clausal dependents of its own is `csubj`.
* The direct object is unmarked or accusative -खौ, and attaches as `obj`. With two -खौ objects on one verb, the recipient or person is `iobj` and the theme is `obj`.
* Dative, locative and other case-marked nominals, and nouns with a postposition, are `obl`. Dative pronouns (नोंनो "to you") are `obl` too.
* In a passive (suffix -जा, or V-नाय + जा with `aux:pass`), a nominative-marked patient is `nsubj:pass` (or `csubj:pass`), while an unmarked or -खौ patient stays `obj`.

### Nonverbal clauses

* Equational clauses have no copula: बे आंनि बिजाब "this is my book" has root बिजाब, बे `nsubj`, आंनि `nmod`.
* Existence, location and possession use the verb दं "be present, have" as the full predicate and root (आंहा बिजाब दं "I have a book"). Its negative is the verb गैया "not exist". जा "become" is a full predicate too. The negative identity predicate नङा "is not" (lemma नं) is VERB.

### Other constructions

* **Light verbs:** a noun plus a light verb (mainly खालाम "do", and also हो "give" and a few others) is annotated with the noun as `compound:lvc` on the verb (आराम खालाम "rest", पेमेन्ट खालाम "pay"). If the noun has its own determiner, numeral or -खौ, it is `obj` instead.
* **Complement clauses:** "think / know / hope that …": the complement verb is `ccomp`, and दि "that" is `mark`. A quote is the `ccomp` of होनना "saying", which is `advcl` on the main verb.
* **Infinitives** in -नो are `xcomp` of the governing verb (सालायनो हागोन "will be able to drive"). With थाखाय "in order to" they are `advcl`.
* **Converbs** (-नानै, -ब्ला) are `advcl`.
* **Clause linking:** clauses joined by a comma or placed side by side are `parataxis`. Clauses joined by आरो "and" or नाथाय "but" are `conj` with `cc`.
* **Reduplication** (जुदा जुदा "different", गेजेर गेजेर "in between"): the second copy is `compound:redup` on the first.
* **Names:** the first word heads, and the rest are `flat`.
* **Vocatives** are `vocative`. A left-dislocated topic resumed by a pronoun is `dislocated`.

### Relations used

`nsubj`, `nsubj:pass`, `csubj`, `csubj:pass`, `obj`, `iobj`, `obl`, `ccomp`, `xcomp`, `advcl`, `advmod`, `aux`, `aux:pass`, `mark`, `nmod`, `amod`, `acl`, `acl:relcl`, `det`, `nummod`, `clf`, `case`, `appos`, `conj`, `cc`, `parataxis`, `discourse`, `vocative`, `dislocated`, `orphan`, `compound`, `compound:lvc`, `compound:redup`, `flat`, `fixed`, `punct`, `root`.

## Treebanks

There is 1 Bodo UD treebank:

  * [Bodo-BDT](../treebanks/brx_bdt/index.html)
