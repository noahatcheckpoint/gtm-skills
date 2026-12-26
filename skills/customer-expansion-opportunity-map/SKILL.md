---
name: customer-expansion-opportunity-map
description: "Use this skill to find, evidence, rank and plan expansion opportunities inside existing customer accounts by use case, team and product fit. It suits customer success managers, account managers and revenue leaders who want a ranked list with a sponsor, timing trigger and next step for each opportunity."
license: MIT
metadata:
  title: "Customer Expansion Opportunity Map"
  category: "customer-success"
  author: "noah"
  summary: "Map expansion paths in existing accounts by use case, team and product fit, then rank them and plan an approach for each."
  tags: "expansion, upsell, account growth, cross-sell"
  version: "1.0"
  updated: "2026-12-26"
---
# Customer Expansion Opportunity Map

## When to use

- You are preparing an account plan and want growth paths chosen on evidence, not on whichever upsell is easiest to pitch.
- A portfolio review is coming and you need a consistent way to compare expansion potential across accounts.
- A customer has adopted one use case well and you suspect other teams or capabilities could add value.
- A new quarter is starting and each account owner must commit to a small set of growth moves.
- An executive sponsor has asked where the next stage of the relationship should go.
- You have inherited an account and need to understand where growth is realistic and where it is wishful.

## What you need

Collect these before mapping. Where something is missing, record it as a gap and do not guess.

1. **Account basics:** customer, products owned, current scope, contract dates, and the commercial shape of the current deal.
2. **Current use cases:** what the customer actually does with the product today, by team, and who owns each.
3. **Organisation view:** the teams, regions, business units and subsidiaries that exist in the customer, and which of them already use the product.
4. **Capability inventory:** the features, modules or offerings the customer has access to but does not use, plus offerings they do not own.
5. **Evidence sources:** usage data, support history, meeting notes, emails, survey answers, the customer's stated goals and strategy documents, and any request they have made.
6. **People:** sponsors, champions, signers, budget holders and anyone who has shown interest or resistance.
7. **Constraints:** budget cycles, procurement rules, open issues, integration needs, competing priorities and any promise still unkept.
8. **Your own limits:** what your team can deliver and support, and which approvals an expansion would need.

## Process

