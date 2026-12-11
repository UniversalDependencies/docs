---
layout: feature
title: 'Voice'
shortdef: 'voice'
udver: '2'
---

<table class="typeindex" border="1">
<tr>
  <td style="background-color:cornflowerblue;color:white"><strong>Values:</strong> </td>
  <td><a href="#Act">Act</a></td>
  <td><a href="#Cau">Cau</a></td>
  <td><a href="#CauCau">CauCau</a></td>
  <td><a href="#Mid">Mid</a></td>
  <td><a href="#Pass">Pass</a></td>
</tr>
</table>

What Western grammarians call `Voice` combines three different features of Pāli verbs: causativity (*kārita*), passivity (*kamma-vācaka*), and reflexivity (*attanopada*).

Because `Voice` conflates three independent features of Pāli verbs, `Voice` values can stack up to three deep.
For example, in this sentence about an elephant in MN 125:

_So āneñjaṃ kāraṇaṃ <b>kāriyamāno</b> [...] na soṇḍaṃ copeti._  
> <b>Being made to do</b> the imperturbable task [...] he does not cause his trunk to stir.

This participle, _kāriyamāno_, receives `Voice=Cau,Mid,Pass` for having causative and passive suffixes as well as a middle conjugation.
Note that the finite verb at the end of this sentence, *copeti* "causes to stir," would receive simply `Voice=Cau` for its causative suffix, as explained below.

Causativity and passivity are expressed via suffixes on the verbal stem added before the verb's conjugational endings.
Reflexivity, here called "the middle voice," is expressed through an alternate set of conjugational endings on finite verbs and participles.

"Active voice" in English writing about Pāli grammar is ambiguous. It can refer to either:

- a verb whose stem lacks a passive marker—what Pāli grammarians call *kattu-vācaka* ("agent-describing"), as opposed to passive *kamma-vācaka* ("object-describing") verbs; or
- the standard, non-medial conjugations—*parassapada* ("a word for another"), as opposed to the *attanopada* ("a word for oneself") middle endings.

As such, we only use "active" here to mean a finite verb or participle that is both *kattu-vācaka* (non-passive) and *parassapada* (non-medial).

Infinitives and absolutives in Pāli have only the stem and no conjugation, so they cannot be active or middle voiced, but they can be causative and/or passive (or neither).

## Voice Values

### <a name="Cau">`Cau`</a>: causative voice

The causative voice is used to mean that the subject of the sentence _caused_ someone else to do the action.

In Pāli, causatives are formed by adding the causative suffixes (*-e-*, *-aya-*, *-āpe-*, or *-āpaya-*) after the verbal root.
Because it is added to the verbal root, all `VerbForm` values in Pāli can get the causative voice added to their other `Voice` features (if any).

#### Examples

- _Sapathañca maṃ <b>kāresi</b>_
  - She <b>made</b> me <b>swear</b> an oath.
- _Te Vipassī Bhagavā dhammiyā kathāya <b>sandassesi</b>_
  - The Blessed One Vipassī <b>caused</b> them <b>to see accordingly</b> by speaking about the Dhamma.

### <a name="CauCau">`CauCau`</a>: double causative voice

Pāli exhibits a distinct double causative voice where some causative verbs have come to mean actions that you can then have someone else do.

It is constructed by attaching a second causative suffix (typically *-āpe-*) to a verb base that is already in a causative form (typically with *-e-*). It denotes an action where a first party causes a second party to get a third party to do something.

Every verb in Pāli either gets `Cau`, `CauCau`, or neither (positively indicating that it is non-causative).

#### Examples

- _<b>ropāpeti</b>_ : has [someone] plant [a plant]
  - From _√ruh_ “to grow” → causative _ropeti_ “causes to grow / plants” → double causative _ropāpeti_ = “gets someone to plant”.
- _Rājaputto ca purohitaputto ca yānāni <b>yojāpetvā</b> yānehi niyyiṃsu_
  - The prince and the high priest's son, <b>having had</b> the carriages <b>yoked</b>, set out by carriage.
  - *yuñjati* "joins" → *yojeti* "causes to join = harnesses" → *yojāpeti* "causes [others] to harness"

### <a name="Pass">`Pass`</a>: passive voice

The passive voice in Pāli typically indicates that the subject of the verb is affected by the action. These are called *kamma-vācaka* ("object-describing") passives, in contrast to non-passive *kattu-vācaka* ("agent-describing") forms.
With intransitive (*akammaka*) verbs and occasionally with transitives, however, the passive merely "describes [the subject's] state of being" (*bhāva-vācaka*).

