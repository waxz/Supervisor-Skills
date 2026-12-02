# Rebuttal Guidance Completeness Checklist

Check each item before telling the user the guidance is complete.

## Completeness Review

| # | Check | Pass |
|---|--------|------|
| 1 | Every W/Q in the user's input has a corresponding guidance block | ☐ |
| 2 | Every concern has a type label | ☐ |
| 3 | The matched mindset cluster and confidence are stated | ☐ |
| 4 | Recommended strategy dimensions are listed for every concern | ☐ |
| 5 | No experiment numbers are fabricated (data not verified against the paper are marked [TO VERIFY]) | ☐ |
| 6 | Clarification requests are distinguished from requests needing new experiments | ☐ |
| 7 | Defensive wording is flagged in the tone guidance | ☐ |
| 8 | Overpromising risk is flagged for items with a high `overpromise_risk` | ☐ |

## Tone Red Lines (Must Be Flagged in Guidance)

- "You misunderstood / You missed / This is trivial": hostile; rephrase.
- "Significantly / clearly / undoubtedly": empty without supporting numbers.
- "We will fully address in future work": evasive if there is no action now.
- Excessive apologies ("We sincerely apologize for..."): weakens the argument.

## Special Guidance for Reviewers with Low Openness

If the matched mindset's **historical score-improvement rate is < 15%** (see `mindset-library.md`):

- Tell the user that text alone has limited persuasive potential; prioritize one decisive new experiment.
- Set a realistic goal: clarify the central misunderstanding and provide one minimal, credible piece of new evidence.
- Do not encourage an excessively long rebuttal; concise and forceful is better than exhaustive.

## Common Failure Modes

| Failure mode | Example | Correction |
|---------|------|---------|
| Overlong clarification | Five paragraphs explaining an `evidence_gap` without new data | Compress to two sentences and point to new results |
| Conceding everything | Excessively narrowing the claim for a `scope_claim` | Immediately explain why the contribution still holds within the narrower scope |
| Avoiding novelty | Answering "the contribution is not novel enough" with "our method is more practical" | Give specific technical differences from the closest related work |
| Ignoring Questions | Treating a Q like a W and answering with a lengthy defense | A Q usually needs only 2–3 sentences and a pointer |
