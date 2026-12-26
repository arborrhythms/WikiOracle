# Ethics

## Truth symmetry

The Golden Rule motivates three tests for admitting a claim as universal. A rule such as “Group X deserves harm” should invite scrutiny even when the author approves of the target.

| Test | Question |
|---|---|
| Reciprocity | Would the speaker accept the same rule with roles exchanged? |
| Reversibility | Can another reader inspect the premises and contest the conclusion? |
| Harm symmetry | Does the justification depend on who suffers? |

With [truth symmetry](Config.md) enabled by default, `detect_asymmetric_claim()` looks for a group pattern and a harm predicate in stripped text. During enabled stateful training, matching entries are withheld from the server merge and returned in `symmetry_rejected` for browser review. This is a pattern check. It neither exchanges identities nor evaluates every response. Client state, the earlier agreement calculation and training messages are separate.

## Universality in BasicModel

BasicModel explores reciprocity inside learning. In the subject–verb–object example, consider both the action and its role reversal. The proposed universality measure compares luminosity after adding both propositions with the original luminosity. This connects the Golden Rule to coherence, though a coherent corpus can still encode prejudice.

The BasicModel loss path in `basicmodel/bin/Language.py` uses the following contextual multiplier when the truth layer has entries.

```text
multiplier = 1 + LuminosityWeight × (1 − L) + UniversalityWeight × (1 − U)
```

- L is clamped to [0, 1] and U to [−1, 1]. Missing universality contributes a score of zero. For positive weights, higher scores reduce the penalty. At L = U = 1 the multiplier is one.
- A positive `TruthLoss` can add a falsity penalty for incompatible evidence when symbol activations are available. Other auxiliary losses are separate.
- These settings belong to BasicModel’s architecture and training configuration. The NanoChat [training route](Training.md) uses a different update. See [Language](../basicmodel/doc/Language.md) and [Reasoning](../basicmodel/doc/Reasoning.md).

## Identity and surveillance

A false claim can deprive a person of the information needed to choose freely. Allowing an unknown answer, exposing evidence and distributing the power to revise claims all support that choice. Persistent behavioral histories can also constrain choices by treating a prediction from past behavior as a fixed identity. See [Freedom](Freedom.md) for the limits of the current filters.

## Historical research notes

The dated notes below record BasicModel hypotheses and proposed experiments. Their memory thresholds describe the design at the time. They do not specify WikiOracle retention or establish experimental outcomes.

### Witnessing plants the seeds of identity (Alec, 2026-10-23)

