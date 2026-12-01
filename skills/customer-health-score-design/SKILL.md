---
name: customer-health-score-design
description: "Use when you need to design or rebuild a customer health score from usage, relationship and commercial signals and prove it against past renewal and churn outcomes. It produces a documented model with inputs, weights, thresholds and an agreed action for each band."
license: MIT
metadata:
  title: "Customer Health Score Design"
  category: "customer-success"
  author: "noah"
  summary: "Design a customer health score from usage, relationship and commercial signals, then validate it against past outcomes."
  tags: "health score, retention, signals, customer success"
  version: "1.0"
  updated: "2026-11-29"
---
# Customer Health Score Design

## When to use

- You are building a first health score and the current view of account health rests on gut feel or individual opinion.
- Green accounts keep churning, or red accounts keep renewing, and the team has stopped trusting the score.
- A product, pricing or segment change means the existing signals may no longer mean what they used to.
- Leadership wants one agreed definition of healthy, at risk and critical that every manager applies the same way.
- You need to document the model so a new CS operations owner can maintain it.

This skill defines the scoring model and proves it against history. It is not the periodic review of individual accounts for churn risk. That review uses the score this skill produces.

## What you need

Ask for these before drafting anything:

1. **A list of accounts from past renewal cycles**, each marked renewed, expanded, contracted or churned, with the segment and the date of the decision.
2. **Product usage data** per account over time: active users against licensed users, adoption of the features that deliver the core value, and the direction of change.
3. **Relationship records:** who the sponsor and champion were, how often there was meaningful contact, role changes, and attendance at reviews.
4. **Support and sentiment data:** ticket themes, escalations, incidents, survey responses.
5. **Commercial data:** payment behaviour, discount history, seat reduction requests, contract terms, procurement involvement.
6. **The goals agreed at onboarding** and whether they were reached.
7. **Constraints:** which data can be refreshed automatically, which needs manual entry, and who owns each source.
8. **The current score**, if one exists, with its inputs and thresholds.

If outcome history is thin, say so at the start. The model can still be drafted, but it must be labelled provisional and the validation step becomes a plan rather than a result.

## Process

1. **Define what the score predicts.** Pick one clear target, such as renewal at full value, or renewal without contraction. Write it in a sentence. A score that tries to predict everything predicts nothing well.

2. **Segment first.** Decide whether one model can serve every customer or whether segments need their own. Enterprise, mid-market and self-serve accounts often show risk in different ways, and the buying group differs by segment. Do not assume the user is the budget owner, or the reverse. Start with one model per segment where the data allows it, and merge only if the signals behave alike.

3. **List candidate signals in three families.**
   - Product use: breadth of active users, depth of use of value-driving features, frequency, and direction of change.
   - Relationship depth: sponsor engaged, champion present, several active contacts, attendance at reviews, responsiveness.
   - Commercial status: payment behaviour, contract stage, requests to reduce scope, procurement involvement, signs of budget pressure.

   Add support and outcome signals if the data exists. For each candidate, write its definition, source, refresh method and owner. Drop any signal nobody can reliably keep current.

4. **Compare signals with known outcomes.** For each candidate, look at the accounts that renewed and the accounts that churned. Read the signal as it stood a meaningful period before the decision, not on the day of it. Using data from after the decision leaks the answer into the model. Keep signals where the two groups look clearly different. Discard signals that look the same in both groups, however intuitive they feel.

5. **Check for overlap.** Two signals that always move together count once. Merge them or keep the one that is easier to collect. Also look for signals that are only symptoms of the outcome, such as a cancellation notice, and exclude them because they arrive too late to act on.

6. **Choose the scoring structure.** Keep it explainable. A weighted sum of a handful of signals, each scored on a small scale, is usually enough. Write the weights down with the reason for each one, based on how clearly the signal separated past outcomes. Include trend as an explicit input, since direction often carries as much meaning as level.

7. **Handle missing data deliberately.** Decide what happens when a signal is absent: neutral value, last known value, or a flag that the score is incomplete. Never let a gap quietly read as healthy.

