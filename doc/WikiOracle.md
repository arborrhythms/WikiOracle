# WikiOracle

WikiOracle is a local-first orchestration layer for conversations, explicit truth, provider voting, and optional online learning. A browser client owns the interaction model; a Flask shim validates and executes each request; and one or more language-model providers supply responses or evidence.

![WikiOracle architecture showing the browser, Flask, upstream providers and optional storage and learning](diagrams/wikioracle_architecture.svg)

## Architectural Overview

The durable interchange format is deliberately small: two XML documents with published schemas separate user/session data from runtime policy.

| Document | Canonical sections | Owner | Purpose |
|---|---|---|---|
| `state.xml` | `<header>`, recursive `<conversation>` elements, optional `<truth>` | Client/session | Identity metadata, conversation history, selection state, attachments, and the user's TruthSet |
| `config.xml` | `<server>` and optional `<client>` | Server policy plus client preferences | Runtime mode, truth policy, evaluation and training defaults, provider definitions, UI preferences, provider selection, and client API keys |

The same application supports two runtime contracts:

| Mode | State authority | Request/response contract | Writes |
|---|---|---|---|
| **Stateful** | Flask shim loads the canonical state file | The client may send truth overrides; `/chat` returns the selected conversation delta | State and client config may be written locally |
| **Stateless** | Browser supplies authoritative state and runtime config on every `/chat` call | `/chat` returns the updated submitted state | No local server state/config writes from chat. Clients can persist their own copies |

The shipped baseline selects stateless mode. See [Installation](Installation.md) for local setup and [Privacy and Security](PrivacyAndSecurity.md) for what leaves the machine.

## State and Conversation Model

[State](State.md) describes the portable tree. Selection marks one conversation path and at most one message. A vote can give a synthesis several parents. Python XML repeats the same logical ID under each parent. When the full graph is present, the browser draws a single synthesis with multiple incoming links. A [chat merge](UserInterface.md) can omit new parent nodes. Its local export uses a different XML layout.

## TruthSet

Truth entries are typed XML elements rather than an unstructured prompt appendix.

| Element | DoT | Meaning | Evaluation behavior |
|---|---:|---|---|
| `<fact>` | Required | Verifiable claim or observation | Included as direct truth and eligible for derivation/training policy |
| `<feeling>` | None | Subjective, poetic, or otherwise non-truth-evaluable expression | May shape evaluation but has no XML DoT and is excluded as a standalone server claim |
| `<reference>` | Required | External citation represented by one `<a href="...">` anchor | Supplies citation text and domain without verifying the source |
| `<logic>` | Required | `and`, `or`, `not`, or `non` over references or inline operands | Computes derived certainty using Strong Kleene/fuzzy semantics |
| `<provider>` | Required | Dynamic expert definition, optionally conversational | Produces evidence or a visible voting branch |
| `<authority>` | Required | Pointer to remote state | Imports remote truth with certainty scaling and bounded fetching |

Degree of Truth (DoT) ranges from −1 (certainly false) through 0 (unknown) to +1 (certainly true). Feelings intentionally sit outside that truth lattice.

## Configuration Model

[Config](Config.md) separates server policy, shared prompts and provider definitions from browser preferences, model selection and keys. The server strips Dropbox app credentials from the browser projection. Client provider keys remain visible to browser code.

## Conversation and Truth Pipeline

![Chat from request normalization through voting, optional learning and the mode-specific response](diagrams/request_lifecycle.svg)

1. The shim resolves the active path and computes [logic](Logic.md) over explicit entries.
2. Dynamic providers (betas) can supply evidence or visible answers. The selected provider (alpha) synthesizes once. Without betas it answers directly.
3. The shim updates the graph and appends tagged alpha facts and feelings to working state. [Voting](Voting.md) shows how several visible responses converge.
4. With stateful [training](Training.md) enabled, the shim compares and merges truth before saving state. A separate worker can request a NanoChat update.
5. The [chat endpoint](Implementation.md) returns the updated submitted state in stateless mode or a selected conversation delta in stateful mode.

## Design and policy

- [Constitution](Constitution.md), [Truth](Truth.md), [Ethics](Ethics.md) and [Freedom](Freedom.md) explain the design goals and their limits.
- [Spirit](Spirit.md) explores the two truths in a network and a hypothesis about manifestation.
- [User Interface](UserInterface.md) covers navigation and editing.
- [Proposed License](ProposedLicense.md) and the [transparent model roadmap](Transparent_AI_Model_Roadmap.md) describe proposals.
