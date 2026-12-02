# Reviewer Mindset Identification Heuristics

Score each signal in the review from 1 (low) to 5 (high), then compare the scores with the mindset-cluster profiles.

## Behavioral Signal Scoring

| Signal | High (5): typical wording | Low (1): typical wording |
|------|----------------|----------------|
| **Openness** | "willing to raise," "if addressed," "open to" | "reject," "not convincing," "final decision" |
| **Severity** | "fundamental flaw," "fatal issue," "strong reject" | "minor concern," "small issue" |
| **Constructiveness** | "I suggest," "would strengthen if," "recommend adding" | Pure rejection with no path to improvement |
| **Specificity** | Cites Table 2, Sec. 3, or equation numbers | "overall not convincing," with no specific reference |
| **Skepticism** | "not convinced," "insufficient evidence," "doubtful" | Neutral wording without expressed doubt |
| **Harshness** | "reject," "misleading," "wrong," "unacceptable" | Polite, tactful wording |
| **Actionability** | "add experiment," "compare to X," "ablation needed" | No actionable suggestions |

## Six Mindsets at a Glance (Current Data-Driven Six-Cluster Version)

| Mindset | Typical signal combination | Reference score-improvement rate | Core response strategy |
|------|-------------|-----------|-------------|
| **Precise Constructive** | High constructiveness + specificity + actionability | ~36% | Respond point by point and cite specific locations in the paper |
| **Mild Skeptic** | Low severity + low actionability; vague wording | ~19% | Resolve confusion directly and confidently without overexplaining |
| **Experiment-Oriented** | Repeated evidence-gap concerns and requests for comparisons | See mindset-library | Add experiments or explain why existing results are sufficient |
| **Highly Skeptical and Harsh** | High skepticism + severity + low scores | ~7–15% | Prioritize hard evidence, narrow claims, and accept limitations |
| **Strongly Critical, Many Concerns** | High harshness + multiple concerns + long review | ~12% | Add experiments, cite the paper directly, and make explicit commitments |
| **Other** | No clear match | - | Identify the single most prominent signal first |

See [mindset-library.md](mindset-library.md) for detailed statistics (score-improvement rates and Cohen's d effects).

## Matching Process

1. Score 5–7 signals and record the exact review phrase that triggered each score.
2. Compare the signal combination with the table above and select the closest mindset.
3. If two mindsets are close, label them **primary + secondary**.
4. Confidence: **high** when three or more signals align; **low** when the review is very short or generic.

## How Confidence Affects the Output

| Confidence | Action |
|--------|------|
| High | Directly use the mindset's `success_patterns` to guide the strategy |
| Medium | List primary + secondary mindsets and explain how their strategies differ |
| Low | Emphasize general strategies and state that the mindset classification is uncertain |