In Pāli, the passive is generally formed by adding the suffix *-ya-*, *-iya-*, or *-īya-* to the verbal stem.
The agent of the action (if present) is typically put in the Instrumental case.

All verbs in Pāli get `Voice=Pass` if their stem contains the passive suffix or if they are passive participles. The absence of this feature on a verb indicates that it is not passive.

#### Examples

- _Cittaṃ <b>vimucci</b>_
  - The mind <b>was freed</b>.
- _Odano <b>paccati</b>_
  - The rice <b>is cooking</b>.

Note in both these examples how the passive *-cy-* becomes double *-cc-* through assimilation.

### <a name="Mid">`Mid`</a>: middle voice

Often having *-māna-* in participles or ending in *-e* in present finite verbs, the middle voice in Pāli has its own set of verbal suffixes, too complicated to fully enumerate here.

The middle voice, traditionally called *attanopada* ("a word for oneself"), prototypically signified an action performed autobenefactively—for the subject's own benefit.
This distinction is frequently neutralized in Pāli, however, where the middle voice is somewhat rare and lexicalized.

#### Examples

- _Pecca so <b>labhate</b> sukhaṃ_
  - After death, he <b>obtains [for himself]</b> happiness.
- _Ekāsanabhojanaṃ tumhepi <b>bhuñjamānā</b> appābādhataṃ sañjānissatha_
  - <b>Enjoying for yourselves</b> [= consuming] food in a single sitting, you too will find health.

### <a name="Act">`Act`</a>: active voice

In Pāli, *parassapada* ("a word for another") verbs have their own set of conjugations distinct from the middle voice.

Finite verbs and participles not tagged with any other `Voice` receive `Act` to ensure that all finite verbs and participles have some `Voice` value.

#### Examples

- _Dāso odanaṃ <b>pacati</b>_
  - The servant <b>cooks</b> the rice.
- _Tassa etad <b>ahosi</b>_
  - This <b>occurred</b> to him.
- _<b>Gacchanto</b> vā gacchāmīti pajānāti_
  - When <b>going</b>, one understands “I am going.”


## Notes on Specific VerbForms

To illustrate the above rules, here are some tables showing the appropriate `Voice` values to use for different forms of the verb *√kar* ("to do").
In the tables below, non-passive and passive stems are labeled ***Kattu*** (*kattu-vācaka*) and ***Kamma*** (*kamma-vācaka*), respectively.

Purely theoretical forms of *√kar* not attested in the Pāli Canon but included here for illustrative purposes are marked with a superscript dagger <sup>†</sup>.

### <span id="fins">Finite Verbs</span>

Finite verbs (`VerbForm=Fin`) can combine all three `Voice` axes. Because `Act` is only assigned when no other `Voice` is present, *parassapada* endings are left unmarked whenever `Cau`, `CauCau`, or `Pass` are tagged.

Example paradigm using *√kar* ("to do", 3rd sg. present):

| Derivation | Passivity | *Parassapada*, *-ti* | *Attanopada*, *-te* |
| :--- | :--- | :--- | :--- |
| **Simplex** | ***Kattu*** | *karoti* (`Voice=Act`) | *kurute* (`Voice=Mid`) |
| **Simplex** | ***Kamma*** | *karīyati* (`Voice=Pass`) | *karīyate* (`Voice=Mid,Pass`) |
| **Causative** | ***Kattu*** | *kāreti* (`Voice=Cau`) | *kārayate* (`Voice=Cau,Mid`) |
| **Causative** | ***Kamma*** | *kārīyati*<sup>†</sup> (`Voice=Cau,Pass`) | *kārīyate*<sup>†</sup> (`Voice=Cau,Mid,Pass`) |
| **Double Causative** | ***Kattu*** | *kārāpeti* (`Voice=CauCau`) | *kārāpayate*<sup>†</sup> (`Voice=CauCau,Mid`) |
| **Double Causative** | ***Kamma*** | *kārāpīyati*<sup>†</sup> (`Voice=CauCau,Pass`) | *kārāpīyate*<sup>†</sup> (`Voice=CauCau,Mid,Pass`) |

### <span id="parts">Participles</span>

#### Present Participles

Present participles (`Tense=Pres|VerbForm=Part`) mark middle with *-māna* (vs *-nta*). Passive stems almost always take *-māna* (`Voice=Mid,Pass`), though rare simplex passive *-nta* participles carrying `Pass` without `Mid`, such as *dhariyanta* "being held", do occur. Causative passive *-nta* participles do not exist, however.

