---
name: agent-task-handoff-and-review-checklist
description: "Use this skill when you want to delegate a recurring go-to-market chore to an AI agent and need a written handoff spec with scope, guardrails, staged autonomy, review points and a rollback plan."
license: MIT
metadata:
  title: "Agent Task Handoff and Review Checklist"
  category: "revops-crm"
  author: "noah"
  summary: "A process for delegating recurring go-to-market chores to an AI agent with clear scope, guardrails, review points and rollback steps."
  tags: "AI agents, delegation, workflow, guardrails, operations"
  version: "1.0"
  updated: "2026-12-08"
---
# Agent Task Handoff and Review Checklist

## When to use

- A revenue operations lead or marketer wants to hand a repeating chore to an AI agent and has not yet written down what the agent may and may not do.
- An agent is already running a task, but nobody can say what it is allowed to change, who checks its work, or how to undo a mistake.
- Errors from agent work have surfaced late, and the team has started to doubt the whole idea.
- You are about to widen an agent's access, for example from drafting to writing into the CRM, and want a gate before doing so.
- A new teammate inherits an agent task and needs a single page that explains it.

## What you need

Gather these before drafting the spec:

1. **The chore:** one recurring task, described in plain words, with the person who does it today. Pick only one. Do not design a general agent policy.
2. **Current method:** how the human does it now, including the tools, the data sources, and the judgment calls that are usually made without thinking.
3. **Inputs:** where the agent will read from, what format the inputs arrive in, and who maintains them.
4. **Systems touched:** every place the agent could read, write, send, or delete. Include shared inboxes, the CRM, the marketing platform, spreadsheets, and chat channels.
5. **Risk view:** what happens if the output is wrong, who sees it, and whether the effect reaches customers, prospects, or only internal records.
6. **Reviewer:** a named person who will compare the agent's output with their own, and a backup for absences.
7. **Sample cases:** a handful of past runs of the chore, including awkward ones, to test against.
8. **Constraints:** privacy rules, brand rules, approval requirements, and any data the agent must never see.

## Process

1. **Choose the chore.** Pick something recurring, well understood by the team, and low in consequence when wrong. Avoid tasks that depend on unwritten politics or that send messages to buyers on the first pass.
2. **Describe done.** Write a short statement of what a finished run looks like: what artifact exists, where it lives, and what a reviewer would check to accept it. If you cannot describe done, the chore is not ready to delegate.
3. **List inputs.** For each input, note the source, the owner, and what the agent should do when it is missing or looks odd. The default for missing inputs should be to stop and report, not to guess.
4. **Write allowed actions.** Use verbs. For example: read records, draft text, propose a field value, create a task for a human. Keep this list short and specific.
5. **Write forbidden actions.** Be explicit about what is off limits: sending external messages, deleting records, changing ownership, editing fields outside the named set, touching closed records, or using data from outside the listed sources. State that anything not on the allowed list is forbidden.
6. **Define escalation triggers.** Name the situations where the agent must stop and ask a human: conflicting data, low confidence, sensitive accounts, unusual volume, or any request that falls outside the spec. Say who receives the escalation and how.
7. **Run in suggest-only mode.** The agent produces its proposed output but changes nothing. The reviewer performs the same chore independently or from memory of how it is normally done, then compares the two side by side.
8. **Score the comparison.** For each sample case, note where the agent matched, where it differed, and why. Classify differences as harmless, wrong but caught, or wrong and risky. Update the spec after every round. Repeat until the differences are understood and the risky class is empty.
9. **Grant limited autonomy.** Allow the agent to apply a narrow slice of its proposals, such as one record type or one segment, while everything else stays suggest-only. Record the date and what changed in the spec.
10. **Set the review cadence.** Decide how often a human samples the agent's work. Start frequent, then space it out only after clean reviews. Define what the sampler checks, how many items they pull, and how they pick them so that the sample is not always the easy ones.
11. **Write the rollback plan.** Before autonomy begins, record how every change can be undone: where the previous values are kept, who can restore them, and how affected records are found again. Test the undo path once on a harmless change.
12. **Define stop conditions.** Name the signals that pause autonomy and return the task to suggest-only mode, such as a failed spot check, a complaint from a customer, a change to the source systems, or a change in the rules the task depends on.
13. **Log and revisit.** Keep a running record of runs, reviews, incidents, and spec changes. Revisit the spec on a regular rhythm and whenever tools, data, or team ownership change.