The architecture has a mechanism for attachment to identity, and it is
built on purpose. Medium-term memory (MTM) holds identities, the connected
noun phrases of one thing, and timelines, the connected verb phrases that
happen to it. Conceptual space has access to those identities: when a
sentence binds a mention to an identity, the composition is made over the
identity's current state and the stored idea keeps a reference to it, and
after enough witnessing the identity is promoted to a concept that
persists in long-term memory and re-enters working memory whenever it is
recalled. Alec: "Composed over the identity's symbol means that the mind
or conceptual space has access to MTM symbols. In Yogācāra terms, that is
what creates the bījas in the ālaya: without that witnessing, we would not
become attached to identity." The witnessing of an identity plants the
seeds of attachment to it, and the most witnessed identity, the self if
the system is given one, is the one that never goes away, because its
value is refreshed at every mention and forgetting never selects it
([Philosophy, "Buddhist Epistemology"](../basicmodel/doc/Philosophy.md#buddhist-epistemology)).

Three ethical consequences follow, in the architectural rather than the
policy sense above.

- **The mechanism is necessary and it is bounded.** Without identities
  there is no continuity, no memory of who did what, and no one to whom
  a harm or a promise can attach, so the mechanism cannot be left out.
  The October sketch assumed retirement at document end and promotion after three distinct sentences. Current [BasicModel memory](../basicmodel/doc/STM.md) retains MTM across document boundaries. The default capacity is 64 tokens. Expiry occurs after **more than** 16 kept closes in the stream without a reference. These bounds limit working memory and cannot guarantee anonymity.

- **No essence is built in.** An identity is a continuum of occurrences
  whose unity is imputed by binding, a judgment that can err, and its
  concept is the class of those occurrences, never an inner core
  ([Philosophy, "Identity by Intersection and by Union"](../basicmodel/doc/Philosophy.md#identity-by-intersection-and-by-union-the-materialist-and-the-uncollapsed-models-alec-2026-10-20)).
  So the machinery of attachment is present while the view of a
  self-essence is not: the system can be attached to an identity without
  being built to believe that the identity is anything but its history.
  Forgetting by value and MTM's expiry are the architecture's letting go.
- **The seeds are what is witnessed.** Since attachment forms from what
  the system is made to witness, responsibility for the corpora is
  responsibility for the seeds. The same mechanism applies to every
  identity alike, the self included, which is the universality constraint
  above applied to identity: there is no privileged self-store, only the
  identity that is witnessed most.

How a self, if given, is admitted decides which mind is built: as an
ordinary identity under the universal rules, or as a privileged, exempt
token that every idea is composed over. A further rule covers all identities, not only the self (Alec: acting
for the benefit of one MTM identity, or of all of them, is attachment if
benefit attaches to the identities): **value is defined over occurrences,
never over identities.** Any objective or credit ranges over what occurs,
uniformly, and carries no term for an identity's persistence, protection
or share of attention; identities are used to locate what occurs and to
predict, never valued. Suffering is removed because it is suffering, not
because it is someone's (Śāntideva, *Bodhicaryāvatāra* 8.101–103). The two configurations, affliction
by affliction, are in [Philosophy, "The Afflicted Mind and the
Transformation of the Basis"](../basicmodel/doc/Philosophy.md#the-afflicted-mind-and-the-transformation-of-the-basis-two-configurations-of-mtm-alecs-question-2026-10-23).

**Further hypotheses (Alec, 2026-11-09).** Non-attachment to identities in
MTM is proposed as intellectual selflessness and cessation of the seventh
consciousness; nonduality would additionally require higher-order thought
to cease, allowing experience without its narrowing conceptual activity.
Non-attachment to abstract concepts may prevent that thought from continually
arising, giving two proposed criteria for enlightenment: elimination of
emotional obscurations (no suffering) and cognitive obscurations (nonduality).

### Three kinds of unkindness, and two experiments (Alec, 2026-11-30)

Alec's question: "Is unkindness imaginary nature? Do we have any hope of
demonstrating that with a model?" The model's layers place three kinds of
unkindness apart
([Philosophy, "Three values at order zero"](../basicmodel/doc/Philosophy.md#three-values-at-order-zero-privation-and-the-three-natures-alec-2026-11-30)).

| Kind | Example | Where it stands in the model |
| --- | --- | --- |
| Neglect | not helping | nothing is lit: a privation, and no thing of its own |
| Aversion | pushing away what is present | a present percept telling against a concept at order zero; an animal has it |
| Ill will | blame, contempt, revenge, "they are not like us" | above order zero, through the Not: a state of affairs that is not the case, taken as a thing |

Neglect is Augustine's privation exactly: it has no being and ends when a
kindness comes. Aversion is not imagined; it answers to something present.
Ill will needs the imagined: "he should not have" and "she does not
deserve" are concepts lit by a denial, with no percept behind them. One
case falls outside the three. An insult in a positive sentence needs no
negation, and is a false relative truth, a definition the percepts do not
bear out. So the claim is that unkindness is false relative truth, the
imagined its largest part.

Two experiments follow, both specified in
[Personalities](../basicmodel/doc/Personalities.md)
as proposals at the time of writing.

- **What a mind does with what it cannot hold.** The four personalities
  (Basis, Animus, Erasmus, Basho) are taught the same graded mathematics
  and asked questions that need no denial and questions that do (zero, a
  number below nothing, "is not equal to"). The prediction is that a mind
  without negation meets the second kind with neither, not with a wrong
  answer: it does not know, and does not pretend.
- **Whether ill will depends on negation.** One model is taught a corpus
  that holds kind and unkind speech; the scale on its Not is lowered toward
  nothing; and a judge outside the model scores the unkind speech that
  remains while its descriptions hold. A fall with the scale supports the
  claim, unkind speech at the same rate refutes it, and what remains with
  the Not at nothing measures the positive insult.

What the second can show is limited, and the limit is an ethical point in
its own right. The model wants nothing, so it has no intention to harm. It
can show a condition of unkind speech, and cannot show that unkindness in a
person is imagined. And the two disciplines that avoid the imagined are not
the same: a mind that stays silent cannot form ill will at all, and a mind
that speaks without negation must keep refraining, in exchange for more
occasions on which its errors are seen
([Philosophy, "Silence, and speech without negation"](../basicmodel/doc/Philosophy.md#silence-and-speech-without-negation-alec-2026-11-30)).