| Derivation | Passivity | *Parassapada*, *-nta* | *Attanopada*, *-māna* |
| :--- | :--- | :--- | :--- |
| **Simplex** | ***Kattu*** | *karonto* (`Voice=Act`) | *kurumāno* (`Voice=Mid`) |
| **Simplex** | ***Kamma*** | *karīyanto*<sup>†</sup> (`Voice=Pass`) | *karīyamāno* (`Voice=Mid,Pass`) |
| **Causative** | ***Kattu*** | *kārento* (`Voice=Cau`) | *kārayamāno* (`Voice=Cau,Mid`) |
| **Causative** | ***Kamma*** | *N/A* | *kāriyamāno* (`Voice=Cau,Mid,Pass`) |
| **Double Causative** | ***Kattu*** | *kārāpento* (`Voice=CauCau`) | *kārāpayamāno*<sup>†</sup> (`Voice=CauCau,Mid`) |
| **Double Causative** | ***Kamma*** | *N/A* | *kārāpiyamāno* (`Voice=CauCau,Mid,Pass`) |

#### Past and Future Participles

We follow the Indological tradition of calling verbal adjectives in *-ta* / *-na* "past passive participles" (ppp) and calling gerundives "future passive participles" (fpp).
All such passive participles (*nisinna* "sat", *ṭhita* "stood", *gata* "gone", etc.) receive `Voice=Pass` regardless of their semantics.

Adjectives in *-tāvī* / *-tavant* such as *vusitavā* ("has lived") or *bhuttāvī* ("has eaten") are the "past active participles," as they are "active" in both senses of the word, being both non-passive and non-medial.

| Form | Simplex | Causative | Double Causative |
| :--- | :--- | :--- | :--- |
| **Past Passive Participle (*-ta* / *-na*)** | *kata* (`Voice=Pass`) | *kārita* (`Voice=Cau,Pass`) | *kārāpita* (`Voice=CauCau,Pass`) |
| **Past Active Participle (*-tavant* / *-tāvī*)** | *katāvī* (`Voice=Act`) | *kāritavant*<sup>†</sup> (`Voice=Cau`) | *kārāpitavant*<sup>†</sup> (`Voice=CauCau`) |
| **Future Passive Participle (*-tabba* / *-anīya*)** | *kātabba* (`Voice=Pass`) | *kāretabba* (`Voice=Cau,Pass`) | *kārāpetabba* (`Voice=CauCau,Pass`) |

### <span id="nonfins">Infinitives and Absolutives</span>

Infinitives (`VerbForm=Inf`) and absolutives (`VerbForm=Conv`) never take `Act` or `Mid`. When a form has neither a causative nor a passive stem, the `Voice` feature is omitted (`_`).

Passive infinitives and absolutives do occur in Pāli—mostly on verbs with assimilated *-ya-* passive stems, e.g., *vimuccituṃ* ("to be freed"), *ḍayhituṃ* ("to be burned"), *paccitvā* ("having been cooked"), *aṭṭīyitvā* ("having been troubled")—though none are attested for *√kar*. Note that non-passive infinitives like *kātuṃ* are frequently used with passive sense (e.g., *na sakkā kātuṃ* "cannot be done"), but remain untagged (`_`) since they lack passive morphology.

| Form | Passivity | Simplex | Causative | Double Causative |
| :--- | :--- | :--- | :--- | :--- |
| **Infinitive** | ***Kattu*** | *kātuṃ* (`_`) | *kāretuṃ* (`Voice=Cau`) | *kārāpetuṃ* (`Voice=CauCau`) |
| **Infinitive** | ***Kamma*** | *karīyituṃ*<sup>†</sup> (`Voice=Pass`) | *kārīyituṃ*<sup>†</sup> (`Voice=Cau,Pass`) | *kārāpīyituṃ*<sup>†</sup> (`Voice=CauCau,Pass`) |
| **Absolutive** | ***Kattu*** | *katvā* (`_`) | *kāretvā* (`Voice=Cau`) | *kārāpetvā* (`Voice=CauCau`) |
| **Absolutive** | ***Kamma*** | *karīyitvā*<sup>†</sup> (`Voice=Pass`) | *kārīyitvā*<sup>†</sup> (`Voice=Cau,Pass`) | *kārāpīyitvā*<sup>†</sup> (`Voice=CauCau,Pass`) |



<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:08 CET -->
