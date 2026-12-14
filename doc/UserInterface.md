# User Interface

## Rendering and context

The browser keeps a conversation forest. The virtual root `/` represents the forest and starts a new conversation. Selecting a node displays its messages. The upstream context can include its ancestors.

| Node | Messages | Context before provider limits |
|---|---|---|
| Root conversation | m1–m3 | m1–m3 |
| Child | m4–m5 | m1–m5 |
| Active grandchild | m6–m7 | m1–m7 |

This example follows a single path. Siblings are excluded. `client/tree.js` builds a D3 hierarchy and draws a repeated conversation ID once, adding links for its other parents.

## Interactions

| Gesture | Result |
|---|---|
| Select a tree node | Navigate to the conversation |
| Right-click or double-click a conversation | Open the conversation menu. Branch creates and selects an empty child |
| Cut a conversation and paste under another node | Move its subtree. Pasting at the root makes it a top-level conversation |
| Right-click a message | Cut, copy, paste when available, delete or split |
| Split after a message | Move later messages and existing children into a new child. Requires a later message |
| Delete or Backspace with a multiple selection | Delete selected messages or conversations |
| Send empty input at the root, a leaf or a pending branch | Request continuation without adding a user message |

File merge combines imported state locally in stateless mode or through `/merge` in stateful mode. Local browser XML and server XML have [different layouts](State.md). File merge differs from moving a subtree and from a shared [voting](Voting.md) synthesis.

### Keyboard navigation

Arrow navigation pauses while an input, textarea or select has focus or the context overlay is active.

| Key | Destination |
|---|---|
| Up | Parent along the active path |
| Down | First child |
| Right | Next path in preorder |
| Left | Previous path in preorder |

### Diamond traversal

```text
          query
         /     \
      beta1   beta2
         \     /
          final
```

When both branches contain the shared child, Right visits `query → beta1 → final → beta2 → final`. Up from the second visit returns to beta2. The drawing shares the node, while keyboard navigation tracks a path.

### Request and response

The browser displays nonempty input immediately. It submits client metadata, truth and a subtree marked `_path_only`. The browser keeps the first matching ancestor path **and all descendants of the target**. The server can therefore receive more messages than the provider history shown above. Stateless requests also include `runtime_config`.

| Step | Stateless | Stateful |
|---|---|---|
| Flask response | Updated submitted state | Selected conversation delta |
| Browser merge | Updates or inserts the selected conversation | Same selected-conversation logic |
| Browser persistence | Saves the local forest to browser storage | Posts the browser’s whole state to `/state` |

**A fresh vote can appear as a single answer.** In `client/query.js`, `_mergeResponseConversation()` looks for the final node’s parents in the local forest. If no beta parent exists locally, it inserts the final node at the top level. It does not import the missing query or beta ancestors, even when the response includes them. The traversal example above assumes those branches are already present.

Ordinary chat merging also leaves the browser’s truth list untouched. The subsequent stateful `POST /state` can overwrite branches and alpha truth entries that Flask just saved. Debug server entries follow a separate path below. See [Voting](Voting.md) and [Implementation](Implementation.md).

## Settings Dialog

The Settings panel (gear icon in the sidebar) configures client identity,
provider/model selection, provider trust, layout, theme, and evaluation
preferences. The normalized config is persisted under the
`wikioracle_config` key in both `sessionStorage` and `localStorage`.
Stateless conversation storage uses the separate `wikioracle_state` key.

### Settings Controls

| Control (DOM id) | Value / default | Storage and behavior |
|---|---|---|
| Username (`setUsername`) | Text; `User` | `state.client_name`; display name attached to user messages |
| Provider (`setProvider`) | Select; shipped `WikiOracle` | `config.client.providers.default_provider`; active main provider |
| Model (`setModel`) | Select; selected provider's configured model | `config.client.providers.default_model`; explicit model override |
| Provider trust (`setProviderTrust`) | Range 0-1; `0` when absent | Browser copy of `config.server.providers.<name>.trust`; browser metadata. Alpha extraction reads the server registry |
| Layout (`setLayout`) | Select; `horizontal` | `config.client.ui.layout`; horizontal or vertical panels |
| Theme (`setTheme`) | Select; `light` shipped, `system` UI fallback | `config.client.ui.theme`; system, light, or dark palette |
| Temperature (`setTemp`) | Range 0-2; server evaluation default | `config.client.temperature`; sampling temperature |
| Allow URL fetching (`setUrlFetch`) | Checkbox; `false` | `config.client.url_fetch`; client evaluation preference |
| Thought-free mode (`setThoughtFree`) | Checkbox; `false` | `config.client.thought_free`; request non-discursive output and the BasicModel thought-free path |
| Confirm deletes / merges (`setConfirm`) | Checkbox; `false` | `config.client.ui.confirm_actions`; confirm destructive operations |

