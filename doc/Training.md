# Training

WikiOracle has two learning mechanisms. A shared XML corpus retains inspectable claims. An optional NanoChat step updates model parameters in memory. A successful corpus merge does not imply a successful optimizer step.

## Online training

The shipped [configuration](Config.md) is stateless with training disabled. To enable the chat pipeline, set `server.stateless` to false and `server.training.enabled` to true on a writable instance. Run a NanoChat service with the extension mounted at `WIKIORACLE_BASE_URL/train`. The ordinary `make nano_start` command starts `scripts.chat_web` without that extension. See [Installation](Installation.md).

### Pipeline

| Order | Operation in `bin/response.py` | Consequence |
|---|---|---|
| 1 | Build the reply and graph, append alpha facts and feelings | These entries participate in the working client state |
| 2 | Resolve references and authorities to facts and provider entries to feelings | Compare raw scores by ID with the **pre-merge** server corpus |
| 3 | Apply the [concrete filter](Freedom.md), log identifiability warnings and apply [symmetry](Ethics.md) when enabled | These checks govern the corpus after comparison. The operator validator currently passes operands through |
| 4 | Merge, trim and replace the corpus file | This happens synchronously before the Flask route saves conversation state |
| 5 | For the `wikioracle` adapter or an external alpha with an extracted fact, queue a daemon thread | The worker preprocesses the prompt messages and answer, then posts to NanoChat. The client need not wait for training |

The dispatch test uses adapter type, so selecting BasicModel under WikiOracle can still target **NanoChat** for training. External prose alone is insufficient. Beta facts alone do not satisfy the external alpha check.

### Degree of Truth

In [state XML](State.md), `DoT` expresses a signed judgment about an entry. The runtime field is `trust`. The training field `degree_of_truth` instead measures **agreement**. For each client entry matching a server ID, take the absolute difference of the stored scores.

```text
d = 1 − mean(abs(server_trust − client_trust))
```

No matches give zero. Logic overlays from inference are outside this calculation. The lookup uses IDs, so matching text under different IDs does not count and unrelated claims sharing an ID can be compared.

| Server | Client | d for this pair | Reading |
|---|---|---|---|
| −1 | −1 | +1 | Both reject the claim |
| 0 | 0 | +1 | Identical uncertainty also counts as agreement |
| +1 | 0 | 0 | Difference of one |
| +1 | −1 | −1 | Opposite judgments |

Both extremes give the same rate scale. The sign alone cannot make gradients cancel. A zero can mean missing context, a difference of one or a balance of disagreements and agreements. A proposed dissonance workflow would ask which perspective applies and keep distinct judgments. The current merge keeps one score per ID.

### Historical interpretation and proposed dissonance handling

The original Hopfield analogy treated agreement and disagreement as opposite attractors. It motivated using both extremes as learning signals. The implemented rate depends on magnitude and warmup depends on step count. Neither establishes an energy function, a stable attractor or a zero-mean gradient.

In a plural corpus, a seven-day creation narrative and a geological timescale could be indexed by their distinct interpretive frames. Before merging, a client could ask whether a claim describes a tradition or makes an empirical prediction. Storing the frame alongside the evidence would preserve the disagreement for inspection.

### Server TruthSet

The default path is `data/truth.xml`. The reader accepts a standalone `<truth>` element or a state wrapper. The writer uses a temporary file and replacement. Conversation history belongs to the separate state file.

```xml
<truth>
  <fact id="mammal" DoT="0.8">Dogs are mammals.</fact>
</truth>
```

- New entries take the submitted score. The merge attaches an author in memory, using `client_id` or a UUIDv5 derived from `client_name`. This is a pseudonym, not proof of identity or a durable audit trail.
- Matching IDs update the existing score by `old + merge_rate × (incoming − old)`, clamped to [−1, +1]. At the default rate 0.1, moving from 0.8 toward −0.2 yields 0.7.
- The merge skips unresolved feelings, providers, references and authorities. Above the default cap of 1,000 entries, the strongest absolute scores survive. A strongly rejected claim can outlast a weakly supported one.
- In debug mode, stateful training can return `server_truth` records with the server ID as `source`. The browser merges these by ID. Treat this as disclosure of shared material.

## Sensation preprocessing

The design distinguishes sensation (input), perception (classification) and cognition (reasoning). `bin/sensation.py` uses sentence patterns inspired by Korzybski’s uses of “is”. It handles questions, hedges, subjective expressions and meta-discourse as feelings before testing the remaining text. Unmatched sentences also default to feelings.

| Detector in priority order | Example |
|---|---|
| Definition | A polygon is defined as a closed plane figure. |
| Existence | There is a dog. |
| Mereological | Water contains hydrogen. |
| Quantity | The box has 3 sides marked. |
| Identity, including simple predication | Socrates is a man. The sky is blue. |

