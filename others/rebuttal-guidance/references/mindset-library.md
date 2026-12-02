# Reviewer Mindset Library (Skill Snapshot)

## Table of Contents

- [Cluster 3: Precise Constructive](#cluster-3)
- [Cluster 4: Mild Skeptic](#cluster-4)
- [Cluster 0: Authoritative Negativist](#cluster-0)
- [Cluster 5: Harsh Dismissive](#cluster-5)
- [Cluster 1: Gentle Constructive](#cluster-1)
- [Cluster 2: Concise Affirmative](#cluster-2)

> Auto-generated from `data/behavior/mindset_library.json`.

Model: `behavior_space_kmeans_llm`; six reviewer mindset clusters.

---

## Cluster 3: Precise Constructive

**Profile**: These reviewers focus on whether the paper is actionable and sufficiently detailed. They offer clear, practical suggestions and cite specific literature or methods. Their criticism is moderately severe but highly constructive; they are relatively persuadable and aim to help improve the paper rather than reject the work.

| Metric | Value |
|------|-----|
| Share of sample | 9.5% (95 reviews) |
| Historical score-improvement rate | 36.1% |
| Acceptance rate | 43.2% |
| Successful rebuttal samples | 44 |

### Signals

- Point out missing specifics such as parameter values, equation forms, or implementation steps.
- Cite specific literature or methods to identify conflicts or shortcomings in prior work.
- Offer explicit revision suggestions, such as asking for clarification or a concrete formulation.

### Top rule differences

- **Explicit revision commitments**: 65.9% successful vs. 81.8% unsuccessful (Δ -15.9)
- **Direct quotation / point-by-point response**: 77.3% vs. 66.7% (Δ +10.6)
- **New experiments / results**: 61.4% vs. 51.5% (Δ +9.9)

### Strategy-vector effects (Cohen's d)

**Higher in successful rebuttals:**
- `structure_quality`: successful mean 4.614 / unsuccessful mean 3.157 (d=1.107)
- `paper_grounding`: successful mean 4.386 / unsuccessful mean 2.98 (d=1.074)
- `clarification_quality`: successful mean 4.636 / unsuccessful mean 3.235 (d=1.07)

**Higher in unsuccessful rebuttals (risk dimensions):**
- `vague_future_work`: successful mean 1.386 / unsuccessful mean 2.333 (d=-0.727)
- `overpromise_risk`: successful mean 1.295 / unsuccessful mean 1.745 (d=-0.432)

### Success patterns (LLM-derived)

- **Structured, direct responses**: Address each weakness with a numbered point or heading, quote the concern, and provide a specific explanation or evidence instead of a generic response.
- **Concrete evidence grounded in the paper**: Use new experiments, figures, or quantitative results, and cite relevant sections or figures.
- **Confident but restrained tone**: Be positive and confident without becoming defensive or overpromising. When acknowledging limitations, state what has already changed.
- **Controlled concessions and commitments**: Acknowledge limitations while identifying concrete improvements or next steps; avoid vague promises about future work.

### Failure patterns (LLM-derived)

- **Vague future-work promises**: Refer to future work or plans without concrete action or evidence, making the response seem insufficient or evasive.
- **Overpromising or generalities**: Promise too many improvements without a specific plan or evidence, or rely on broad statements that seem unrealistic.
- **Long, unstructured explanations**: Write at length without directly addressing the reviewer's specific concern, making key information hard to find.
- **Overexplaining or avoiding the core issue**: Give lengthy theoretical explanations without new evidence or a direct acknowledgment of limitations.

### Key strategy

Respond point by point with concrete evidence and a confident, restrained tone.

---

## Cluster 4: Mild Skeptic

**Profile**: These reviewers are mild in tone but provide few concrete or constructive suggestions. They tend to express confusion or note apparent omissions rather than analyze the work deeply or propose actionable changes. They may be neutral or slightly negative, but avoid strong rejection and often leave concerns vague.

| Metric | Value |
|------|-----|
| Share of sample | 20.5% (205 reviews) |
| Historical score-improvement rate | 18.7% |
| Acceptance rate | 47.3% |
| Successful rebuttal samples | 99 |

### Signals

- Open with vague concerns such as "I am confused" or "If I'm understanding correctly."
- Identify a problem without proposing a concrete revision or alternative.
- Keep comments brief, with little technical analysis of the method or results.

### Top rule differences

- **Moderate acknowledgment**: 54.5% successful vs. 66.2% unsuccessful (Δ -11.7)
- **Clarification**: 53.5% vs. 64.6% (Δ -11.1)
- **Explicit revision commitments**: 59.6% vs. 49.2% (Δ +10.4)

### Strategy-vector effects (Cohen's d)

**Higher in successful rebuttals:**
- `tone_confidence`: successful mean 4.535 / unsuccessful mean 3.0 (d=1.246)
- `direct_address`: successful mean 4.515 / unsuccessful mean 3.048 (d=1.116)
- `clarification_quality`: successful mean 4.404 / unsuccessful mean 2.943 (d=1.148)

**Higher in unsuccessful rebuttals (risk dimensions):**
- `vague_future_work`: successful mean 1.616 / unsuccessful mean 2.543 (d=-0.687)
- `overpromise_risk`: successful mean 1.404 / unsuccessful mean 2.219 (d=-0.685)

### Success patterns (LLM-derived)

- **Confident, direct responses**: Address the concern confidently without hedging or excessive apologies, showing command of the work.
- **Clear clarification grounded in the paper**: Clarify the issue specifically and cite the manuscript, figures, appendices, or experimental evidence.
- **Controlled concessions with concrete evidence**: Acknowledge a limitation while immediately balancing it with data, analysis, or a feasible improvement.

### Failure patterns (LLM-derived)

- **Excessive concessions and vague future work**: Repeatedly acknowledge shortcomings without a concrete remedy, or make vague future promises that suggest little confidence or action.
- **Long explanations without focus**: Spend too much space clarifying background rather than directly resolving the concern.
- **Clarification without grounding in the paper**: Provide extensive explanations without citing specific tables, appendices, or other evidence.

### Key strategy

Respond confidently and directly, ground the answer in the paper, and make controlled concessions without vague promises.

---

## Cluster 0: Authoritative Negativist

**Profile**: These reviewers are confident and demanding. They directly identify shortcomings, often citing specific literature or technical details to support a negative assessment. Their writing is concise, sometimes in lists or short sentences. They focus on flaws and limitations and are not easily persuaded by unsupported explanations.

| Metric | Value |
|------|-----|
| Share of sample | 20.4% (204 reviews) |
| Historical score-improvement rate | 14.7% |
| Acceptance rate | 27.9% |
| Successful rebuttal samples | 62 |

### Signals

- List criticisms in short statements, such as "Unclear text encoder."
- Cite specific literature or technical details to challenge the contribution, such as "has been studied in [1]."
- State directly that claims are too strong or unsupported.

### Top rule differences

- **Explicit revision commitments**: 51.6% successful vs. 66.2% unsuccessful (Δ -14.6)
- **Direct quotation / point-by-point response**: 72.6% vs. 58.8% (Δ +13.8)
- **New experiments / results**: 46.8% vs. 40.0% (Δ +6.8)

### Strategy-vector effects (Cohen's d)

**Higher in successful rebuttals:**
- `clarification_quality`: successful mean 4.419 / unsuccessful mean 2.794 (d=1.198)
- `direct_address`: successful mean 4.613 / unsuccessful mean 3.0 (d=1.112)
- `tone_confidence`: successful mean 4.452 / unsuccessful mean 2.858 (d=1.177)

**Higher in unsuccessful rebuttals (risk dimensions):**
- `vague_future_work`: successful mean 1.419 / unsuccessful mean 2.603 (d=-0.801)
- `overpromise_risk`: successful mean 1.323 / unsuccessful mean 2.333 (d=-0.767)

### Success patterns (LLM-derived)

- **Confident, direct responses**: Address each specific concern plainly, avoiding evasion and vague language.
- **Strong clarification grounded in the paper**: Provide a clear, substantive explanation tied to the manuscript, theoretical basis, or supplementary experiments.
- **Controlled concessions with concrete evidence**: Acknowledge valid points while supporting the central contribution with data, analysis, or new evidence.

### Failure patterns (LLM-derived)

- **Vague future work or overpromising**: Respond to criticism with unsupported future plans or exaggerated commitments instead of immediate evidence.
- **Dismissive or defensive replies**: Minimize a specific criticism or argue defensively, for example by saying a bug does not affect results or that the work does not aim for state of the art.
- **Weak novelty defense**: Assert that the method is different without providing a concrete comparison or evidence.

### Key strategy

Respond confidently and directly, support claims with the paper and concrete evidence, and avoid vague promises.

---

## Cluster 5: Harsh Dismissive

**Profile**: These reviewers assess papers in a harsh, negative tone. Their criticism is severe but not very constructive, and they rarely offer actionable suggestions or are persuaded by author responses. They focus on visible flaws such as writing quality, misleading motivation, or method limitations, often with few technical details.

| Metric | Value |
|------|-----|
| Share of sample | 9.8% (98 reviews) |
| Historical score-improvement rate | 13.8% |
| Acceptance rate | 27.6% |
| Successful rebuttal samples | 30 |

### Signals

- Use strong negative terms such as "not well-written," "misleading," or "limited."
- Criticize without suggesting specific improvements.
- Write briefly and directly, often using short sentences or lists.

### Top rule differences

- **New experiments / results**: 60.0% successful vs. 34.3% unsuccessful (Δ +25.7)
- **Explicit revision commitments**: 43.3% vs. 60.0% (Δ -16.7)
- **Clarification**: 63.3% vs. 77.1% (Δ -13.8)

### Strategy-vector effects (Cohen's d)

**Higher in successful rebuttals:**
- `direct_address`: successful mean 4.5 / unsuccessful mean 2.691 (d=1.241)
- `tone_confidence`: successful mean 4.4 / unsuccessful mean 2.603 (d=1.307)
- `clarification_quality`: successful mean 4.333 / unsuccessful mean 2.588 (d=1.212)

**Higher in unsuccessful rebuttals (risk dimensions):**
- `vague_future_work`: successful mean 1.433 / unsuccessful mean 2.574 (d=-0.721)
- `overpromise_risk`: successful mean 1.533 / unsuccessful mean 2.309 (d=-0.551)

### Success patterns (LLM-derived)

- **Confident, direct responses**: Address the criticism and show a deep understanding of the work without avoiding the core issue.
- **Concrete evidence**: Provide new experiments, quantitative results, or specific data rather than relying only on explanations or promises.
- **Clear structure**: Organize the response with headings or bullets and clarify each criticism.
- **Controlled concessions**: Acknowledge shortcomings while immediately emphasizing the contribution or an improvement.

### Failure patterns (LLM-derived)

- **Vague future-work promises**: Replace current evidence with generic promises to address the issue in future work.
- **Overpromising**: Exaggerate the method's capabilities or promise unrealistic results, further eroding trust.
- **Excessive concessions and self-undermining**: Accept criticism too readily or substantially weaken terminology and framing, making the contribution seem less credible.

### Key strategy

Respond confidently and directly, using concrete evidence instead of vague promises.

---

## Cluster 1: Gentle Constructive

**Profile**: These reviewers want to help improve the paper rather than attack its flaws. Their tone is gentle and specific, and they often phrase suggestions as questions. They care about actionable details, the contribution, and baselines, and are relatively easy to persuade.

| Metric | Value |
|------|-----|
| Share of sample | 34.5% (345 reviews) |
| Historical score-improvement rate | 13.4% |
| Acceptance rate | 50.4% |
| Successful rebuttal samples | 177 |

### Signals

- Use gentle questions such as "It would be helpful if..." or "Is this still true...?"
- Clearly organize comments into sections such as "Strengths" and "Questions," often opening positively.
- Make specific, actionable requests, such as adding a task or analysis, rather than offering generic criticism.

### Top rule differences

- **New experiments / results**: 56.5% successful vs. 46.6% unsuccessful (Δ +9.9)
- **Clarification**: 60.5% vs. 68.6% (Δ -8.1)
- **Moderate acknowledgment**: 54.2% vs. 61.0% (Δ -6.8)

### Strategy-vector effects (Cohen's d)

**Higher in successful rebuttals:**
- `tone_confidence`: successful mean 4.593 / unsuccessful mean 3.398 (d=1.036)
- `direct_address`: successful mean 4.689 / unsuccessful mean 3.512 (d=0.985)
- `clarification_quality`: successful mean 4.492 / unsuccessful mean 3.349 (d=0.963)

**Higher in unsuccessful rebuttals (risk dimensions):**
- `overpromise_risk`: successful mean 1.35 / unsuccessful mean 2.018 (d=-0.637)
- `vague_future_work`: successful mean 1.542 / unsuccessful mean 2.157 (d=-0.51)

### Success patterns (LLM-derived)

- **Confident, direct responses**: Address every specific question without hedging, evasion, or excessive apologies.
- **Concrete evidence**: Use new experiments, quantitative results, data, or specific citations from the paper.
- **Controlled concessions**: Acknowledge valid points or limitations while explaining the authors' position, contribution, or existing evidence.
- **Clear, structured clarification**: Use headings, numbering, or paragraphs and cite relevant sections or tables.

### Failure patterns (LLM-derived)

- **Overpromising**: Promise extensive future work or improvements that cannot be verified now without concrete actions.
- **Vague future work**: Substitute unclear plans, such as "will be explored," for a direct answer to the concern.
- **Unconfident defensiveness**: Hedge or apologize excessively, or fail to address the specific question directly.

### Key strategy

Respond confidently with concrete evidence and avoid empty promises.

---

## Cluster 2: Concise Affirmative

**Profile**: These reviewers tend to give brief, broadly positive assessments with little detail or actionable advice. They may believe the paper is already adequate or may not have reviewed it deeply, so their feedback is general.

| Metric | Value |
|------|-----|
| Share of sample | 5.3% (53 reviews) |
| Historical score-improvement rate | None% |
| Acceptance rate | 52.8% |
| Successful rebuttal samples | 27 |

### Signals

- Comments are very short, often only one or two sentences.
- Use broad positive words such as "rigorous," "strong," or "good" without specific support.
- Do not identify concrete problems or improvements.

### Top rule differences

- **New experiments / results**: 48.1% successful vs. 65.0% unsuccessful (Δ -16.9)
- **Clarification**: 59.3% vs. 75.0% (Δ -15.7)
- **Explicit revision commitments**: 74.1% vs. 60.0% (Δ +14.1)

### Strategy-vector effects (Cohen's d)

**Higher in successful rebuttals:**
- `tone_confidence`: successful mean 4.731 / unsuccessful mean 3.44 (d=1.136)
- `clarification_quality`: successful mean 4.654 / unsuccessful mean 3.48 (d=1.043)
- `direct_address`: successful mean 4.808 / unsuccessful mean 3.64 (d=1.008)

**Higher in unsuccessful rebuttals (risk dimensions):**
- `overpromise_risk`: successful mean 1.154 / unsuccessful mean 1.6 (d=-0.646)
- `vague_future_work`: successful mean 1.423 / unsuccessful mean 1.64 (d=-0.24)

### Success patterns (LLM-derived)

- **Confident, direct responses**: Answer each question positively and clearly, avoiding ambiguity and defensiveness.
- **High-quality clarification**: Give a clear, evidence-based explanation grounded in the paper or cited literature, rather than relying only on new experiments.
- **Controlled concessions**: Acknowledge limitations while stating concrete improvements or plans without weakening the central contribution.
- **Grounding in the paper**: Cite specific sections, figures, tables, or revision locations.
- **Structured responses**: Use numbering or paragraphs so each answer is easy to follow.

### Failure patterns (LLM-derived)

- **Overpromising**: Promise open-source code or many experiments without providing concrete evidence in the rebuttal.
- **Vague future work**: Defer key concerns to future research instead of addressing them directly.
- **Unfocused new experiments**: Add experiments that do not resolve the central concern, making the response seem redundant or off-topic.
- **Defensive debate**: Argue over terminology or definitions instead of resolving the substantive issue.

### Key strategy

Respond confidently, clarify with evidence, make controlled concessions, and avoid overpromising.

---
