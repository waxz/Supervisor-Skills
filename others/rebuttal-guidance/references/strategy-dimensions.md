# Rebuttal Strategy Dimensions (Y Vector)

Ten strategy dimensions derived from historical successful and unsuccessful rebuttals, scored from 1 to 5.
**overpromise_risk** and **vague_future_work** are risk dimensions; higher scores are more dangerous.

## Overview of the Ten Dimensions

| Dimension | Meaning | Writing guidance |
|------|------|---------|
| **direct_address** | Address the core of each concern directly | Give each W/Q its own heading; do not merge |
| **specific_evidence** | Use numbers, figures, and comparative results | Do not say "significantly improve" without supporting numbers |
| **new_experiment_strength** | Make new experiments directly answer the concern | Explain how the new experiment relates to the main conclusion |
| **clarification_quality** | Clarify misunderstandings and point to the paper | Use 2–4 sentences and cite a section or table |
| **controlled_concession** | Acknowledge valid limitations without conceding too much | Immediately follow a concession with an improvement or narrower scope |
| **structure_quality** | Organize W/Q responses so reviewers can follow them | Use headings and numbered lists |
| **tone_confidence** | Be confident and respectful, not defensive | Avoid defensive phrases such as "you misunderstood" |
| **paper_grounding** | Anchor claims to specific locations in the paper or appendix | Do not introduce claims absent from the paper |
| **overpromise_risk** ↓ | Make deliverable commitments without overpromising | Avoid unrealistic phrases such as "fully solve" |
| **vague_future_work** ↓ | Address concerns when possible instead of deferring them | Deferring to future work can signal evasion |

## Prioritizing Dimensions for a Reviewer Mindset

After matching a mindset, read its cluster in `mindset-library.md`:

1. **Top 3 rule differences**: The three largest differences between successful and unsuccessful groups (positive values mean higher in successful responses).
2. **Cohen's d effect**: d > 0.8 indicates strong discriminatory power for that mindset.
3. **success_patterns / failure_patterns**: Concrete strategies derived by the LLM.

Strengthen dimensions with positive differences and be cautious with negative-difference dimensions; higher values in unsuccessful responses may indicate overcorrection.

## Effective Strategy Combinations (Interaction Effects)

Data analysis found that these dimensions work together, with higher combined scores associated with greater success:

- `direct_address` + `specific_evidence`: direct response + concrete evidence, the core combination
- `specific_evidence` + `paper_grounding`: evidence anchored in the paper for maximum credibility
- `new_experiment_strength` + `specific_evidence`: pair new experiments with concrete numbers
- `tone_confidence` + low `overpromise_risk`: confident without exaggerating

## Per-Concern Strategy Annotation Format

```
R1.W2 → Prioritize: specific_evidence, paper_grounding, clarification_quality
         Avoid: high overpromise_risk, vague_future_work
```
