# Proposed License

This proposal does not grant rights or change existing licenses. Check the terms and provenance of each artifact before distribution. The [transparent model roadmap](Transparent_AI_Model_Roadmap.md) considers permissive licensing for a separate research release.

## Four-layer proposal

| Layer | Artifact | Candidate | Rationale and constraint |
|---|---|---|---|
| 1 | WikiOracle engine | [GPLv3](https://opensource.org/license/gpl-3-0) | Preserve source access when covered software is conveyed. Private modifications do not automatically require public release |
| 2 | Human explanations and edited drafts | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Credit contributors and keep shared adaptations available under compatible terms |
| 3 | Eligible truth graphs, relations and exports | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Minimize attribution chains by dedicating rights the contributor controls |
| 3B | Redistributable model weights | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | Encourage reuse and fine-tuning subject to notice requirements and the scope of the patent grant |

The choice for one layer cannot clear third-party rights, privacy restrictions or incompatible upstream terms in another.

## Proposed provenance records

| Record | Fields to retain | Review question |
|---|---|---|
| Training input | Dataset name, source URL, license, ingestion date, transformations, contributor where appropriate | Can another reviewer reproduce the input and verify permission? |
| Raw generated text | Model, timestamp, source terms | Is a CC0 dedication possible for any rights held? |
| Human revision | Editor, revision history, attribution and upstream terms | Which contributions can be offered under CC BY-SA? |

Keep provenance separate from public exports when it could identify a contributor or reveal private training material.
