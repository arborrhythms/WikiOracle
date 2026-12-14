# Privacy and Security

## Data Ownership and Flow

The browser sends requests through Flask. With an external provider, selected history and sources can leave the machine. Stateless mode changes who supplies conversation state. It still permits seed reads, process memory and explicit cloud operations.

| Data | Stateful mode | Stateless mode | Upstream exposure |
|---|---|---|---|
| Conversations | Persisted in the server state file; `/chat` returns a selected delta | Browser/CLI sends authoritative state and receives updated submitted state | Selected path/history is included in provider prompts |
| Client TruthSet | Persisted with state; client may override truth on a chat turn | Sent with authoritative state | Positive weight includes main sources. Beta and BasicModel inputs can still contain truth at zero |
| Server truth corpus | Optional `data/truth.xml` on the writable server | Disabled | Used for DoT/learning policy, not sent as a raw file |
| Server policy/provider definitions | Loaded from `config.xml` | Returned as a client-safe runtime config | Effective prompts, endpoint, and selected model govern provider calls |
| Client API keys | Project config and browser storage | Browser storage/runtime config | Used by the Flask shim to authenticate provider calls |
| Dropbox OAuth tokens | Flask session | Flask session | Also carried in the signed browser session cookie |
| Encryption password | Supplied per operation | Supplied per operation | Flask uses it for ZIP encryption and includes it in the authority XML and QR when generated |

The browser includes attachments and descendants of the selected conversation in the submitted subtree. Provider message builders use the message text. Review provider retention terms for any content included in the prompt.

## Spatiotemporal Privacy

Facts are classified by their relationship to spacetime.

| Kind | Description | Default persistence policy |
|---|---|---|
| Abstract knowledge | Broad claim without a concrete place/time anchor | Eligible for server TruthSet persistence |
| Concrete news | Observation tied to a place and/or time | Can persist in session XML. Detected particulars are excluded from the separate server corpus by default |
| Feeling | Subjective/non-truth-evaluable expression | May remain in client state; excluded as a server entry but may occur in training text |

Persisting concrete observations can create a **worldline**: a sequence of places and times from which a person's movement or identity can be reconstructed.

| Control | Implementation | Purpose |
|---|---|---|
| Knowledge/news classification | `is_knowledge_fact()`, `is_news_fact()` | Detect real `<place>`/`<time>` content |
| Knowledge-only filter | `filter_knowledge_only()` | Exclude concrete facts when `store_concrete=false` |
| Identifiability detection | `detect_identifiability()` | Warn and log excerpts for patterns including emails, phones, handles, IPs, coordinates, addresses, specific times, and person/place-time patterns |
| Spacetime removal | `strip_spacetime_elements()` | Available helper. Chat merge does not automatically anonymize text |
| Truth symmetry | `detect_asymmetric_claim()` | Reject selected asymmetric value claims before server-truth merge |

The concrete filter checks child elements in runtime content. Plain prose and XML metadata attributes can escape that check. A warning does not block persistence. The training worker independently tags prompt messages and the answer and strips recognized feeling blocks. Classification can miss subjective or sensitive text. Debug logging can expose prompt excerpts and debug chat responses can expose server truth.

See [Freedom](Freedom.md) for the Entanglement Policy and its universal/particular/feeling channels.

## Credentials

### Provider API Keys

