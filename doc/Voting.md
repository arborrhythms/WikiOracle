# Voting

WikiOracle uses a hierarchical mixture of experts (HME). The selected provider (alpha) synthesizes once after consulting dynamic TruthSet providers (betas). There is no preliminary alpha answer or majority tally. With no betas, alpha answers directly.

## Call sequence and topology

```text
           Query
          /     \
       Beta A   Beta B
          \     /
           Alpha
```

This graph built by `process_chat()` shows two visible betas leading to the same final ID. Alpha also receives the original query directly in its prompt. See [State](State.md) for the two XML layouts.

## Per-beta conversation control

Each beta receives the query, role instructions, direct facts and feelings, and any sources from its own authority. Provider-specific authority entries are weighted by the beta’s signed score and namespaced by its ID. Candidates are ranked by trust, timestamp and ID. Multiple betas run with up to four workers, so completion order can differ. Failed calls can leave gaps.

| Provider child | History | Contribution to alpha when grounding is on | Graph |
|---|---|---|---|
| `<conversation>false</conversation>` or omitted | Omitted | Tagged facts and feelings | Hidden |
| `<conversation>true</conversation>` | Included | Same tags plus escaped answer, limited to 4,000 characters | Visible branch |

In [state XML](State.md), use a child element for the switch. These fragments illustrate two roles. Loopback beta URLs route through the configured NanoChat adapter. Changing a loopback port here does not select BasicModel.

```xml
<provider id="beta1" DoT="0.6">
  <api_url>http://127.0.0.1:8000/chat/completions</api_url>
  <conversation>false</conversation>
</provider>
<provider id="beta2" DoT="0.8">
  <api_url>http://127.0.0.1:8000/chat/completions</api_url>
  <conversation>true</conversation>
</provider>
```

With no visible results the turn follows ordinary routing. One visible result creates a chain. Multiple visible results form a diamond under a new query root. The final conversation lists every visible beta parent. The [browser](UserInterface.md) merges only the selected answer and can omit newly created ancestors. “Visible” describes the beta’s role in the server graph.

## Cycle prevention

The design calls for each nested alpha to add its ID to the ancestry. In A → B → C, C would skip both A and B as candidates. Silence prevents a vote from reinforcing itself.

`evaluate_providers()` skips IDs in the supplied chain. The separate `_fan_out_and_aggregate()` helper adds its primary ID. The normal `process_chat()` path starts with an empty chain. Cross-server propagation and cycle prevention across arbitrary nested calls are design requirements.

## Response tags

This is provider output, distinct from persisted XML.

```xml
<conversation>Use the Socrates example.</conversation>
<fact trust="0.9">Socrates was mortal.</fact>
<feeling>The penguin example feels more approachable.</feeling>
```

- The extractor reads the first conversation body and individual facts and feelings. Visible betas fall back to the whole answer when the body is empty.
- Fact `trust` overrides the provider value and is clamped to [−1, +1]. The extractor carries provider metadata on feelings, which have no XML DoT.
- Untagged prose and standalone references do not become extracted claims. Beta sources inform the current turn. Alpha facts and feelings are appended to working state.
- Penalizing false claims or fabricated citations by changing future provider trust is a proposal.
