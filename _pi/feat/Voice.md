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

What Western grammarians call `Voice` combines three different features of Pāli verbs: causativity (*kārita*), passivity (*kammavācaka*), and reflexivity (*attanopada*).

Causativity and passivity are expressed via suffixes added to the verbal stem before the verb's conjugational endings.
Reflexivity, here called "the middle voice," is expressed through an alternate set of conjugational endings on finite verbs and participles.

Confusingly, the "active" voice can sometimes refer to verbs whose stems do not have the passive suffix *-(ī)ya*.
Here, we use "active" to refer to finite verbs and participles who receive the standard, non-medial conjugations.

Because `Voice` conflates three independent features of Pāli verbs, `Voice` values can stack up to three deep.
For example, in this sentence about an elephant in MN 125:

_So āneñjaṁ kāraṇaṁ <b>kāriyamāno</b> [...] na soṇḍaṁ copeti._  
> <b>Being made to do</b> the imperturbable task [...] he does not cause his trunk to stir.

This participle, _kāriyamāno_, receives `Voice=Cau,Mid,Pass` for having causative and passive infixes as well as a middle conjugation, while the finite verb *copeti* would receive simply `Voice=Cau` for its causative infix and active conjugation.

Another implication of this is that infinitives and absolutives in Pāli can be causative and/or passive (or neither) but never active or medial.

## Voice Values

### <a name="Cau">`Cau`</a>: causative voice

The causative voice is used to mean that the subject of the sentence _caused_ someone else to do the action.

In Pāli, causatives are formed by adding the causative infixes (*-e-*, *-aya-*, *-āpe-*, or *-āpaya-*) after the verbal root.
Because it is added to the verbal root, all VerbForms in Pāli can get the causative voice added to their other `Voice` features (if any).

#### Examples

- _Sapathañca maṁ <b>kāresi</b>_ "She <b>made</b> me <b>swear</b> an oath."
- _Te Vipassī Bhagavā dhammiyā kathāya <b>sandassesi</b>_ "The Blessed One Vipassī <b>caused</b> them <b>to see accordingly</b> by speaking about the Dhamma."

### <a name="CauCau">`CauCau`</a>: double causative voice

Pāli exhibits a distinct double causative voice where some causative verbs have come to mean actions that you can then have someone else do.

It is constructed by attaching a second causative infix (typically *-āpe-*) to a verb base that is already in a causative form (typically with *-e-*). It denotes an action where a first party causes a second party to get a third party to do something.

Every verb in Pāli either gets `Cau`, `CauCau`, or neither (positively indicating that it is non-causative).

#### Examples

- _<b>ropāpeti</b>_ “has [someone] plant [a plant]”
  (From _√ruh_ “to grow” → causative _ropeti_ “causes to grow / plants” → double causative _ropāpeti_ = “gets someone to plant”).
- _<b>kārāpeti</b>_ “causes to get (something) done”
  (From _karoti_ “to do” → causative _kāreti_ “has [something] done [by another]” → double causative _kārāpeti_ “causes [someone] to have [something] done”).
- _Rājaputto ca purohitaputto ca yānāni <b>yojāpetvā</b> yānehi niyyiṁsu_ "The prince and the high priest's son, <b>having had</b> the carriages <b>yolked</b>, set out by carriage." (*yuñjati* "joins" → *yojeti* "causes to join = harnesses" → *yojāpeti* "causes [others] to harness")

### <a name="Pass">`Pass`</a>: passive voice

The passive voice indicates that the subject of the verb is affected by the action (i.e. is the patient).
In Pāli, the passive base is generally formed by adding the suffix *-ya-* or *-īya-* to the verbal stem, and the agent of the action (if present) is typically put in the Instrumental case.

All verbs in Pāli either get `Voice=Pass` or not.
The absence of this feature on a verb positively indicates that this verb does not have a passive stem.

#### Examples

- _Cittaṃ <b>vimucci</b>_ "The mind <b>was freed</b>."
- _Odano <b>paccati</b>_ “The rice <b>is cooking</b>.” (Passive *-cya-* → *-cca-* lets us know that the rice is being cooked, not doing the cooking!)


### <a name="Mid">`Mid`</a>: middle voice

In Pāli, the middle voice has its own set of verbal suffixes.
It signifies an action performed by the subject reflexively: that is, for their own benefit.

#### Examples

- _Pecca so <b>labhate</b> sukhaṁ_ "After death, he <b>obtains for himself</b> happiness."

### <a name="Act">`Act`</a>: active voice

In Pāli, the active voice is traditionally called *parassapada* ("a word for another").
It has it's own set of conjugations distinct from the middle voice.

Finite verbs and participles not tagged with any other `Voice` receive `Act` to ensure that all finite verbs and participles have some `Voice` value.

#### Examples

- _Dāso odanaṃ <b>pacati</b>_ “The servant <b>cooks</b> the rice.”
- _Tassa etad <b>ahosi</b>_ "This <b>occurred</b> to him."
- _Na vatthaṁ ratanaṁ <b>makkheti</b>_ "The cloth doesn't <b>smear</b> the jewel."
- _Buddho loke <b>udapādi</b>_ "A Buddha <b>arose</b> in the world."

## Notes on Specific VerbForms

### <span id="fins">Finite Verbs</span



### <span id="parts">Participles</span>

* `Voice=Pass` (e.g. *abhisambuddho*, "fully awakened") or `Voice=Act` (e.g. *bhuttavantaṃ*, "has eaten") as morphologically appropriate.
We follow the indological tradition of calling verbal adjectives in *-ta* / *-na* "past passive participles" (ppp). All such past passive participles (*nisinna*, "sat"; *ṭhita*, "stood", etc) are `Voice=Pass` regardless of their semantics.
Adjectives in *-tāvī* / *-tavant* such as *vusitavā* ("has lived") or *bhuttāvī* ("has eaten") are the true `Voice=Act` past participles.

<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:08 CET -->