## Output format

```
## Task handoff spec
Task name: [short name]
Owner (human accountable): [name or role]
Backup owner: [name or role]
Current stage: [suggest-only | limited autonomy | wider autonomy]
Last spec update: [date]

## Purpose and definition of done
[what the chore is for, and what a finished run looks like]

## Inputs
| Input | Source | Owner | If missing or odd |

## Allowed actions
- [verb phrase]

## Forbidden actions
- [verb phrase]
- Anything not listed as allowed

## Escalation triggers
| Trigger | Who is told | How | What the agent does meanwhile |

## Staged autonomy plan
| Stage | Scope | Entry condition | Reviewer | Date entered |

## Review cadence
[how often, what is sampled, how items are chosen, what is checked]

## Rollback plan
[where prior values live, who restores, how affected items are found, last test of the undo path]

## Stop conditions
- [signal]

## Run and incident log
| Date | What happened | Reviewer verdict | Spec change |
```

## Quality checklist

- Exactly one chore is covered by the spec, and done is described in words a reviewer can check.
- Every input has a source, an owner, and a rule for the missing case.
- Allowed actions are a short list of verbs, and everything else is stated as forbidden.
- Escalation triggers name a person and a channel, not just a situation.
- Suggest-only mode ran against real sample cases, including awkward ones, before any autonomy was granted.
- Differences between agent and human output were classified and the spec was updated from them.
- Autonomy was widened in a narrow slice, with a recorded date.
- The spot check method avoids always picking easy items.
- The undo path was tested on a harmless change, not just described.
- Stop conditions are written and the person who can invoke them is named.
- A log exists and is updated.

## Common mistakes

- **Delegating a vague chore.** If the team disagrees about what done means, the agent will produce confident work that someone rejects. Settle the definition first.
- **Skipping suggest-only mode.** Going straight to live changes means the first evidence of a flaw is a damaged record or an embarrassed buyer.
- **Allowed list written as intentions.** Phrases such as help with outreach give no boundary. Use concrete verbs and named fields.
- **Letting the agent guess.** Silent guesses on missing data are the most common source of unnoticed errors. Make stopping and reporting the default.
- **Reviewing only the pleasant cases.** A sample drawn from tidy records hides the failures. Include odd, large, and sensitive items on purpose.
- **Rollback as an afterthought.** An undo plan written after an incident is usually incomplete. Capture prior values before the first change.
- **Widening scope in one jump.** Moving from drafting to writing across every record at once removes your ability to see which step caused trouble.
- **No named human.** If everyone shares responsibility for the review, nobody performs it. Name a reviewer and a backup.
- **Never revisiting the spec.** Sources, rules, and tools shift. A spec that is not revisited drifts away from reality while trust in it stays high.
- **Treating one clean week as proof.** Space out reviews gradually, and keep stop conditions active throughout.

## Example prompts

- "Help me write a handoff spec for delegating our weekly lead list enrichment to an AI agent. Here is how we do it today and the systems involved."
- "Here is my draft of allowed and forbidden actions for an agent that tidies CRM contact records. Tighten the wording and find gaps."
- "Design a suggest-only trial for an agent that drafts meeting follow-up notes. Include how my reviewer should compare its output with hers and how to classify differences."
- "Write the rollback plan and stop conditions for an agent that updates campaign member statuses."
- "Review this handoff spec before we give the agent limited autonomy and tell me which escalation triggers and checks are missing."

## Sources
Inspiration only, not evidence or endorsement.
- Post by @jasonlk: https://x.com/jasonlk/status/2130135738096230513
- Post by @hnshah: https://x.com/hnshah/status/2129802049093312909
