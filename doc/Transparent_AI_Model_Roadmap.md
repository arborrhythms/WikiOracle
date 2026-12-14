# Transparent AI model roadmap

This proposal targets a compact, inspectable model for defensive cybersecurity, child safety and interpretability research. The benchmarks, releases and time budgets below are targets. No scores or release commitments are implied.

## Phase 1. Architecture and open release

- Choose a workstation GPU budget for inference, fine-tuning and inspection. Record peak memory for each task.
- Make it possible to study why the model flags a threat or declines an unsafe request involving a minor.
- Plan to release weights, training code, hyperparameters, curation pipelines and intermediate checkpoints on GitHub and Hugging Face. Checkpoints let researchers trace when a behavior emerges.
- Consider MIT or Apache 2.0 for eligible research artifacts. Resolve scope and upstream rights against the [layered license proposal](ProposedLicense.md) before release.

## Phase 2. Reproducible evaluation

Pin benchmark versions and publish the harness, baseline, denominators and failure cases alongside aggregate results.

| Domain | Proposed evaluation |
|---|---|
| Child safety | Use [KORA Bench](https://korabench.ai/) to examine emotional dependence and educational integrity. Target ages 7–17 and report which ages each test actually covers. KORA lists 26 risks across two benchmarks. Use [CAREBench](https://arxiv.org/abs/2606.29685) for upstream risk recognition and safe redirection |
| Defensive security | Score defensive review and remediation separately from misuse refusals and credential protection. Map applicable controls to [AIUC-1](https://www.aiuc-1.com/), an agent standard |
| Monitorability | Measure how often a human or automated monitor detects impending errors from recorded model activity. Report missed errors and false alarms |

## Phase 3. Research and teaching materials

1. Prepare an arXiv report covering architecture, training, interpretability, results and limitations.
2. Link a reproducible Jupyter, Colab or Docker demo with a 10-minute target.
3. Build a one-hour lab, *Auditing a White-Box Model for Child Safety and Prompt Injection*, with a self-contained assignment and grading guide.

## Phase 4. Independent review

Consider interpretability, safety and open-model workshops at NeurIPS, ICLR and ICML, plus ACM FAccT and USENIX Security. Invite KORA and university safety labs to reproduce evaluations and consider independent leaderboard submissions.

## Release checklist

- [ ] Define target model size and workstation GPU hardware constraints.
- [ ] Select license terms for each release artifact.
- [ ] Set up logging to save intermediate training checkpoints.
- [ ] Run baseline evaluations on KORA Bench, CAREBench and defensive security tasks.
- [ ] Document failure modes and monitorability metrics.
- [ ] Publish code, weights, checkpoints, and data pipeline to GitHub and Hugging Face.
- [ ] Release arXiv technical report paired with a 10-minute demo notebook.
- [ ] Draft and share one university classroom lab module.
- [ ] Submit to targeted workshops and independent safety leaderboards.
