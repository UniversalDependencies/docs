---
layout: base
title:  'Pāli UD'
udver: '2'
---

# UD for Pāli <span class="flagspan"><img class="flag" src="../../flags/svg/BUDDHISM.svg" /></span>

Pāli is an Indo-Aryan language, widely studied as the scriptural and liturgical language of Theravāda Buddhism.

## Orthography

* While Pāli can traditionally be written with a variety of scripts, for UD we use [the IAST Romanization standard](https://en.wikipedia.org/wiki/International_Alphabet_of_Sanskrit_Transliteration).
* If your corpus or text is in another script or alternate Romanization, you can use a tool like [aksharamukha](https://aksharamukha.com/python) to automatically convert it to IAST.
* As different scripts use different, and sometimes no, punctuation, we further standardize our orthography by **removing all punctuation** from our texts.
* IAST is case insensitive. Here, we use lowercase, with the first letter of each sentence capitalized by convention.

## Sentence Segmentation

Prefer short, syntactically valid sentences over run-ons wherever grammatically possible.

While we strip out punctuation in our `# text` rows, we do recommend using the punctuation in your source to help with sentence segmentation.

In the Pāli Text Society and Mahāsaṅgīti editions, you should generally use both semicolons (`;`) and periods (`.`) as sentence boundaries, except in verse where semicolons often mark *pāda* boundaries.
These editions also frequently separate sentences with commas and sometimes even miss the mark entirely, so we cannot programmatically rely on published punctuation but segment each sentence by hand based on the syntax.

## Tokenization and Word Segmentation

* Words are generally delimited by spaces.
* Productive compounds are split and sandhi undone as is the custom in Sanskritic linguistics.
* Compounds receive multiword token (MWT) ranges (e.g. `10-12`) and should get the appropriate [compound]() relation subtype. Only proper Pāli compounds get MWTs. We treat attached particles (like "-ti" and "-pi") as sandhi and not as a MWT. Note that we don't use the `Compound=Yes` feature and rely on the MWT and `compound` deprel to mark compound words.
* Sandhi should be marked with a `SpaceAfter=No` in the earlier token's `MISC` and do not get a range id.
* Multitoken words (e.g. words with spaces inside them) are generally not used. Parts of a multitoken name (e.g. "Saccaka Nigaṇṭhāputta") should get the [flat:name]() dependency relation.
* The `FORM`s of compound words should preserve the surface form of the MWT, even though UD doesn't enforce it. We can rely on the `LEMMA` to demonstrate the normalized form, as non-final words in compounds don't inflect in Pāli.

## Morphology

### Part of Speech Tags

Participles are generally tagged as `VERB`s.

Sometimes in Pāli, a word derived from a participle has taken on a new meaning beyond its root verb.
Nouns like *buddha* ("the Buddha", from *bujjhati*, "knows"), *carita* ("behavior", from *carati*, "walks"), *khādanīya* ("non-staple food", from *khādati*, "chews"), etc or adjectives like *anāgata* ("future", from *āgacchati*, "comes"), etc should be tagged as `NOUN` or `ADJ` as appropriate and not as `VERB` despite the etymological connection.
The same goes for participles that have no attested finite form, such as *abbhussakkamāna* ("ascending") or *ajjhopanna* ("enthralled by"). These are marked `ADJ` because their verb is entirely theoretical.
Participles that have an underlying finite verb and are used in that same sense, however, are just `VERB`s, even if they are syntactically close to being used as adjectives or nouns.

When a form of *bhavati* or *atthi* is used in a copula, it should get the `AUX` UPOS. When they are used in the intransitive sense of "exists," they are `VERB`s.

Because Pāli is originally an oral language, we strip out symbols and punctuation, meaning we do not use the `SYM` or `PUNCT` tags.

#### Determiners

If a pronoun such as *imaṃ* is used as a determiner (i.e. it gets deprel `det` pointing to a substantive) then it should get the UPOS `DET` instead of `PRON`.
If it’s used as a pronoun in the sentence, then it should get the `PRON` UPOS and the appropriate deprel (such as `nsubj`).

#### Particles

The following particles get the `PART` `UPOS`:

* The quote-ending particle *ti*
  * `LEMMA`: *iti*
  * `DEPREL`: `mark` to the head of the quoted clause
  * The preceding token should usually get `SpaceAfter=No` (as appropriate)
* The negation particle *na* / *n'*
  * The lemma is *na*
  * Mark it as `Polarity=Neg` in `FEATS`
  * Give it the [advmod]() relation to the negated head.
* *api* / *pi*
  * The lemma is *api*
  * It should normally get the [discourse]() dependency relation when used rhetorically, but can get `advmod` if used conjunctively.
* *eva* and *kho*
  * Normally get the `discourse` dependency, except in `fixed` phrases
* *kira*
  * When used as "apparently" it should also get the `discourse` relation.
  * Note that "*kira*" is not a particle but a `VERB` if it is the imperative 2nd sg or the reflexive aorist 1st sg of *kirati*.

#### Numbers

~~~ sdparse
pañca-/NUM satā/NUM bhikkhū/NOUN \n five hundred monks

compound:dg(satā, pañca-)
nummod(bhikkhū, satā)
compound:dg(hundred, five)
nummod(monks, hundred)
~~~

- When used attributively, *sahassa* / *sata* are `NUM`s as you'd expect.
- However, *sahassa* / *sata* are considered `NOUN`s when the count noun either prefixes them (e.g. *jātisahassaṃ*, "a thousand births") or is a genitive complement (e.g. *accharānaṃ satāni*, "hundreds of nymphs").
- *aḍḍha-* is a `NOUN` in numerical compounds analyzed as bahuvrīhis with an ordinal head.

For an example combining the above, "1250 monks" in Pāli is typically worded as *aḍḍhateḷasāni bhikkhusatāni* (literally, "monk-hundreds with a half thirteenth").
This would be analyzed as two MWTs as follows:

~~~ sdparse
aḍḍha-/NOUN teḷasāni/NOUN[Bahuvrihi=Yes|NumType=Ord] bhikkhu-/NOUN satāni/NOUN[NumType=Card] \n half thirteenth monk hundreds

compound:kd(teḷasāni, aḍḍha-)
nmod:bahuv(satāni, teḷasāni)
compound:tp(satāni, bhikkhu-)
compound:kd(thirteenth, half)
nmod:bahuv(hundreds, thirteenth)
compound:tp(hundreds, monk)
~~~



### Lemmatization

We generally follow the lemmatization found in the Pāli Text Society's dictionaries: The *Pali-English Dictionary* and *A Dictionary of Pāli*.

#### Verb Lemmas

The `LEMMA` for all verb forms is the 3rd-person singular present indicative of the underlying verb.
For example, the past participle *gata* "gone" gets the `LEMMA` *gacchati*.

For participles without such a finite verbal form (such as *anujāto*, "taking after"), they should be labeled as adjectives and given the neutral, stem form (e.g. `anujāta`) as their lemma.

Converbs without a simplex form (such as *accādhāya* "having placed on top") get the converb as the lemma.
These are extremely rare, however. The vast majority of absolutives have simplex forms and should just get the finite lemma as above.

For passive and causative voiced finite verbs, we give the passive and causative lemma and do not collapse the lemmas down to the simplex.
For example, for the passive verb *nirujjhanti*, the lemma should be `nirujjhati` and for the causative verb *desemi*, the causative lemma `deseti` should be given.
Similarly, for a double causative verb like *yojāpetvā*, the lemma should be `yojāpeti`.
Note that causative participles also get the causative lamma, but passive participles get the active verb as their lemma.
For example, *kāritā* ("built") gets the lemma `kāreti` ("cause-to-do"), while *karaṇīyo* ("should be done") would get simply `karoti` ("to do").


Forms of the verb *hoti* (*honti*, *ahosi*, etc) always get the lemma `bhavati`.
Forms of the verb *atthi* (*amhi*, *atthu*, *santi*, etc), get the lemma `atthi`.

#### Noun and Determiner Lemmas

Lemmas are always lowercase, even for proper nouns.

Substantives and adjectives should get the stem form as their lemma. For example, *bhikkhave* gets the lemma `bhikkhu`, *rasso* the lemma `rassa`, *rāja* the lemma `rājan`, *itthiyā* `itthī`, *bhaginī* `bhagin`, *bhagavato* `bhagavant`, *ceto* `cetas`, *agārisu* `agārin`, etc.

For personal pronouns, collapse the cases down to the nominative. For example, *amhākaṃ* gets *mayaṃ* and *te* gets *tvaṃ*. Keep first and second, singular and plural separate.

For demonstrative pronouns, collapse the cases, gender, and number to the nominative, singular, neuter form:

* Use `tad` for all *ta-* forms: *sā*, *sa*, *taṃ*, *tena*, etc.
* Use `etad` for all *eta-* forms: *eso*, *etassa*, *esā*, etc.
* Use `yad` for all *ya-* forms: *yo*, *yā*, *yaṃ*, *yamhi*, etc.
* Use `idaṃ` for its various forms: *ayaṃ*, *imaṃ*, *imāni*, *imehi*, *anena*, etc.
* Use `aduṃ` for its various forms: *amuṃ*, *amunā*, *asu*, etc.

Similarly, use `kiñci` for forms of the indefinite pronoun: *koci*, *kāci*, *kenaci*, *kesuci*, etc.
Use `kiṃ` for all forms of the interrogative pronoun: *kissa*, *ko*, *kāyo*, etc.

For other pronouns and `DET`s with more straightforward stems, simply use the stem form as normal.  For example, *aññena* ("with another") simply gets `añña` and *sabbāhi* ("by all") gets `sabba`, etc.

### Features

Some forms in Pāli are ambiguous. For example, a feminine noun of the `-ā` class with a `-āya` suffix might be Singular Instrumental, Ablative, Genitive, Dative, or Locative! When `Case` can be inferred from context, feel free to mark only the semantically correct case.  If multiple parses are reasonable in a given context, list the plausible values in alphabetical order, separated by commas (e.g. if you have an *-āya* noun, and all but instrumental are reasonable parses, mark it `Case=Abl,Dat,Gen,Loc|Gender=Fem|Number=Sing`, though such cases should be exceedingly rare).

Non-final members of compounds don't get any features apart from numbers (e.g. *ekanavuti*, "ninety one") which get `NumType`, pronouns (e.g. *aññamaññaṃ*, "one-another") which need a `PronType` (and `Person` for e.g. *mamaṅkārā*="my-making"), negative prefixes which get `Polarity=Neg`, and participles, which keep their verbal features (`Tense`, `VerbForm`, and `Voice`).
Declined, non-final compound members like *manasi* ("in mind") in *manasikāra* (lit. "making-in-mind", "observing") indicate that this is lexicalized (etymological) and not a true compound and thus shouldn't get a multiword token at all.

#### Nouns

Nouns in Pāli have `Case`, `Gender`, and `Number`.

We use `Case=Dat` for the "possessive dative" construction: _**Tassa** tayo puttā atthi_, "**For him** there are three sons." = "He has three sons." or _Na **me** ācariyo atthi_, "There is no teacher **for me**." = "I have no teacher."

The heads of bahuvrīhi compounds receive the custom [`Bahuvrihi=Yes`](./feat/Bahuvrihi.html) feature.

#### Verbs

See [the Voice page](feat/Voice.html) for details on how to annotate Voice features of Pāli verbs.

##### Finite Verbs

Finite verbs have the `VerbForm=Fin` along with `Mood`, `Person`, `Number`, and [`Voice`](feat/Voice.html#fins).

Indicative verbs also get `Tense`.

##### Absolutives

Absolutives (sometimes called "gerunds") formed in Pāli with *-tvā* / *-ya* get the `VerbForm=Conv` feature and are attached to the main verb via `advcl`.

##### Infinitives

Infinitives in Pāli end in *-tuṃ*. They are noted with `VerbForm=Inf` and are typically `xcomp`.

##### Participles

Participles in Pāli are `VERB`s with the following `FEATS`: 
* `VerbForm=Part`
* Full nominal agreement features (`Case`, `Gender`, `Number`)
* [`Voice`](feat/Voice.html#parts) and `Tense`


##### Injunctives

In Pāli, the injunctive (prohibitive) mood is formed with "*mā*" + the verb in aorist form (with or without augment). Here, we annotate the verb as simply aorist (`Mood=Ind|Tense=Past`) and we mark the injunctive by adding to the *mā* particle `Mood=Imp|Polarity=Neg`.
We do not use the Sanskrit jussive (`Mood=Jus`).

## Syntax

Since all the participles have `VERB` as their `UPOS`, they cannot be used as `amod`. They are either `acl` if they modify a noun or `advcl` if they modify a verb or a clause. 

Relative clauses with *ya-* take `acl:relcl`.

We use five subtypes of the `obl` relation:
* [obl:agent]()
* [obl:goal]()
* [obl:lmod]()
* [obl:manner]()
* [obl:tmod]()

And one of `nmod`:
* [nmod:bahuv]()

We do not (at the moment) use enhanced dependency graphs, so DEPS should always be `_`.

We have a number of unique deprels for our compound subtypes.
See the [compound]() doc pages for details on those.

Pāli conjunctions `vā` ("or") and `ca` ("and") are `cc` (coordinating conjunctions) pointing to the previous entry in the list if that previous entry is in the same sentence.
If the sentence as a whole is being coordinated with another sentence, the conjunction should just point to the root.

When a name is followed by their job (title, etc), the name is the main noun and the occupation (etc) is an `appos`.  For example, in the genitive clause “*vipassissa bodhisattassa*”  *bodhisattassa* is an `appos` pointing back to `vipassissa` which acts as the main noun.
Note that this is different from Pāli compounds, where the last token of the compound is its head.


## Treebanks

There is one Pāli UD treebank:

  * [Pali-PaliCanon](https://github.com/UniversalDependencies/UD_Pali-PaliCanon)
