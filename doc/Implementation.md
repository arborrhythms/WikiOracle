# Implementation

## System Overview

WikiOracle is a Flask orchestration layer between a browser/CLI client and one or more model providers. It combines a recursive conversation graph, typed truth, provider voting, encrypted storage integration, and optional online learning.

See the [architecture overview](WikiOracle.md) for both diagrams.

### Components

| Layer | File(s) | Responsibility |
|---|---|---|
| Flask application | `bin/wikioracle.py` | Routes, runtime contracts, authentication/CSRF/rate limiting, Dropbox OAuth, encrypted storage, and static UI serving |
| Configuration | `bin/config.py` | Baseline/override XML loading, provider registry, client-safe projection, environment/runtime settings, XML writer |
| State | `bin/state.py` | XML/legacy JSON loading, tree/DAG normalization, selection, serialization, atomic writes, ID-based merge |
| Conversation graph | `bin/graph.py` | Lookup, ancestry, context paths, selection, flattening, and traversal helpers |
| Response pipeline | `bin/response.py` | Prompt bundles, truth/provider coordination, adapter calls, HME fan-out, conversation construction, online-training dispatch |
| Truth engine | `bin/truth.py` | Typed truth normalization, Strong Kleene `and/or/not/non`, authority/reference resolution, DoT, privacy classification, server-truth merge |
| Sensation | `bin/sensation.py` | Fact/feeling tagging, Korzybski IS classification, spatiotemporal labeling, corpus/SFT preparation |
| NanoChat extension | `bin/nanochat_ext.py` | `/train` route, DoT-annealed AdamW, warmup, gradient clipping, and EMA anchoring |
| BasicModel service | `basicmodel/bin/serve.py` | Local OpenAI-compatible BasicModel inference on port 8001 by default |
| OpenClaw bridge | `bin/wo`, `openclaw/extensions/wikioracle/` | CLI and provider/command/tool integration for OpenClaw channels |
| Browser shell | `client/index.html`, `client/*.css` | Settings, tree/chat panels, dialogs, editor surfaces, responsive layout |
| Browser controller | `client/wikioracle.js` | State transitions, message rendering, branching, selection, provider requests |
| Browser state/config | `client/state.js`, `client/config.js` | Browser persistence plus XML config conversion |
| Browser graph | `client/graph.js`, `client/tree.js` | Conversation merge/traversal and D3 rendering |
| Browser utilities/storage | `client/util.js`, `client/storage.js`, `client/query.js` | Editors, settings, Dropbox/QR workflow, and API requests |
| Schemas | `data/state.xsd`, `data/config.xsd` | Canonical XML contracts |
| Tests | `test/test_*.py` | State/config roundtrip, stateless contract, security, voting, truth, training, and UI-string coverage |

## HTTP API

Every route is prefixed by the effective `url_prefix`. POST requests require `X-Requested-With: WikiOracle`. When `WIKIORACLE_API_TOKEN` is set, non-public routes also require the configured bearer token.

### Core and Status

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Flask liveness check |
| GET | `/nanochat_status` | Probe the configured local WikiOracle/NanoChat upstream |
| GET | `/basicmodel_status` | Probe BasicModel on its configured/default endpoint |
| GET | `/server_info` | Report stateless mode, prefix, and training availability |
| GET | `/bootstrap` | Return seed state and client-safe config |
| GET | `/info` | Return state/schema/provider/startup-merge diagnostics |

### State, Chat, and Config

| Method | Path | Purpose | Stateless behavior |
|---|---|---|---|
| GET | `/state` | Read canonical or in-memory state | Returns memory/seed state |
| POST | `/state` | Replace state | Replaces memory state; no disk write |
| POST | `/new` | Reset to an empty session | Replaces memory state |
| GET | `/state_size` | Report local state-file size | Reports seed-file size if present |
| POST/OPTIONS | `/chat` | Process one conversation turn | Requires `state` and `runtime_config`; returns the updated submission |
| POST/OPTIONS | `/merge` | Merge state payloads or adjacent import files | Rejected because writes are disabled |
| GET | `/config` | Return the client-safe canonical config | Allowed |
| POST | `/config` | Replace only the `client` section and persist | Rejected because the shared server config cannot be mutated |

### Dropbox and Authority Storage

