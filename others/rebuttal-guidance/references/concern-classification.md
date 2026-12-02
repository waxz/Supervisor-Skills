# Concern Classification

Classify each Weakness / Question before choosing a response strategy.

## Classification Table

| Type | Signals (reviewer's wording) | Priority strategy dimensions | Recommended template |
|------|----------------------|-------------|---------|
| **misunderstanding** | "seems," "unclear whether," or a clear contradiction with the paper | clarification_quality + paper_grounding | Template A |
| **evidence_gap** | "more experiments," "ablation," "only one dataset" | new_experiment_strength + specific_evidence | Template B |
| **novelty** | "incremental," "similar to X," "limited contribution" | specific_evidence + differentiation; use controlled_concession if needed | A or C |
| **baseline_fairness** | "unfair comparison," "weak baseline," "missing SOTA" | Add comparative experiments + explain the experimental protocol | Template B |
| **scope_claim** | "overclaim," "overstated," "not supported by evidence" | Narrow the claim through controlled_concession | Template C |
| **writing_clarity** | "hard to follow," "notation," "organization" | Revise wording + give an example + cite the paper | Template A |
| **theory** | "proof," "assumption," "bound," "convergence" | Point to equations/proofs or acknowledge limitations | A or C |
| **efficiency** | "complexity," "scalability," "overhead" | Complexity analysis + measured latency | Template B |
| **other** | Does not clearly match the above | Restate the concern, then classify it again | Depends on the concern |

## Differences in Handling Weaknesses and Questions

| | Weakness | Question |
|--|----------|----------|
| Reviewer mindset | "There is a flaw here" | "I did not understand / please confirm" |
| Response focus | Evidence + revisions when needed | Brief answer + section/table pointer |
| Common mistake | Explaining without taking action | Apologizing excessively |

## Quick Keyword Classification

```
novelty:     novel, contribution, incremental, original, marginal
experiments: experiment, baseline, ablation, dataset, evaluation
writing:     clarity, unclear, confusing, notation, presentation
theory:      proof, theorem, assumption, bound, convergence
efficiency:  scalable, complexity, computation, overhead, efficient
scope:       limitation, generalize, broader, overclaim, overstated
```

## Handling Compound Concerns

If a W contains both novelty and an evidence gap, split it into two sub-concerns and assign a strategy to each.
Address **the reviewer's highest-priority concern** first (usually the one in the opening paragraph).
