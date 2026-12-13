---
layout: feature
title: 'Clitic'
shortdef: 'clitic particle'
udver: '2'
---

Language-specific feature of Bodo. Bodo has a set of focus, emphasis and discourse particles that attach to the end of almost any word (nouns, pronouns, adverbs, adjectives, verbs), after its case and other suffixes. In this treebank they stay inside the word and are not split off as separate syntactic words. The `Clitic` feature records which particle is present. Its value is the particle in the standard Bodo romanisation, with the first letter capitalised. When a word carries more than one particle, the values are listed together in alphabetical order, for example `Clitic=Ba,Bw` for माब्लाबाबो "never".

Question particles (-ना, -दिया, -से, -थाय and others) attached to a word are not annotated with `Clitic` but with `Mood=Int`. The one exception is -मा, which is stacked on the separate question particle ना (नामा) and takes `Clitic=Ma` (see below).

### <a name="Ba">`Ba`</a>: -बा "if"

The conditional particle -बा, mainly on words that are not verbs (adverbs, pronouns, nouns). When -बा (-ब्ला) forms a conditional converb on a verb, it is annotated `Mood=Cnd|VerbForm=Conv` instead.

#### Examples

* _नों <b>माब्लाबा</b> केलेन्डारखौ नायबायना?_ "Have you <b>ever</b> seen the calendar?" (माब्ला "when" + -बा "if")
* _मा जागोन जों <b>माब्लाबाबो</b> मोनथिया।_ "We never know what might happen." (`Clitic=Ba,Bw`)

### <a name="Bang">`Bang`</a>: -बां (amount, extent)

#### Examples

* _प्रेमियाम राङा <b>बेसेबां</b>?_ "What is the premium amount?"
* _आं <b>जेसेबां</b> हायो एसेबां मावो, मेम।_ "I do <b>as much as</b> I can, ma'am."

### <a name="Bw">`Bw`</a>: -बो "also, even, all"

#### Examples

* _<b>गासिबो</b> मोजां आंनि फंबायनि अनगायै।_ "<b>Everything</b> is good here except my cousin brother."

### <a name="Hai">`Hai`</a>: -हाय (emphasis on location)

Emphasises a place: it attaches to locative words and place questions (बबे "where", बेव "here").

#### Examples

* _नों <b>बबेहाय</b> दं?_ "<b>Where</b> are you (exactly)?"
* _खुलुमबाय, आं <b>बेवहाय</b> पेन कार्ड इसु खालामनो फैदों।_ "Hello, I'm <b>here</b> to issue a PAN Card."

### <a name="Lo">`Lo`</a>: -लʼ "only, just"

#### Examples

* _बा <b>मिनिटसोलʼ</b> जादों।_ "It has <b>just</b> been 5 minutes."
* _... लोगोआव दंमोन <b>खालिबोलʼ</b> मासे फिसा सैमा_ "... accompanied <b>only</b> by a small dog"

### <a name="Ma">`Ma`</a>: -मा (on the question particle ना)

-मा attaches to the sentence-final question particle ना (PART), giving नामा, a yes/no question that can be a plain direct question or a softer, insistent one. The question itself is carried by ना, so -मा is annotated as a clitic, not as `Mood=Int`. It is distinct from the derivational augmentative -मा "big" (दैमा "big river"), which is part of the lemma and gets no feature.

#### Examples

* _बेयो केसलेस हस्पिटालाइजेसननि खाबु होयो <b>नामा</b>?_ "Does it offer cashless hospitalization facility?"

### <a name="Nw">`Nw`</a>: -नो (emphasis, "indeed")

#### Examples

* _गासिबो <b>गाहामैनो</b> दं ना?_ "Is everything okay at your end?"

### <a name="Sw">`Sw`</a>: -सो (emphasis, "just, really")

#### Examples

* _अʼ <b>बेबादिसो</b>?_ "Is that <b>so</b>?"
* _ट्रेनफोरा थेवब्लाबो <b>साबसिनबावसो</b>।_ "Trains are still better."

### <a name="To">`To`</a>: -थʼ (contrastive topic, "as for")

#### Examples

* _आंनि दानबान्थाजों आं आइफनबो बायनो हाया, <b>फेरारिखौथʼ</b> बावगार।_ "On my salary, I can't even afford an iPhone; <b>forget</b> a Ferrari."
* _<b>बेथʼ</b> मोनसे जोबोद मोजां सान्नाय।_ "That's really a good thought."

### <a name="Tw">`Tw`</a>: -थो (in questions, "then")

#### Examples

* _अब्ला <b>मानोथो</b> खामानियाव फैफिनाखै?_ "Why aren't you coming to work <b>then</b>?"
* _अब्ला <b>माथो</b>?_ "What is the case?"
