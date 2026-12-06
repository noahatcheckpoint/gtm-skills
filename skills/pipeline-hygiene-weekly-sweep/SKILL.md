---
name: pipeline-hygiene-weekly-sweep
description: "Use this skill to run a short, owner-driven weekly sweep of open deals in the CRM, so stale dates, empty next steps and mismatched stages are fixed before the pipeline review starts."
license: MIT
metadata:
  title: "Weekly Pipeline Hygiene Sweep"
  category: "revops-crm"
  author: "noah"
  summary: "A short repeatable weekly routine to clean stale deals, missing next steps and inaccurate close dates before pipeline review."
  tags: "pipeline, hygiene, weekly routine, crm, deal inspection"
  version: "1.0"
  updated: "2026-12-05"
---
# Weekly Pipeline Hygiene Sweep

## When to use

- Pipeline reviews keep turning into data repair sessions, with the group correcting close dates and stages live.
- Open deals show past close dates, blank next steps, or stages that nobody can justify.
- A manager or revenue operations lead wants a light routine that sits between a full CRM audit and the review itself.
- Reps say the pipeline view cannot be trusted, so forecasts get padded or ignored.
- You want every flagged deal to have a named owner and a clear action before the meeting begins.

## What you need

Ask for these before designing or running the sweep:

1. **Open deal list:** an export or saved view of all open deals with owner, stage, amount, close date, last activity date, next step text, and next step date.
2. **Stage definitions:** the name of each stage and the evidence the team says should exist for a deal to sit there.
3. **Review calendar:** when the pipeline review happens, so the sweep deadline falls ahead of it with room to fix things.
4. **Exception rules:** what the team treats as stale, such as how long without a two-way contact counts as quiet. Get the team to agree on these thresholds rather than assuming them.
5. **Ownership map:** who owns each deal, who manages each owner, and who covers when someone is away.
6. **Prior sweep log:** last week's flagged deals and what happened to them, if a log exists.
7. **Constraints:** which fields reps can edit, whether closed-lost reasons are mandatory, and how much time reps can reasonably give to the sweep.

## Process

1. **Fix the sweep window.** Choose a regular day and cut-off. The pull happens early in the cycle, owners fix their deals before the cut-off, and the review comes after. Write the window down and keep it the same each week.
2. **Pull the open deals.** Use one saved view so the pull is identical each time. Exclude closed deals. Keep the columns listed above and nothing extra.
3. **Apply the exception tests.** Flag a deal when any of these is true:
   - No next step is recorded, or the next step has no date.
   - The close date is in the past.
   - The close date has moved repeatedly with no stated reason.
   - There has been no two-way contact within the agreed quiet period.
   - The stage does not match the evidence. Check the stage definition against notes, meetings, and attached documents.
   - The amount, product, or buyer contact is missing.
4. **Tag each flag with an exception type.** Use a short fixed list, for example: missing next step, past close date, quiet deal, stage mismatch, incomplete record. A deal can carry more than one tag.
5. **Assign an owner and an action.** Every flagged deal gets the deal owner by default and one of three actions: update, re-stage, or close. Do not leave a flag unassigned. If the owner is absent, name the cover.
6. **Send the exception list to owners.** One message per owner, listing only their flagged deals, the tag, and what is expected. Keep the tone factual. The list is a task list, not a verdict.
7. **Owners fix or close.** For each deal the owner either updates the record with a real, dated next step and a defensible close date, moves the stage to match evidence, or closes the deal with a reason. A deal that stays open needs a buyer-facing reason it is still alive.
8. **Re-pull and compare.** After the cut-off, run the same view again. Count what remains flagged by tag and by owner. Anything still flagged goes to the top of the review agenda as a named exception, not as a surprise.
9. **Hand a clean view to the review.** Share the refreshed pipeline view and the short list of unresolved exceptions with the manager. The review then spends its time on deal strategy.
10. **Log the sweep.** Record the date, the number of flagged deals by tag, what was fixed, what was closed, and what remains. Keep the log simple enough that it takes minutes to update.
11. **Review patterns monthly.** Look across the logs for repeating exception types, repeating owners, or repeating stages. Treat patterns as signals about process: unclear stage definitions, a missing required field, a handoff gap, or a rule nobody understands. Propose one root cause fix at a time and note who will make it.
12. **Tune the rules.** If a test flags too many deals that are fine, loosen it with the team. If bad deals slip through, tighten it. Keep the rule set short so everyone can recall it.

## Output format

```
## Sweep summary
Week of: [date]
Open deals pulled: [count]
Flagged: [count] | Fixed: [count] | Closed: [count] | Still open and flagged: [count]

## Exception list
| Deal | Owner | Stage | Exception tag | Action (update, re-stage, close) | Due | Status |

## Unresolved for review
| Deal | Owner | Tag | Why it remains | Question for the review |

## Pattern log
| Exception type | Where it shows up | Suspected root cause | Proposed fix | Fix owner |

## Rule changes
[any threshold or test adjusted, and why]
```

## Quality checklist

- The sweep uses the same saved view and the same rules every week.
- Every flag has an exception tag, an owner, an action, and a due point.
- The stage test compares the stage against written evidence, not rep opinion.
- Owners receive only their own deals, with a plain request.
- A re-pull happens after the cut-off, and leftovers are named.
- Closed deals carry a reason.
- The review begins from the refreshed view.
- The log is updated each week and patterns are examined on a monthly rhythm.
- The rule set is short and agreed with the team.

## Common mistakes

- **Fixing data in the review.** If cleanup happens live, the sweep has failed. Move the deadline ahead of the meeting and hold it.
- **Manager or ops doing the cleanup for reps.** Owners know the deal. Ops can flag and coach, but the owner updates the record.
- **Pushing the close date forward and calling it done.** A new date without a stated event behind it is a guess. Ask what has to happen before the date holds.
- **Keeping dead deals open.** Reps hold on to stale deals to protect the pipeline total. Make closing a normal, blame-free action.
- **Flagging everything.** Rules that catch most of the pipeline get ignored. Tune them until the list is workable.
- **Unclear stage definitions.** If nobody agrees what a stage means, stage mismatch flags become arguments. Fix the definition first.
- **No memory.** Without a log, the same exceptions return and nobody sees the pattern.
- **Treating it as punishment.** A sweep presented as policing leads to hidden risk. Present it as shared upkeep that protects everyone's time in the review.
- **Never addressing root causes.** If the same tag appears every week, the answer lies in process or tooling, not in more reminders.

## Example prompts

- "Design a weekly pipeline sweep for our team. Here are our stages, our review day, and the fields we have in the CRM."
- "Here is this week's open deal export. Flag the exceptions by type and draft one message per owner."
- "Write exception rules for stale deals, past close dates, and stage mismatch, and keep the list short enough to remember."
- "Look at the last month of sweep logs and tell me which root causes to fix first."
- "Draft the unresolved exceptions section for Monday's pipeline review from these remaining flagged deals."
