# State

WikiOracle state is a portable XML document managed by `bin/state.py` and described by `data/state.xsd`. The canonical local filename is `state.xml`; the shipped example is `data/state.xml`.

## Grammar

```text
State        -> Header + Conversation* + Truth?
Conversation -> title + (Message | Conversation)*
Message      -> content + attachment*
Truth        -> (Fact | Feeling | Reference | Logic | Provider | Authority)*
```

| Top-level element | Cardinality | Purpose |
|---|---:|---|
| `<header>` | Exactly one | Versioning, document identity, client label, and timestamps |
| `<conversation>` | Zero or more | Recursive conversation roots |
| `<truth>` | Zero or one | Typed TruthSet entries |

Use the [shipped state](../data/state.xml) for a complete document. The examples below are fragments. Put UI settings and provider selection in [Config](Config.md). The Python serializer also supports a legacy header `ui` dictionary outside the XSD.

## Header

| Field | Type | Required | Description |
|---|---|---:|---|
| `version` | Positive integer | Yes | State grammar version (currently `2`) |
| `schema` | String | Yes | Schema URL or accepted `state.xsd` reference |
| `time_creation` | String | Yes | Creation timestamp |
| `time_lastModified` | String | No | Last serialized timestamp |
| `title` | String | Yes | Portable state title |
| `client_name` | String | No | Display name attached to user messages |
| `client_id` | String | No | Stable client identifier |

```xml
<header>
  <version>2</version>
  <schema>state.xsd</schema>
  <time_creation>2026-07-15T10:00:00Z</time_creation>
  <time_lastModified>2026-07-15T10:05:00Z</time_lastModified>
  <title>Research session</title>
  <client_name>Alice</client_name>
  <client_id>alice-uuid-123</client_id>
</header>
```

## Conversations

Each conversation contains one `<title>` followed by any number of direct `<message>` and nested `<conversation>` children. The grammar permits interleaving. Runtime nodes separate messages and children, so do not rely on interleaving surviving a round trip.

### Conversation attributes

| Attribute | Required | Description |
|---|---:|---|
| `id` | Yes | Logical conversation identifier, repeated for a shared node |
| `parentId` | No | Parent ID or comma-separated parent IDs for a diamond/merge node |
| `selected` | No | Boolean selection marker; selected conversations form one root-to-node path |

### Message structure

The attachment and authority URLs in these examples are placeholders.

| Field/attribute | Required | Values or type | Description |
|---|---:|---|---|
| `id` | Yes | String | Message identifier, repeated with its shared conversation |
| `role` | Yes | `user`, `assistant`, `system` | Message role |
| `username` | Yes | String | Display label for the author/provider |
| `time` | Yes | String | Message timestamp |
| `selected` | No | Boolean | Unique selected-message marker across the state |
| `<content>` | Yes | XHTML | Renderable message content |
| `<attachment>` | No | Repeated element | Inline data or a URL, with optional `name` and `type` |

```xml
<conversation id="c_root" selected="true">
  <title>Animals</title>
  <message id="m1" role="user" username="Alice" time="2026-07-15T10:00:01Z">
    <content><p>Are dogs mammals?</p></content>
  </message>
  <message id="m2" role="assistant" username="WikiOracle" time="2026-07-15T10:00:02Z">
    <content><p>Yes. Dogs are mammals.</p></content>
    <attachment name="taxonomy.svg" type="image/svg+xml"
                url="https://example.org/taxonomy.svg"/>
  </message>
  <conversation id="c_breeds" parentId="c_root" selected="true">
    <title>Dog breeds</title>
  </conversation>
</conversation>
```

### Tree and DAG behavior

| Operation | Runtime helper | Result |
|---|---|---|
| Find a node | `find_conversation()` | Recursive lookup by ID |
| Resolve context | `get_ancestor_chain()` / `get_context_messages()` | Ordered messages from root through the active node |
| Continue | `add_message_to_conversation()` | Append a message to an existing node |
| Branch | `add_child_conversation()` | Insert a child conversation |
| Delete | `remove_conversation()` | Remove a subtree |
| Vote/merge | Shared child plus multiple `parentId` values | Diamond-shaped DAG that remains navigable from each beta branch |

