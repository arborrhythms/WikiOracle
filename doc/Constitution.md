# WikiOracle Constitution

## Preamble

This charter sets design and governance goals. [Implementation](Implementation.md) describes current behavior. The shared corpus still merges one score per ID. Perspective-specific dispute records, automatic anonymity and fully reversible learning remain goals.

WikiOracle borrows Wikipedia’s expectation that contributors can challenge a claim, inspect its provenance and revise it. Independent communities should be able to share evidence without surrendering control of their sources.

## Core Commitments

The project aims to increase collective agency, represent the concerns of all creatures and preserve truth as a shared resource.

| Principle                          | Implication                                                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Truthfulness over fluency          | Prefer grounded, falsifiable, uncertain, or incomplete answers over smooth, unsupported ones.              |
| Truth is not consensus             | A single, averaged narrative is not the goal. The system must preserve real disagreement where it exists.  |
| Plural points of view              | Support multiple POVs, each with its own trust map and standards of evidence.                              |
| Transparency by default            | Claims, confidence, provenance, and update rationales must be inspectable and reproducible.                |
| Reversibility and accountability   | High-impact changes must be attributable, testable, and reversible.                                        |
| Public benefit and anti-capture    | No single actor (company, state, foundation, or maintainer group) becomes the epistemic root for others.   |

## Truth Primitives

The [six primitives](WikiOracle.md) make the basis for a conclusion visible. Contributors should distinguish feelings from claims, cite references, expose logical dependencies and identify consulted providers and authorities. An unsupported intuition should remain recognizable as such. See [Truth](Truth.md).

## Plurality, Dispute, and Minority Preservation

| Rule                          | Mechanism                                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| POV-conditioned conclusions   | Present conclusions conditioned on the selected POV / trust map.                                       |
| Overlaps are valuable         | When independent POVs converge on a claim, surface the agreement explicitly as a robustness signal.    |
| Disputes stay visible         | Where serious disagreement exists, represent the dispute rather than smoothing it away.                |
| Minority protection           | Evidence-supported minority viewpoints must not be excluded by majority preference or convenience.     |

## Independence From Any Single AI Vendor

The same requirements apply to open and proprietary providers.

| Rule                          | Design requirement                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| No provider is privileged     | Data is revocable and belongs to the client.                                                           |
| Providers are evidence sources | Distinguish scored claims from subjective reports.          |
| Replaceability is required    | The system remains operable if any single provider becomes unavailable, hostile, or compromised.       |

## Authority Delegation Must Be Bounded and Secure

Authority entries exist to enable decentralized truth (a network of trust) without collapsing into a single global oracle.

| Constraint                          | Detail                                                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- |
| One hop per import      | Importing an authority must not recursively fetch authorities of authorities.                     |
| Certainty scaling                   | Multiply imported scores by the authority’s signed DoT. A negative value reverses polarity.     |
| Namespaced IDs                      | Imported entries are namespaced to prevent collisions and preserve provenance.                    |
| Explicit source selection           | Users (or POV definitions) explicitly choose which authorities to trust; no implicit global root. |
| Operational safety                  | Limit fetch frequency, response size and allowed URL schemes.           |

## Local-First Data and Auditability

| Tier                          | Posture                                                                                            |
| ----------------------------- | -------------------------------------------------------------------------------------------------- |
| Client-owned Particular State | Default local-first: user conversation state and news live on the user's machine and are portable. |
| Server-owned Universal State  | A shared service should admit only anonymized knowledge. Current filters cannot ensure this.             |

See [Privacy and Security](PrivacyAndSecurity.md).

## Safety as Freedom, Empathy, and Truth

WikiOracle's truthfulness effort must not trade away human welfare or agency:

| Pillar    | Commitment                                                                                                                                                                                |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Freedom   | Increase distributed agency, not centralized leverage. AI must not be used to transgress the freedom of others. Data sovereignty is non-negotiable.                                       |
| Empathy   | Represent the concerns of all creatures, not just the operator. Preserve dignity, minimize harm, and make uncertainty explicit. De-emphasize egocentric optimization that externalizes costs. |
| Truth     | Keep truth auditable and non-proprietary; do not convert epistemic advantage into coercive control. Open data formats, open tests, willingly shared truth. Make surveillance impossible.  |

See [Freedom.md](Freedom.md), [Ethics.md](Ethics.md), and [Truth.md](Truth.md).