The tagger wraps user text in `<Q>` and other text in `<R>`. Fact markup defaults to `trust="0.5"`. An explicit tagger trust override forces fact tagging. Training agreement does not supply that override.

### Corpus and supervised fine-tuning

Run these commands from the checkout with the shim environment installed. Use distinct output paths. Each input line is a JSON array of role/content messages.

```bash
.venv/bin/python bin/sensation.py tag "Socrates is a man."
.venv/bin/python bin/sensation.py corpus input.jsonl corpus.jsonl
.venv/bin/python bin/sensation.py sft input.jsonl sft.jsonl
```

| Path | Output |
|---|---|
| `corpus` | User and server metadata records, then tagged conversation and extracted truth records |
| `sft` | One tagged message array per retained example, using the online preprocessing function |
| Online worker | Tagged prompt messages and response for one training request |

`preprocess_training_example()` strips recognized feeling blocks and drops messages whose content becomes empty. Question and response wrappers can remain. Classification is heuristic and the worker starts from messages independently of the filtered server corpus. Neither a feeling label nor a rejected corpus entry guarantees that sensitive words disappear from all inputs.

## NanoChat optimizer

`bin/nanochat_ext.py` mounts `POST /train` on NanoChat. Device preference defaults to CPU. `auto` tries CUDA, then MPS, then CPU. The worker can temporarily move its model and return it to the inference device.

### Training flow

1. Require an available pool. Clamp agreement d to [−1, +1] and weight w to [0, 1]. Skip when w is positive and `abs(d) < 1e-6`.
2. Acquire a worker. Encode a beginning token and delimited user and assistant turns. System messages are omitted. Fewer than two tokens gives a no-op.
3. Initialize the application’s anchor snapshot and step counter if needed. Build a fresh AdamW optimizer over nonempty trainable groups. No optimizer momentum carries between requests, but changed weights persist in the running model.
4. Compute next-token cross-entropy over the encoded sequence, backpropagate, clip the global gradient norm (default 1.0) and take one step.
5. Blend toward the fixed anchor, increment the counter and report the pre-update loss and gradient norm. Negative d changes the result key to `gain`. It does **not** reverse the gradient.
6. Release the worker. This route does not write a new checkpoint.

### Parameter groups

| Group           | Base LR | Parameters                                                      |
| --------------- | ------- | --------------------------------------------------------------- |
| `lm_head`       | 0.0027  | Output projection weights (language model head)                 |
| `wte`           | 0.136   | Token embedding weights                                         |
| `value_embeds`  | 0.136   | Value residual stream embeddings                                |
| `resid_lambdas` | 0.005   | Per-layer residual scaling scalars                              |
| `x0_lambdas`    | 0.5     | Skip-connection blending scalars                                |
| `transformer_h` | 0.02    | Remaining trainable parameters, including attention and MLP matrices |

All groups use AdamW. The fresh optimizer avoids carrying momentum between users. A single update can still affect later replies.

### Learning rate and anchoring

For pre-update step count s and midpoint m (default 50), the implementation uses the following formulas.

```text
warmup = 1 / (1 + exp(−0.1 × (s − m)))
rate   = group_rate × (1 − w + w × abs(d)) × warmup
pull   = anchor_decay × w
new    = (1 − pull) × updated + pull × anchor
```

| Weight | Rate before warmup | Pull at default decay 0.001 |
|---|---|---|
| 0 | Full group rate, even at zero agreement | 0 |
| 0.7 | Group rate × (0.3 + 0.7 × abs(d)), subject to the skip rule | 0.0007 |
| 1 | Group rate × abs(d), subject to the skip rule | 0.001 |

Warmup is about 0.0067 at step 0, 0.5 at 50 and 0.9933 at 100. A gradual start, clipping, slow corpus updates and the anchor aim to limit capture by repeated interactions. They cannot guarantee stability or prevent memorization. A fresh process loses the counter, anchor and unsaved updates.

### Recovery limits

Restarting the model service from a known checkpoint discards unsaved updates. Restarting only Flask leaves upstream weights in place. The server corpus is a separate file and requires a separate backup. The Makefile’s `sync_checkpoint_pull` and `sync_checkpoint_push` mirror checkpoint directories with deletion of unmatched destination files. They do not snapshot live optimizer steps.

## Related paths

- BasicModel has a separate [truth-modulated loss](Ethics.md). Its luminosity, universality and falsity terms are outside this optimizer.
- The [OpenClaw bridge](Config.md) invokes `bin/wo`. Its default stateful setting must match the server for the intended conversation contract. It has no independent training loop.