8. **Set the bands.** Place thresholds by testing them against history: where does a cut-off put past churners and past renewers? Name the bands plainly, for example healthy, watch, at risk, critical. Record the trade-off you accepted between catching true risk and raising false alarms.

9. **Attach an action to each band.** For every band define the owner, the first response, the expected timing, and the escalation path. A band with no agreed action is just a colour. Include what moves an account out of a band.

10. **Add overrides.** Allow a manager to override the score with a written reason, and log it. Review overrides regularly, because frequent overrides show a weak model.

11. **Test before rollout.** Back-test on a held-out set of past accounts that were not used to choose the weights. Report, in plain words and with the real figures from the data supplied, which past churners the model would have flagged early and which healthy accounts it would have flagged wrongly. If the test is weak, adjust the model or label it provisional.

12. **Set the review rhythm.** Schedule recalibration after each renewal cycle, a check whenever the product or pricing changes, and a short regular look at data quality. Assign an owner for the model itself.

## Output format

```
## Purpose and target
[what the score predicts, for which segments]

## Signal catalogue
| Signal | Family | Definition | Source | Refresh | Owner | Kept or dropped | Evidence from past outcomes |

## Scoring model
| Signal | Scale | Weight | Reason for weight |
Missing-data rule:
Trend treatment:

## Bands and thresholds
| Band | Threshold | What it means | Trade-off accepted |

## Playbooks by band
| Band | Owner | First action | Timing | Escalation | Exit condition |

## Validation
Method, held-out set, hits, false alarms, known weaknesses.

## Overrides and governance
[who can override, logging, review cadence]

## Review schedule
[recalibration triggers and owner]

## Open questions
[data gaps, assumptions to confirm]
```

## Quality checklist

- The target outcome is one stated sentence.
- Segments were considered, and the choice to split or combine is explained.
- Every kept signal has a definition, a source, a refresh method and an owner.
- Each kept signal was compared with real renewal and churn history, and the evidence is recorded.
- Signals were read from before the decision date, not after it.
- Overlapping signals were merged and late symptoms excluded.
- Weights have written reasons, and the structure can be explained to a non-analyst.
- Missing data has a defined rule that never reads as healthy by default.
- Thresholds were tested against history and the trade-off is stated.
- Every band has an owner, a first action, timing and an exit condition.
- Overrides are allowed, logged and reviewed.
- Validation used accounts not used to build the model, or the model is clearly labelled provisional.
- A recalibration schedule and a model owner are named.

## Common mistakes

- **Building from intuition and calling it validated.** If no signal was compared with outcomes, say the model is a hypothesis.
- **Leaking the answer.** Using data captured after a customer decided makes the model look convincing and useless.
- **Too many signals.** A long list hides which inputs matter and makes the score hard to trust or debug.
- **Counting usage volume alone.** Logins can look fine while the team that bought the product has moved away. Measure the use that delivers the promised value.
- **Ignoring the buying group.** A friendly daily user does not offset silence from the person who owns the budget in a larger account.
- **Treating gaps as green.** Missing data should lower confidence, not raise the score.
- **Bands without playbooks.** Colours alone change nothing. Every band needs an action and an owner.
- **Set and forget.** Products, pricing and customers change. A score never recalibrated drifts until nobody believes it.
- **Hiding overrides.** Silent adjustments erode trust. Log them and learn from them.
- **Overselling certainty.** Present the score as a prioritisation aid with known limits, not a prediction.

## Example prompts

- "Here is a list of accounts that renewed and churned over recent cycles, with usage and contact data. Design a health score and show which signals separate the two groups."
- "Our health score shows green for accounts that then churned. Audit the inputs and weights, and propose a corrected model with a back-test plan."
- "Write the playbook for each band of our health score, with owners, first actions and exit conditions."
- "We are splitting our customer base into enterprise and self-serve. Should each have its own health model? Draft both and explain the differences."
- "Draft the governance document for our health score: override rules, review schedule, data owners and recalibration triggers."
