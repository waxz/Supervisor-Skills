# Response Templates

Three basic templates for different concern types. **This Skill outputs a guidance plan, not final rebuttal text.**

---

## Recommended Overall Structure

```
[Optional: 2–3 sentence opening: thanks + summary of revisions]

**R1.W1** [Heading]
...

**R1.W2** [Heading]
...

**R1.Q1** [Heading]
...
```

---

## Template A: Clarify a Misunderstanding (misunderstanding / writing_clarity)

```
**R?.W?** [Restate the reviewer's concern in one sentence]

Thank you for the comment. It may stem from [specific point of misinterpretation].

**Clarification.** [2–4 sentences explaining the point and referring to Sec. X / Table Y / Appendix Z.]

**Evidence.** [One specific fact or number from the paper.]

[If revised] We have added an explanation in Sec. X (changes are highlighted in blue in the revised version).
```

**Best for**: Reviewers with high constructiveness who respond well to clear explanations.
**Avoid**: Explanations longer than four sentences or that do not point to a specific location in the paper.

---

## Template B: Add Evidence (evidence_gap / baseline_fairness / efficiency)

```
**R?.W?** [Restate the concern]

We agree that [specific missing element] would further strengthen the paper.

**New results.** We added [experiment/analysis]:
- [Metric] on [dataset]: our method X vs. baseline Y
- See Table N / Appendix M

**Conclusion.** [One sentence explaining how this addresses the concern.]
```

**Best for**: Experiment-oriented and strongly skeptical reviewers, who respond most positively to new experiments (significant Cohen's d effect).
**Avoid**: Promising experiments that cannot be completed during the rebuttal period or citing numbers that do not come from actual results.

---

## Template C: Acknowledge a Limitation and Narrow the Scope (scope_claim / novelty / theory)

```
**R?.W?** [Restate the concern]

We acknowledge [specific limitation]. The contribution of this paper is limited to [narrowed scope].

**The contribution still holds.** [In 1–2 sentences, explain why the contribution is valid within the narrower scope.]

**Revision.** [Changes made or additional analysis.]
```

**Best for**: Highly skeptical, harsh reviewers raising scope claims; narrowing the claim can be more effective than arguing.
**Avoid**: Conceding a limitation without explaining why the work remains valuable within its narrower scope.

---

## Output Format for Guidance Blocks

The Agent outputs a guidance plan for each concern, not final rebuttal text:

```
### R1.W2: [Short concern heading]
- **Concern type**: evidence_gap
- **Recommended template**: B
- **Point to acknowledge**: Agree that ImageNet evaluation would strengthen the paper
- **Response angle**: Add high-resolution results (do not fabricate numbers)
- **Evidence to cite**: CIFAR results in paper Table 2; new table (to be added)
- **Tone**: Neutral and confident; avoid defensive wording
- **Avoid**: A long clarification without new numbers
```