### Settings Persistence

| Setting family | Stateful mode | Stateless mode |
|---|---|---|
| `state.client_name` and conversations/truth | State is updated through `/state` or `/chat`; browser keeps a local copy | Browser state is authoritative and accompanies every `/chat` call |
| `config.client.*` | Saved locally, then `POST /config` replaces the client section in the resolved config file | Settings save locally. `POST /config` is rejected |
| `config.server.*` | Refreshed from `/config`; client POSTs cannot replace it | Sent in `runtime_config`. Process policy still governs mode and URL checks |
| Provider metadata/model lists | Refreshed from `/config` or `/bootstrap` | Stored with the normalized config bundle |

Truth weight, concrete-fact storage, maximum truth entries, and training
parameters remain available in the XML config/editor but are not separate
controls in the current Settings panel.

## Server TruthSet Display

With debug mode and stateful online training enabled, `/chat` can include `server_truth`. The client removes existing entries with matching IDs and appends the incoming records.

## User Interface Strings

### Truth editor

The following tables preserve the literal strings checked by `test/test_ui_strings.py` against `client/util.js`. The editor templates are starting fragments. The authority template’s `<key>` is a runtime extension outside the state XSD. Do not put a real decryption password in shared state. Use [State](State.md) for persisted XML. The displayed NON description is stale. The evaluator computes `1 − 2 × abs(a)`, so zero maps to +1. See [Logic](Logic.md).

### Dropdown labels

| Key         | Label                                         |
| ----------- | --------------------------------------------- |
| `feeling`   | `Feeling: subjective, non-verifiable claim`   |
| `fact`      | `Fact: disprovable assertion about the world` |
| `reference` | `Reference: citation with external link`      |
| `authority` | `Authority: pointer to remote TruthSet`       |
| `provider`  | `Provider: external LLM endpoint`             |

### Descriptions

| Key         | Description                                                       |
| ----------- | ----------------------------------------------------------------- |
| `feeling`   | `Feeling -- a subjective, non-verifiable claim (not penalizable).` |
| `fact`      | `Fact -- a disprovable assertion with a degree of truth.`          |
| `reference` | `Reference -- a citation linking to an external source.`           |
| `and`       | `AND -- true when all children are true (min trust).`              |
| `or`        | `OR -- true when any child is true (max trust).`                   |
| `not`       | `NOT -- negation of a child entry.`                                |
| `non`       | `NON -- non-affirming negation (weakens trust toward zero).`       |
| `provider`  | `Provider -- an LLM API endpoint.`                                 |
| `authority` | `Authority -- a remote knowledge base (XML URL).`                  |

### Templates

| Key         | Template                                                                                             |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| `feeling`   | `<feeling>Subjective statement here.</feeling>`                                                      |
| `fact`      | `<fact trust="0.0">Assertion text here.</fact>`                                                      |
| `reference` | `<reference trust="0.0"><a href="https://example.com">Link text</a></reference>`                     |
| `and`       | `<logic><and><ref id=""/><ref id=""/></and></logic>`                                                 |
| `or`        | `<logic><or><ref id=""/><ref id=""/></or></logic>`                                                   |
| `not`       | `<logic><not><ref id=""/></not></logic>`                                                             |
| `non`       | `<logic><non><ref id=""/></non></logic>`                                                             |
| `provider`  | `<provider trust="0.0"><api_url>https://api.example.com</api_url><model>model_name</model></provider>` |
| `authority` | `<authority trust="0.0"><url>https://example.com/state.zip</url><key>password</key></authority>` |

### Empty state

| Key           | Text                                                         |
| ------------- | ------------------------------------------------------------ |
| `truth_empty` | `No truth entries. Add truth here or Open a new state file.` |