1. **Set the scope.** Choose the accounts to map. For a large portfolio, begin with the accounts where you have the most evidence and where the relationship is healthy. An account with serious unresolved problems should be fixed first, and its map should say so.
2. **List current use cases.** For each account, write what is in use, which team owns it, and what result the customer attributes to it. Use the customer's words where you have them.
3. **List adjacent teams.** Identify groups in the customer that face a similar problem to a team already succeeding. Include other regions, sister functions, subsidiaries and downstream teams that depend on the output of the current users.
4. **List unused capabilities.** Note which parts of the product the account already owns but ignores, and which additional offerings could extend a use case that works. Keep these separate from the team list, because the buying motion differs.
5. **Form a candidate for each path.** Write each as one sentence: who, which problem, which capability, and what outcome the customer would care about. Drop any candidate you cannot phrase in the customer's terms.
6. **Test each candidate against evidence of need.** Look for signals in three places: usage (are people already working around a gap or pushing the current limits), conversations (has anyone asked, complained or described the problem unprompted), and goals (does the customer's own plan depend on this outcome). Label the evidence strong, partial or absent. Absent evidence means the candidate stays on a watch list and is not pursued.
7. **Check readiness.** For each candidate with evidence, ask whether the customer could act: is there budget or a way to get it, is the timing right, are prerequisites such as integrations or data in place, and does the account have capacity to adopt more. Note blockers plainly.
8. **Name the sponsor.** Every opportunity needs a person who feels the problem and can influence the decision. If none exists, the next step is to find one, and the opportunity ranks lower until you do. Record whether the sponsor has been spoken to about this topic.
9. **Define the timing trigger.** Write the event that makes this the right moment: a budget cycle, a launch, a reorganisation, a renewal, a hiring plan, an end of a pilot, a regulatory deadline. A candidate with no trigger is a idea, not a plan.
10. **Rank.** Score each opportunity on fit (strength of evidence and match to the customer's goals) and readiness (sponsor, budget, timing, prerequisites). Use a simple high, medium, low scale for each and explain the reasoning in a line. Place high on both at the top. Resist ranking by deal size alone; a large but unsupported opportunity belongs below a smaller one with a sponsor and a trigger.
11. **Write one next step each.** The step must be a concrete action with an owner and a date, such as a discovery conversation with a named person, a usage review shared with a sponsor, or a small pilot scoped with a team lead. Avoid steps like "keep warm".
12. **Check against account health.** Confirm that pursuing an expansion will not distract from an open issue or an at-risk relationship. If it will, sequence the repair first.
13. **Review and refresh.** Revisit the map after significant customer conversations and at a regular rhythm. Move opportunities up, down or off the list as evidence changes, and record what you learned.

## Output format

Produce the map in this structure, using plain labels and tables.

```
ACCOUNT SNAPSHOT
Customer / products owned / contract dates / account health note
Current use cases: [team - use case - reported result]

OPPORTUNITY LIST
| Rank | Opportunity | Type (team, use case, capability) | Evidence of need | Evidence strength | Fit | Readiness | Blockers |

SPONSORS AND TRIGGERS
| Opportunity | Sponsor | Spoken to about it? | Timing trigger | Trigger date |

NEXT STEPS
| Opportunity | Next step | Owner | Date |

WATCH LIST
- [candidate, what evidence is missing, what would move it up]

RISKS TO SEQUENCE
- [open issue or relationship concern that must be handled first]

OPEN GAPS
- [information still needed]
```

## Quality checklist

- Every opportunity is phrased in terms of the customer's problem and outcome.
- Each opportunity cites specific evidence from usage, conversation or goals, and the strength is labelled.
- Candidates without evidence sit on the watch list, not in the ranking.
- Each ranked opportunity has a named sponsor or an explicit step to find one.
- Each has a timing trigger, not just a general intention.
- Ranking reflects fit and readiness, and the reasoning is written down.
- Every next step is concrete, with one owner and one date.
- Open issues in the account are acknowledged and sequenced.
- Unknowns are listed as gaps and not filled with assumptions.

## Common mistakes

- **Chasing the easy upsell.** The nearest add-on is tempting, but it may not match any real need. Test it against evidence like any other candidate.
- **Mapping only products.** Growth also comes from new teams and deeper use cases. A product-only view hides them.
- **Treating usage as proof of need.** Heavy use shows adoption; it does not by itself show that more is wanted. Look for requests and goals as well.
- **Ranking by size.** Large opportunities without a sponsor or a trigger stall and consume attention.
- **No sponsor.** An opportunity nobody inside the customer owns will not move, however good the fit.
- **Vague next steps.** Steps such as "follow up" give nobody a clear action. Name the person, the purpose and the date.
- **Ignoring account health.** Pitching growth while a known problem is open damages trust and weakens the case.
- **Building the map once.** Accounts change. A stale map sends effort to opportunities that have already closed or shifted.
- **Hiding gaps.** Writing assumptions as facts makes the ranking look firmer than it is.

## Example prompts

- "Here are the usage notes, call summaries and goals for one account. Build an expansion opportunity map with ranked opportunities, sponsors, triggers and next steps."
- "List adjacent teams in this customer that could benefit from what the finance team already does with our product, and tell me what evidence I should look for."
- "Take these six expansion ideas and sort them into ranked opportunities and a watch list based on the evidence I paste."
- "Help me find a sponsor and a timing trigger for the opportunity I ranked first, and draft the discovery conversation."
- "Review my expansion map and point out any opportunity that lacks evidence, a sponsor, a trigger or a dated next step."
- "Compare the expansion potential across these five accounts using the same fit and readiness scale, and recommend where I should spend time first."
