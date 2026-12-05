---
name: territory-and-account-assignment-plan
description: "Use when you need to divide named accounts among sellers in a fair, explainable way, or rebalance an existing split. It produces a documented method with scoring, rules, exception handling and a review rhythm."
license: MIT
metadata:
  title: "Territory and Account Assignment Plan"
  category: "revops-crm"
  author: "noah"
  summary: "Design a fair, explainable way to divide accounts among sellers using fit, potential and workload, with a review rhythm."
  tags: "territory, account assignment, capacity, fairness, planning"
  version: "1.0"
  updated: "2026-12-03"
---
# Territory and Account Assignment Plan

## When to use

- Accounts have been handed out ad hoc and some sellers have rich books while others have thin ones.
- Whole segments or regions are neglected because nobody clearly owns them.
- Managers spend their week settling ownership disputes.
- Headcount, quotas, product lines or target segments are changing and the book needs to be redrawn.
- A seller is joining or leaving and their accounts need a defensible home.
- You want a written method that a seller can read and understand, rather than a decision that feels arbitrary.

This skill covers named accounts and territories. It does not cover routing of individual inbound leads; that is a separate piece of work with its own timers and fallbacks.

## What you need

Ask for the following before designing anything:

1. **Account universe:** the full list of accounts in scope, including customers, active prospects and unworked target accounts. Note where the data is incomplete.
2. **Seller roster:** roles, segments each person is meant to cover, ramp status, planned leave, and any specialisms such as language, industry or product.
3. **Candidate split dimensions:** segment, company size band, region, industry, fit tier, or a mix. Ask which ones leadership already believes in.
4. **Potential signals:** fit against the ideal customer profile, expected deal size, whitespace in existing customers, buying signals, and strategic importance.
5. **Effort signals:** complexity of the sale, number of stakeholders, support needed after the sale, travel or time zone burden, and the mix of customers and prospects.
6. **Current ownership and open deals:** who owns what today, which opportunities are in flight, and which relationships are sensitive.
7. **Constraints:** compensation plan rules, coverage commitments to customers, legal or data-residency limits, and political realities leadership will not move.
8. **Known disputes:** examples of past arguments, so the new rules can be tested against them.

## Process

1. **State the goal of the split.** Decide what fairness means here. Common aims are equal opportunity per seller, coverage of every target segment, continuity for customers, and low administrative overhead. Rank them, because they pull against each other.
2. **Choose the primary dimensions.** Pick as few as will work. A typical structure is one primary dimension (segment or size band) and one secondary (region or industry). Each added dimension multiplies the number of cells you must balance, so justify every one.
3. **Clean the account list.** Merge duplicates, resolve parent and subsidiary relationships, and decide the unit of assignment: the legal entity, the parent group, or the buying site. Write the choice down. Most disputes start with an unclear unit.
4. **Score potential.** Build a simple score from a few signals you trust, such as fit tier, expected deal size and whitespace. Keep it coarse, with a small number of bands, so nobody argues over small differences. Document every input and how it is read.
5. **Score expected effort.** Estimate the work each account demands. An active customer relationship with many stakeholders usually demands heavier effort than a dormant prospect. Combine potential and effort into a single view per account, such as a weighted load, and keep both components visible.
6. **Define seller capacity.** Convert each seller into a capacity figure that reflects their role, ramp status and any special responsibilities. A newly started seller should carry a lighter load, and an experienced seller on a strategic segment may carry a different mix.
7. **Place protected accounts first.** Handle strategic accounts, accounts with open late-stage deals, and accounts with sensitive relationships before distributing the rest. State the reason each is protected and when the protection ends.
8. **Distribute the remainder.** Allocate accounts so that each seller's total potential and total effort are both close to their capacity. Aim for balance on both measures, not just on account count. Use a sorted draft and swap accounts between sellers until the spread narrows. Keep geographic or industry clustering where it helps the seller work efficiently, but do not let it override balance without a recorded reason.
9. **Test with sample sellers.** Walk through each seller's resulting book. Check that it contains a sensible mix of customers and prospects, that no one holds only low-potential accounts, and that no segment is left without an owner.
10. **Write the rules.** Document how new accounts are assigned, how an account changes hands, what happens when a seller leaves, how overlapping claims are settled, and who has final say. Include a short tie-break order so a disagreement can be resolved by lookup.
11. **Define exception handling.** Create a simple request path: who can ask for an exception, what evidence is needed, who approves, and how the decision is logged. Exceptions should be rare and visible.
12. **Set the review rhythm.** Schedule recurring reviews to compare each seller's potential, effort and results against the plan. Name the triggers for an off-cycle rebalance, such as a departure, a large batch of new accounts or a segment change. Decide in advance how much movement is acceptable in each review so sellers can plan.
13. **Communicate the method.** Share the scoring approach, the rules and the exception path with sellers and managers before sharing individual books. People accept an outcome more readily when they have seen how it was produced.

## Output format

```
## Goal and principles
[what fairness means here, ranked aims]

## Unit of assignment
[legal entity, parent group or site, with reasoning]

## Split dimensions
| Dimension | Why it is used | Values |

## Scoring model
| Component | Signals used | Bands | Notes |

## Seller capacity
| Seller or role | Capacity basis | Adjustments |

## Protected accounts
| Account | Reason | Review date |

## Assignment result
| Seller | Account count | Potential total | Effort total | Notes on mix |

## Assignment rules
- New accounts:
- Changing hands:
- Seller departure:
- Overlapping claims:
- Tie-break order:

## Exception process
[who requests, evidence, approver, logging]

## Review rhythm
| Review | Cadence | Inputs | Decision owner | Triggers for off-cycle change |

## Open risks
[assumptions, data gaps, sensitive cases]
```

## Quality checklist

- The unit of assignment is defined and applied consistently.
- Every account has exactly one owner, with no gaps and no overlaps.
- Potential and effort are scored separately and both are balanced across sellers.
- Scoring inputs are documented and a seller could reproduce a score.
- Protected accounts have a stated reason and an end point.
- Capacity reflects ramp status, role and planned absence.
- Rules exist for new accounts, transfers, departures and competing claims.
- The exception path has a named approver and a log.
- The review rhythm has owners, inputs and off-cycle triggers.
- The method was explained to sellers before individual books were shared.

## Common mistakes

- **Balancing only by account count.** Equal numbers of accounts can hide large differences in opportunity and workload.
- **Too many dimensions.** The more cells, the harder the split is to balance and explain.
- **Opaque scoring.** If sellers cannot see how a score was built, they will assume it was built against them.
- **Ignoring the existing customer base.** Customer accounts carry service effort and renewal responsibility that prospects do not.
- **No tie-break rule.** Disputes about overlapping accounts return to managers every time.
- **Exceptions with no log.** Quiet favours erode trust in the whole method.
- **One-time design.** A split that is never reviewed drifts as accounts grow, shrink or change hands.
- **Reshuffling too often.** Constant movement destroys relationships and makes planning impossible. Limit changes to the planned review and the named triggers.
- **Skipping communication.** Sellers who hear about changes second-hand will challenge the method rather than the numbers.

## Example prompts

- "Design an account assignment method for a team of mid-market and enterprise sellers, using fit tier and expected effort."
- "We are adding new sellers. Propose a rebalance that limits disruption to open deals."
- "Write the exception and tie-break rules for our territory plan so managers stop mediating disputes."
- "Build a scoring model for potential and effort that sellers can understand and reproduce."
- "Draft a review rhythm and off-cycle triggers for rebalancing our territories."