The same logical ID can occur under several parents. `get_ancestor_chain()` takes the first depth-first path it finds. `get_all_ancestor_ids()` instead collects the union of all paths. These are different views of the same vote.

### XML compatibility

| Path | Conversation layout | Shared synthesis |
|---|---|---|
| Python `state_to_xml()` | Direct nested conversations and messages, typed truth | Writes the full node under each parent. Only the first occurrence in the tree can carry selection flags |
| Browser **Save to local** | Legacy `<conversations>`, `<messages>` and `<children>` wrappers, generic truth `<entry>` records | Emits each ID once and joins parent IDs with commas |

Browser exports use `state_YYYY.MM.DD.HHMM.xml`. **Both the browser importer and Python’s `xml_to_state()` expect direct children.** They can silently miss wrapped conversations and generic truth records, including those in a browser’s own export. The browser’s local XML writer and reader also omit message attachments. Check for retained conversations, truth, attachments and selection before relying on a conversion or merge.

## TruthSet

The optional `<truth>` element contains typed entries. Common metadata appears as attributes on each truth element.

### Common attributes

| Attribute | Applies to | Required | Description |
|---|---|---:|---|
| `id` | Every truth kind | Yes | Unique entry ID |
| `title` | Every truth kind | No | Human-readable label |
| `time` | Every truth kind | No | Timestamp |
| `place` | Every truth kind | No | Location metadata |
| `DoT` | Every kind except feeling | Yes | Degree of Truth on [-1, +1] |

### Truth kinds

| Element | Content model | Purpose |
|---|---|---|
| `<fact>` | Mixed XHTML/text | Verifiable claim or observation |
| `<feeling>` | Mixed XHTML/text | Subjective expression outside the truth lattice |
| `<reference>` | Exactly one `<a href="...">` | External citation |
| `<logic>` | One `and`, `or`, `not`, or `non` child | Strong Kleene/fuzzy derivation over `<ref>` or inline operands |
| `<provider>` | Provider-specific child fields | Dynamic expert, optionally producing a visible conversation branch |
| `<authority>` | URL plus optional refresh interval | Remote state source |

```xml
<truth>
  <fact id="t_dogs" title="Dogs are mammals" DoT="1.0">
    Dogs are mammals.
  </fact>
  <feeling id="t_preference" title="Preference">
    I prefer cats.
  </feeling>
  <reference id="t_reference" title="Dog reference" DoT="0.8">
    <a href="https://en.wikipedia.org/wiki/Dog">Wikipedia: Dog</a>
  </reference>
  <logic id="t_both" title="Combined support" DoT="0.8">
    <and><ref id="t_dogs"/><ref id="t_reference"/></and>
  </logic>
  <provider id="p_claude" title="Claude" DoT="0.7">
    <api_url>https://api.anthropic.com/v1/messages</api_url>
    <model>claude-sonnet-4-6</model>
    <conversation>true</conversation>
    <timeout>120</timeout>
  </provider>
  <authority id="a_remote" title="Remote knowledge" DoT="0.5">
    <url>https://example.org/state.xml</url>
    <refresh>3600</refresh>
  </authority>
</truth>
```

### Operator arity

| Operator | Operands | DoT result |
|---|---:|---|
| `and` | Two or more | Minimum operand DoT |
| `or` | Two or more | Maximum operand DoT |
| `not` | Exactly one | Negated DoT |
| `non` | Exactly one | `1 - 2 * abs(DoT)` |

See [Logic](Logic.md) for the interpretation and completeness argument.

### Provider entry fields