| Credential source | Runtime and exposure policy |
|---|---|
| **Client provider key** | `config.client.providers.<name>.api_key` is the canonical main-provider key in both runtime contracts. It is visible to same-origin client code and stored in browser config storage, so use it only when that browser exposure is acceptable. |
| **Dynamic provider key** | The Python state writer preserves a provider’s `<api_key>`. A literal key therefore travels with exported or shared state. A `file://` reference preserves the path. |
| **Server environment** | `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, and `GEMINI_API_KEY` are last-resort fallbacks for matching dynamic-provider URLs. They are omitted from the configuration response. Review which dynamic endpoints can receive them. |
| **Legacy server provider key** | `server.providers.api_key` is ignored by the canonical provider parser/writer and removed from the client-safe server projection. Do not rely on it. |

A stateless instance still serves seed data via `/bootstrap` and can hold process-wide `/state` data. Keep private conversations and provider keys out of shared seed files.

`/config` and `/bootstrap` remove Dropbox credentials and server-side provider keys, but they intentionally preserve `client.providers` because the browser owns those settings. Anyone authorized to read these responses can see configured client keys. The browser also saves a bearer token entered after a 401 in both session and local storage as `wo_api_token`.

### Dropbox Credentials

The shipped configuration contains credential values. Treat them as exposed and supply private replacements. Flask stores OAuth tokens in a signed session cookie. Signing protects integrity, not secrecy. The cookie uses `HttpOnly`, `SameSite=Lax` and, under TLS, `Secure`.

### What Dropbox saves and restores

**In stateless mode, Dropbox saves the server’s disk seed. It can omit the active browser session and share unrelated seed data.** Verify the server file before saving or sharing. The browser’s local export has [separate compatibility limits](State.md).

| Operation | What crosses the boundary |
|---|---|
| Save state | Flask reads the configured state file in both modes. It ignores browser-only edits and the process-memory copy. The ZIP can contain conversations, attachments and embedded provider keys |
| Save config | Flask serializes server settings, including configured Dropbox credentials, with the supplied client section when present. Anyone who decrypts that ZIP can read the included secrets |
| Restore state | The server replaces the state file in stateful mode. The browser merges returned data into its own state |
| Restore config | Flask returns a filtered copy. The storage route itself does not replace the server configuration |

The browser saves config and state as separate AES-256 ZIP uploads using one password. They can succeed independently. Profile names retain only ASCII letters, digits and underscores, falling back to `User`. A matching name overwrites the corresponding archive.

A request with `which="state"` attempts to create a shared link even during ordinary browser **Save to Dropbox**. **Share to Dropbox** displays the QR. Treat both the QR and the returned authority XML as credentials because they contain the link and password.

## Authentication and Request Controls

| Control | Default | Behavior |
|---|---|---|
| Bind interface | `127.0.0.1:8888` | Flask is loopback-only unless explicitly reconfigured |
| TLS | Enabled | Creates/uses a local certificate unless `--no-ssl` is passed |
| Bearer authentication | Disabled when token is empty | `WIKIORACLE_API_TOKEN` protects non-public endpoints |
| CSRF header | Required | Every POST must include `X-Requested-With: WikiOracle` |
| CORS | Local HTTPS origins | Headers are emitted only for an allowlisted origin |
| Rate limiting | 30 RPM for chat; 120 RPM default | In-process sliding window keyed by IP and path |
| Input length | 50,000 characters | Oversized chat messages are rejected |
| Request/state size | 20,000,000 bytes | Flask request cap and state-file guard |
| Prompt-injection guard | Enabled | `guard_input()` rejects detected injection patterns before provider calls |

Public or multi-user deployments should place WikiOracle behind an authenticated reverse proxy, isolate state/config per user, set a bearer token and explicit session secret, use a valid TLS certificate, and narrow both CORS and outbound URL allowlists.

## Reverse Proxy and Provider Isolation

A deployment can terminate TLS at a reverse proxy and forward the configured WikiOracle route prefix to Flask on loopback. Local NanoChat (port 8000 by default) and BasicModel (port 8001 by default) remain direct Flask-to-provider dependencies and should not be exposed merely because the browser UI is public.

The same route prefix must be configured consistently in the proxy, Flask (`--url-prefix` or `WIKIORACLE_URL_PREFIX`), browser base URL, and CLI/OpenClaw clients.

## Browser Content Security

WikiOracle renders a constrained XHTML/HTML surface. The browser applies multiple defenses.

| Layer | Current control |
|---|---|
| Content Security Policy | Self-only scripts/styles/connections; data images; no objects, framing, external base, or form targets |
| Sanitization | DOMPurify-based `sanitizeHtml()` plus XHTML validation/repair |
| User input | Escaped before optimistic rendering |
| Plain-text labels | Tag stripping/escaping for titles, tooltips, and status text |
| Static assets | Only allowlisted extensions under the resolved `client/` directory |

Residual risk remains because model and TruthSet content is rendered and also reused in prompts. Malicious but non-script markup can imitate interface elements, and hostile truth content can attempt prompt injection. CSP limits code execution; it does not determine whether rendered claims are honest.

## File-System Safety

| Control | Behavior |
|---|---|
| State symlinks | Rejected by default (`WIKIORACLE_REJECT_SYMLINKS=true`) |
| State writes | Temporary file, flush, `fsync`, atomic replacement |
| Config writes | Atomic replacement with owner-only `0600` permissions |
| Imports | Stateful startup scans adjacent `llm_*.xml` and `llm_*.json` by default and renames processed files. Explicit CLI merge leaves input names unchanged |
| Dynamic API-key files | Restricted to `~/.wikioracle/keys`; symlinks and traversal are rejected |
| Authority fetching | Top-level authority imports use URL checks, bounded reads, an entry cap and a refresh cache. Nested authorities are skipped |

## Operational Checklist

| Deployment | Minimum posture |
|---|---|
| Local single-user | Keep loopback bind, use TLS, protect local state/config/browser profile, and do not share raw credentials |
| LAN | Valid TLS, bearer token, explicit allowed origins, strong session secret, per-user state separation |
| Public stateless | Reverse-proxy authentication, no config writes, strict outbound allowlist, no client keys unless browser exposure is accepted, provider-retention review |
| Dropbox sharing | Strong unique archive password; share authority QR only with intended recipients; revoke Dropbox links when no longer needed |
