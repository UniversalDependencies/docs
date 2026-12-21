---
layout: feature
title: 'PronType'
shortdef: 'pronominal type'
udver: '2'
---

<table class="typeindex" border="1">
<tr>
  <td style="background-color:cornflowerblue;color:white"><strong>Values:</strong> </td>
  <td><a href="#Art">Art</a></td>
  <td><a href="#Dem">Dem</a></td>
  <td><a href="#Exc">Exc</a></td>
  <td><a href="#Ind">Ind</a></td>
  <td><a href="#Int">Int</a></td>
  <td><a href="#Neg">Neg</a></td>
  <td><a href="#Prs">Prs</a></td>
  <td><a href="#Rcp">Rcp</a></td>
  <td><a href="#Rel">Rel</a></td>
  <td><a href="#Tot">Tot</a></td>
</tr>
</table>

This feature typically applies to [pronouns](PRON),
[determiners](DET) and pronominal [adverbs](ADV).

### <a name="Prs">`Prs`</a>: personal or possessive pronoun and determiner

See also the [Poss]() feature that distinguishes personal pronouns from possessives. Note that `Prs` also includes reflexive personal/possessive pronouns (e.g. _իւր_/_iwr_, _իր_/_ir_, see also the [Reflex]() feature).

#### Examples

* _ես_/_es_ “I”, _դու_/_dow_ “you”, _ինք_/_ink’_ “he/she”, _մեք_/_mek’_ “we”, _դուք_/_dowk’_ “you” (pl.), _իրենք (իւրենք)_/_irenk’ (iwrenq)_ “they”
* _իմ_/_im_ “my”, _քո(յ)_/_kʼo(y)_ “your”, _իւր_/_iwr_ “his/her/its”, _մեր_/_mer_ “our”, _ձեր_/_jer_ “your”, _իրենց (իրանց, իւրեանց, իւրենց)_/_irenc’ (iranc’, iwreanc’,  iwrenc’)_ “their”
* _ինձ (ինձի, ինձիկ)_/_inj (inji, injik)_ “me”, _քեզ (քեզի, քեզիկ, քէ)_/_k’ez (k’ezi, k’ezik, k’ē)_ “you”, _իրեն_/_iren_ “him/her”, _մեզ (մեզի, մեզիկ)_/_mez (mezi, mezik)_ “us”, _ձեզ_/_jez_ “you”, _իրենց (իւրեանց, իւրենց)_/_irenc’ (iwreanc’, iwrenc’)_ “them”


### <a name="Int">`Int`</a>: interrogative pronoun, determiner or adverb

Note that interrogative determiners can be used as exclamatives with exclamation mark or stress (see below).

#### Examples:

* _ո՞վ, ո՞վք_/_ov, ovk’_ “who?”, _ո՞ւմ/owm_ “whose?”
* _ո՞ր, ո՞րք_/_or, ork’_ “which?”
* _զի՞նչ_/_zinč_ “what?”

### <a name="Rel">`Rel`</a>: relative pronoun or determiner or adverb

All pronouns, determiners, and pronominal adverbs that mark the beginning of a [relative clause](acl:relcl) have this feature. Note that this class overlaps with interrogatives. There are no pronouns that are only relative.

#### Examples:

* _ով, ովք_/_ov, ovk’_ “who”, _ում/owm_ “whose”
* _որ, որք_/_or, ork’_ “which”
* _զինչ_/_zinč_ “what”


### <a name="Rcp">`Rcp`</a>: reciprocal pronoun

#### Examples

* _իրար (իրաց, իրերաց)_/_irar (irac’, irerac’)_ “one another”,
* _միմեանց_/_mimeanc’_ “each other”,
* _մեկզմեկ (մէկը մէկու, մէկմէկու, մէկմէկի)_/_mekzmek (mēkë mēkow, mēkmēkow, mēkmēki)_ “each other”


### <a name="Exc">`Exc`</a>: exclamative determiner

Exclamative pronouns (determiners) express the speaker’s surprise or strong reaction with respect to the modified nominal. In Middle Armenian, exclamative determiners are recruited from the set of interrogative or demonstrative determiners.

#### Examples:

* _սատանին բանն այլ <b>ի՜նչ</b> է_/_satanin bann ayl <b>inč</b> ē_ “What else could the devil's work be!”

  
### <a name="Art">`Art`</a>: article

An article is a special type of determiner that bears the feature of [definiteness](Definite). Note that in Middle Armenian `Def` value is marked directly on nouns.

See also the related features [Number[psor]]() and [Person[psor]]().

#### Examples

* _մի_/_mi_ “a/an”


### <a name="Dem">`Dem`</a>: demonstrative pronoun, determiner or adverb

Note that Middle Armenian distinguishes proximal (near the speaker), medial (near the addressee), and distal (far from both) demonstratives. These distinctions are encoded using the feature [Deixis]().

#### Examples

* _սա_/_sa_ “this”, _դա_/_da_ “that (medial)”, _նա_/_na_ “that”,  _սոքա_/_sok’a_ “thеsе”, _դոքա_/_dok’a_ “thօse (medial)”, _նոքա (նաքա)_/_nok’a (nak’a)_ “those”
* _այս_/_ays_ “this”, _այդ_/_ayd_ “that (medial)”, _այն_/_ayn_ “that”, _այսոք (այսոնք)_/_aysok’ (aysonk’)_ “these”, _այդոք (այդոնք)_/_aydok’ (aydonk’)_ “those” (medial), _այնոք (այնոնք)_/_aynok’ (aynonk’)_ “those”
* _հանչաք_/_hančak’_ “this much, that much”
* _յայնժամ_/_yaynžam_ “at the time”
* _միւս_/_miws_ “(the) other”


### <a name="Emp">`Emp`</a>: emphatic pronoun or determiner

Emphatic pronouns (determiners) emphasize the nominal they depend on. In Middle Armenian, the same forms may also function as third-person personal, demonstrative, or possessive pronouns / determiners; their interpretation depends on context.

See also the [Number[psor]]() and [Person[psor]]() features for further details.

#### Examples

* _ինք_/_ink'_, _իրենք_/_irenk'_, _իր (իւր)_/_ir (iwr)_, _իրեն (իւրն)_/_iren (iwrn)_  “he (himself), they (themselves), his(him)/her”, as in _զի այս թագաւորին է՝ որ <b>ինքն</b> դատէ_/_zi ays tʼagaworin ē, or <b>inkʼn</b> datē_ “For this belongs to the King—that he judges (these cases) <b>himself</b>”.


### <a name="Tot">`Tot`</a>: total (collective) pronoun or determiner

#### Examples

* _ամէն_/_amēn_ “all”
* _ամեն մէկ_/_amen mēk_ “each, every”


### <a name="Neg">`Neg`</a>: negative pronoun or determiner

Negative pronominal words are distinguished from negating [particles](PART) and from words that inflect for polarity (verbs). Those words do not use `PronType=Neg`; they use `Polarity=Neg` instead. See [Polarity]() and [Connegative]() for further details.

#### Examples

* _ոչ ով_/_oč ov_ “nobody”
* _ոչինչ_/_očinč_ “nothing”
* _ոչ որ_/_oč or_ “no one”


### <a name="Ind">`Ind`</a>: indefinite pronoun, determiner or adverb

#### Examples

* _մարդ_/_mard_ “one/someone”
* _ոք_/_ok’_ “one/someone”
* _մէկ մի_/_mēk mi_ “one/any”
* _այլ_/_ayl_ “other”
* _մէկայլ_/_mēkayl_ “another”
* _միւս_/_miws_ “(the) other”
<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:00 CET -->
