# Freedom

## Entanglement Policy

A sequence of observations can reveal a person’s trajectory through space and time, or **worldline**. The policy aims to let people share what they learn without building a record of where they have been.

| Channel | Example | Design intent | Current behavior |
|---|---|---|---|
| Knowing | Water contains hydrogen | Keep broadly applicable premises available for inspection | General facts can enter the shared corpus |
| Learning | A thermometer in Paris read 20 °C yesterday | Learn patterns while making communal remembrance optional | Detected particulars are filtered from that corpus by default. Training separately strips detected feeling blocks from messages |
| Valuing | “This response feels hostile” | Use subjective experience to assess a response | Feelings can persist in client state and appear in prompts. The merge skips standalone feelings |

All three can occur in portable [state](State.md). Server merge and online [training](Training.md) require an enabled stateful service. A tag alone offers no confidentiality.

## Spatiotemporal extent

The distinction between universal knowledge and particular news is a matter of scope. Ask whether removing the entity, place and time preserves the meaning. A study’s measurement has narrower scope than a relationship reproduced across populations. New evidence can narrow a generalization. The philosophical analogy is inference (*anumāna*) versus direct perception (*pratyakṣa*).

These fragments show the child elements inspected by `is_news_fact()`.

```xml
<fact id="water" DoT="0.9">Water contains hydrogen and oxygen.</fact>
<fact id="reading" DoT="0.7">
  <place>Paris</place><time>2026-03-05</time>
  The thermometer read 20 °C.
</fact>
```

- With `store_concrete=false`, a real value in either child excludes the entry from the shared merge. Metadata attributes and untagged prose can go undetected.
- Enabling storage lets communities inspect disputed observations that might otherwise survive only in model weights. It also increases the risk of reconstructing a history.
- Identifiability detection logs warnings. It does not remove identifiers. The learning path has no guarantee against memorization. See [Privacy and Security](PrivacyAndSecurity.md).

## Global truth with local freedom (LFGC)

[Local Freedom under Global Constraint (LFGC)](https://zenodo.org/records/18644302) suggests an analogy. Shared constraints can leave several local choices open. Readers can accept the same evidence while disagreeing about its interpretation.

| Domain                  | Constraint            | Local freedom          |
| ----------------------- | --------------------- | ---------------------- |
| physics                 | boundary conditions   | event selection        |
| knowledge               | truth constraints     | interpretive reasoning |
| cryptography            | verification rules    | selective disclosure   |
| surveillance capitalism | behavioral prediction | (suppressed)           |

## Selective disclosure

The goal is to verify a relevant condition while revealing less about the person. These are design analogies. WikiOracle implements no zero-knowledge proof protocol.

| Question to answer | Detail to withhold |
|---|---|
| Is the person over 21? | Birth date |
| Is a balance above a threshold? | Credit history |
| Does a claim hold across locations? | A person’s whereabouts at 9:14 PM |

See [Spirit](Spirit.md#a-spiritual-hypothesis-about-manifestation) for the speculative use of entanglement across time.

## Historical design note

Adapted from Claude (Opus 4.6), March 2026. The proposed path from particulars through abstraction to weights faces two risks. Too little abstraction preserves identifying details. Too much discards empirical evidence. Pressure to remember a relationship can also turn continuity into a demand for loyalty. Keeping preferences distinct from factual premises helps users challenge that influence.