| Method | Path | Purpose |
|---|---|---|
| GET | `/auth/dropbox/start` | Begin Dropbox OAuth2 |
| GET | `/auth/dropbox/callback` | Complete OAuth2 and save tokens in the Flask session |
| GET | `/auth/dropbox/status` | Report whether Dropbox is configured/connected |
| POST | `/auth/dropbox/logout` | Clear Dropbox tokens from the session |
| GET | `/storage/status` | Probe `/User_config.zip` and legacy `/config.zip` only |
| POST | `/storage/save` | Archive disk state or full config. State-only saves attempt link and QR creation |
| POST | `/storage/load` | Return decrypted state or filtered config. Stateful state loads also replace the disk file |
| POST | `/authority/conversations` | Fetch conversations from an authority URL, optionally with a decryption key |

See [Dropbox storage and exposure](PrivacyAndSecurity.md) before using these routes with private data.

### UI Assets

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Serve `client/index.html` without caching |
| GET | `/<path>` | Serve an existing asset under `client/` when its extension is allowlisted |

## Request and State Contracts

| Contract | Client sends | Server reads | Server returns | Durable authority |
|---|---|---|---|---|
| Stateful `/chat` | Message, routing IDs, query config, and optionally client truth | State/config from disk, with supplied truth overriding state truth for the turn | Display text plus selected conversation delta | Local `state.xml`; client retains its own truth copy |
| Stateless `/chat` | Message, routing IDs, authoritative state or subtree, and runtime config | Submitted state and runtime settings plus process policy | Display text plus updated submitted state | Browser/CLI client |

Stateless `/chat` takes session state from the request. The browser submits a subtree plus truth and merges the selected conversation. `/bootstrap` still reads a seed, and `/state` can use process memory. Stateful chat saves the updated server state. The ordinary delta omits truth and config. Debug mode can separately expose server truth.

## Chat Routing

| Request fields | Routing behavior |
|---|---|
| `conversation_id` | Continue an existing conversation |
| `branch_from` | Create a child branch below the specified conversation |
| Neither | Create a root conversation |
| Empty message at root/terminal/pending branch | Create a valid continuation/branch turn without a user message |

These routing rules describe linear turns. If any beta returns a visible answer, `process_chat()` appends a new vote root and selects its final child. The requested path can still supply history. The stateful delta omits the new ancestors. In either mode the [browser merge](UserInterface.md) can lose those branches. See [Voting](Voting.md).

## Truth and Provider Pipeline

| Step | Key implementation | Effect |
|---|---|---|
| Direct-source extraction | `static_truth()`, `direct_truth_sources()` | Static sources include references. Direct beta inputs select facts and feelings |
| Logic derivation | `compute_derived_truth()` | Recompute `and`, `or`, `not`, and `non` entries and attach derived certainty |
| Authority/reference resolution | `bin/truth.py` resolvers | Convert citation text locally and fetch bounded authority data |
| Beta consultation | `evaluate_providers()` | Query dynamic truth providers; separate conversational and truth-only contributions |
| Main synthesis | `build_query()`, `_call_provider()` | Send history, truth, derived evidence, and beta output to the UI-selected provider |
| Structured extraction | `_extract_direct_truths()` | Separate `<conversation>` display output from returned facts/feelings |
| Graph update | `process_chat()` | Add a linear turn or construct a voting diamond |
| Optional learning | `process_chat()` plus `nanochat_ext.py` | Merge filtered truth synchronously and dispatch eligible NanoChat work in the background |

The main bundle includes resolved sources when `truth_weight > 0`. Beta calls and BasicModel’s separate static truth input can still run at zero. See [Config](Config.md).

## Thought-Free Mode

| Target | Behavior |
|---|---|
| External LLM adapters | Adds non-discursive instructions to the system prompt |
| BasicModel | Sends `thought_free=true`. The service sets the grammar flag, bypasses the internal dialogue loop and reports one iteration. |
| Browser request | Forwards the client setting in the request. This alone does not guarantee hidden reasoning is removed |

The preference originates at `config.client.thought_free`, enters the query bundle, and reaches `_call_provider()`.

See [Privacy and Security](PrivacyAndSecurity.md) for request controls and [State](State.md) for serialization and graph helpers.
