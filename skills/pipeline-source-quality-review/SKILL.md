---
name: pipeline-source-quality-review
description: "Use when reviewing lead and opportunity sources by their downstream results, such as qualified deals, wins and early retention, to decide which sources to grow, repair or retire, and who owns each action."
license: MIT
metadata:
  title: "Pipeline Source Quality Review"
  category: "analytics"
  author: "noah"
  summary: "Compare lead and opportunity sources by what they produce downstream, then decide where to add effort, fix handling or stop spending."
  tags: "pipeline, lead sources, quality, review, channel mix"
  version: "1.0"
  updated: "2026-12-31"
---
# Pipeline Source Quality Review

## When to use

- Budget or headcount is being allocated across channels and the only evidence is lead volume.
- A source produces plenty of leads but sales says the deals never close, or the reverse.
- Preparing a planning cycle, a channel investment review or a quarterly business review.
- Source definitions or tracking changed and you need a clean, shared baseline.
- You suspect some sources look weak only because leads from them are followed up late or poorly.
- Before cutting a program, to confirm the decision rests on outcomes and not on habit.

## What you need

Ask for these before analysing:

1. **Source taxonomy.** The list of sources and channels as currently recorded, with any definition changes and the dates they changed. Include sources that are blank, "other" or manually entered.
2. **Record-level data.** Leads, contacts and opportunities with creation date, source, stage dates, outcome, and owner. A spreadsheet export is fine.
3. **Downstream outcomes.** Qualification status, closed won and closed lost with reasons, deal value, and any early retention signal such as renewal, expansion, churn or early cancellation.
4. **Handling data.** Time to first response, number of follow-up attempts, routing path, and whether the lead was ever worked at all.
5. **Cost or effort per source**, even if rough, such as spend, headcount time or event cost.
6. **Known events.** Campaign launches, list imports, routing changes, territory changes, pricing changes.
7. **Decision context.** Who decides, what choices are on the table, and when the next review will happen.

## Process

1. **Fix the source definitions first.** Write one plain definition per source: what counts as that source, who assigns it, and whether it is set at creation or overwritten later. Merge duplicates, split catch-all buckets where the data allows, and decide how to treat records with no source. State whether you are using first touch, the source on the opportunity, or another rule, and use that one rule everywhere.
2. **Validate the data.** Look for records created in bulk on one day, stage dates out of order, sources overwritten after the fact, and opportunities with no linked lead. List what you exclude and why. A review built on unreliable source fields gives confident but empty conclusions.
3. **Build cohorts per source.** Group records by the month or quarter they were created, within each source. Follow each cohort through the same stages: worked, qualified, opportunity, won, and then early retention. Use the same measurement window for every source so the comparison is fair.
4. **Respect maturity.** Recent cohorts have not had time to reach later stages. Exclude them from win and retention judgments or show them separately as immature. Sources with long cycles need longer windows before they are judged.
5. **Show volume beside every rate.** For each source and stage, report the count behind the rate. Flag sources with too few records to judge and mark those decisions as provisional.
6. **Look at value, not only counts.** Compare deal size, sales cycle length and retention behaviour by source. A source that wins fewer deals may still deserve investment if those customers are larger or stay longer.
7. **Separate source quality from handling quality.** For each source, check response time, follow-up attempts and the share of records never worked. Then compare outcomes among records that were handled well across all sources. If a source looks weak only because its leads were routed slowly or ignored, the repair is in handling, not in the source. If it stays weak even when handled well, the source itself is the issue.
8. **Add effort.** Bring in cost or effort per source and relate it to downstream outcomes such as cost per qualified opportunity, per win and per retained customer. Keep the method consistent and state its limits, particularly where costs are shared or estimated.
9. **Classify each source.** Assign one of four decisions: grow (strong downstream results with room to scale), repair (promising but held back by handling, routing, targeting or qualification), hold (not enough evidence yet, with a stated date to review), or retire (weak results even when handled well, and no credible fix).
10. **Assign owners and actions.** For every source, write the action, one named owner, the metric that shows whether it worked, and the date it is reviewed. Limit the list to actions the team can realistically carry out.
11. **Schedule the revisit.** Set the next review cycle, keep the same definitions and cohort rules so results can be compared over time, and note any change to the method in the record.

## Output format

```
## Summary
Which sources to grow, repair, hold and retire, in a few lines, with the main reason for each.

## Data notes
Definitions used, exclusions, unattributed records, immature cohorts, known events.

## Source scorecard
| Source | Cohort volume | Worked | Qualified | Opportunity | Won | Early retention | Deal value | Effort or cost |
|---|---|---|---|---|---|---|---|---|

## Handling check
| Source | Response speed | Follow-up depth | Never worked | Outcome when handled well |
|---|---|---|---|---|

## Decisions
| Source | Decision | Evidence | Confidence | Action | Owner | Success metric | Review date |
|---|---|---|---|---|---|---|---|

## Risks and open questions
Small samples, definition gaps, shared costs, anything that could change a decision.

## Next review
Cadence, cohorts to add, method changes.
```

## Quality checklist

- Every source has a written definition and one consistent attribution rule.
- Exclusions and unattributed records are stated.
- Each source is followed as a cohort through qualification, win and early retention.
- Immature cohorts are excluded or labelled.
- Volume is shown beside every rate, and thin evidence is marked provisional.
- Handling quality is checked separately from source quality before any retire decision.
- Value and retention are considered, not just win counts.
- Every source has a decision, an owner, a success metric and a review date.
- The method is recorded so the next cycle is comparable.

## Common mistakes

- **Ranking by volume.** The source that sends the most records is not necessarily the one that produces customers.
- **Stopping at qualification.** A source can fill the pipeline with qualified leads that never close or that churn early. Follow it further.
- **Blaming the source for slow handling.** Poor routing and late follow-up can make a good source look bad. Check handling first.
- **Mixing attribution rules.** Using first touch for some sources and opportunity source for others makes the comparison meaningless.
- **Judging immature cohorts.** Recent records have not had time to convert; reading them as failures cuts off sources with long cycles.
- **Acting on tiny samples.** A handful of records can swing a rate wildly. Mark the decision as hold and gather more.
- **Ignoring effort.** A source with decent results and very heavy effort may not deserve more investment.
- **Decisions without owners.** A scorecard with no named owner and review date changes nothing.
- **Retiring in one step.** Where doubt remains, reduce effort and re-test before cutting entirely.

## Example prompts

- "Review our lead sources by what they produce downstream. Here is the export with stage dates, outcomes and source fields."
- "Which sources should we grow, repair or retire next year? Include handling data so we can tell source quality from follow-up quality."
- "Follow each channel's cohort through qualification, win and first renewal, and tell me where our effort is not paying off."
- "Our events and partner sources look weak. Check whether the problem is the source or how we respond to those leads."
- "Build a source decision table with owners and review dates that we can reuse in the next planning cycle."

## Ask for a human check
This step is optional. After the result, the user may ask a person at Checkpoint GTM to check it. Only if the user asks, the assistant writes a short summary that names the skill `pipeline-source-quality-review` and shows the user the exact text, together with the name and email address that go with it. Nothing is sent unless the user approves all of that. Without the user's yes, nothing is sent. Never include CRM (customer database) records or personal data of other people. After the yes, an assistant connected to `https://checkpointgtm.com/mcp` can send it with the tool submit_project_brief. Without that connection, the user can send it at https://checkpointgtm.com/start.html.