| Field | Required | Meaning |
|---|---:|---|
| `api_url` | No | Dynamic provider endpoint |
| `api_key` | No | Literal key or supported indirection used by dynamic-provider resolution |
| `model` | No | Model override |
| `system` | No | Schema permits XHTML. The dynamic parser uses shared role prompts instead |
| `authority` | No | Nested URL. The provider-specific fetch uses the URL directly |
| `conversation` | No | Whether the contribution appears as a conversation branch |
| `timeout` | No | Request timeout |
| `max_tokens` | No | Response-token cap |

## Truth Evaluation and Persistence

| Phase | Entry kinds | Behavior |
|---|---|---|
| Direct truth | Facts, feelings, references | Converted to source records for the provider bundle |
| Derived truth | Logic | Recomputes DoT from the current operand entries |
| Dynamic truth | Providers, authorities | Consults experts or imports bounded remote evidence |
| Server truth merge | Resolved facts and logic | Optional moving-average merge into `data/truth.xml` |
| Excluded from server truth | Feelings, providers, references, authorities | Must be resolved or intentionally omitted before persistence |

Top-level authority resolution reads up to 1,048,576 bytes over HTTPS or that many characters from a permitted local file. For ZIPs, the read limit applies before decompression. The resolver caches up to 64 URLs and examines the first 1,000 entries per authority. Nested authorities are skipped. For example, authority `a` at 0.5 importing `p` at −0.8 yields `a:p` at −0.4. Resolution can rewrap nonempty imported text as facts, losing its original type.

The Python authority writer retains the URL and optional refresh interval. The runtime decryption `<key>` is omitted on serialization. The provider writer also drops nested authority refresh and the provider-specific `<system>` field.

For remote XML use a full `<state>` document. The authority reader delegates to `xml_to_state()`, which returns an empty state for a bare `<truth>` root. The separate **local** server truth corpus reader accepts either a `<truth>` root or a `<state>` document containing `<truth>`. It is separate from the client's complete state file.

## Runtime Representation

`xml_to_state()` normalizes XML into a Python dictionary. Conversations use `messages[]` and `children[]`; truth entries use a stable envelope (`id`, `title`, `trust`, `content`, and optional metadata). Selection attributes are also exposed through helper fields such as `selected_conversation` and `selected_message`.

| XML surface | Runtime shape |
|---|---|
| Recursive `<conversation>` children | Nested `conversations[]` / `children[]` dictionaries |
| Typed truth element name | XHTML/XML in `entry["content"]` |
| `DoT` attribute | Numeric `entry["trust"]` |
| Conversation/message `selected="true"` | Per-node flags plus derived selected IDs |

## Serialization and Merge

| Function | Purpose |
|---|---|
| `state_to_xml(state)` | Serialize normalized state to typed XML |
| `xml_to_state(text)` | Parse typed XML into normalized state |
| `load_state_file(path)` | Load XML or a legacy monolithic JSON state |
| `atomic_write_xml(path, state)` | Write through a temporary file, `fsync`, and atomic rename |
| `ensure_minimal_state(state)` | Add required defaults and normalize tree/selection fields |
| `merge_llm_states(base, incoming)` | Add new conversations and resolve conflicting truth IDs |

### What happens when IDs match

| Import path | Existing conversation | Existing truth ID |
|---|---|---|
| Python CLI or stateful `/merge` | Keeps existing messages. New descendants with distinct IDs can still be added | Identical records coalesce. A different incoming entry gets a hash suffix and, if necessary, a numeric suffix |
| Stateless browser file merge | Matches at each tree level. Incoming messages replace matching message IDs and new messages are appended | Incoming record replaces the local record |

Python’s merge changes the conflicting entry ID without rewriting incoming `<ref>` targets. If two files use `p` for different premises, inspect any imported logic that still refers to `p`. The [training corpus](Training.md) uses a separate score update rule.

For the distinction between XML `DoT`, response `trust` and training agreement, see [Voting](Voting.md) and [Training](Training.md). The authoritative schema is [`data/state.xsd`](../data/state.xsd). Legacy JSON imports remain supported for migration, but newly persisted state is XML.
