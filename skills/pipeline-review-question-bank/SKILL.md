---
name: pipeline-review-question-bank
description: "Use this skill to design a consistent, evidence-based question set for weekly pipeline reviews, with a log for answers and follow-ups, so managers coach deals instead of reading CRM fields."
license: MIT
metadata:
  title: "Pipeline Review Question Bank"
  category: "revops-crm"
  author: "noah"
  summary: "Prepare a consistent set of inspection questions for weekly pipeline reviews so managers coach deals instead of reading CRM fields."
  tags: "pipeline review, coaching, sales management, inspection"
  version: "1.0"
  updated: "2026-12-01"
---
# Pipeline Review Question Bank

## When to use

- Weekly pipeline reviews have turned into status recitals where reps read out CRM fields.
- Different managers inspect deals in different ways, so reps get inconsistent coaching.
- A new sales leader or revenue operations lead wants a shared inspection method across teams.
- Stage definitions exist, but nobody has written down what questions prove a deal really meets them.
- You want to onboard new managers with a ready set of questions instead of tribal habit.

## What you need

Ask for these before drafting:

1. **Stage definitions:** the names of each pipeline stage and the exit criteria the team claims to use.
2. **Sales motion:** new business, expansion, or renewal; typical buyer group; whether deals involve legal, security, or procurement steps.
3. **Review format:** who attends, how long each review runs, how many deals are discussed, and whether it is one on one or a group session.
4. **Qualification framework in use:** for example MEDDICC, BANT, or SPICED, or none.
5. **Recent examples:** two or three deals that were lost or slipped late, with what the team wishes it had asked earlier. Also one or two deals that closed cleanly.
6. **Current review artifacts:** any template, CRM view, or notes document used today.
7. **Constraints:** fields the CRM can hold, and how much writing the reps can reasonably be asked to do.

## Process

1. **Define the evidence per stage.** For each stage, list what should exist if the deal truly belongs there. Evidence means things a third party could see: a named buyer who confirmed a problem, a dated meeting, a written next step, a mapped approval path, a shared plan. Avoid evidence that is only a rep opinion.
2. **Find the gaps.** For each stage, mark which evidence items are commonly missing or only assumed. These gaps are where questions are most useful. Use the recent lost and slipped deals to check that the gaps are real.
3. **Turn each gap into a neutral question.** Write it so it asks for a fact and invites a plain answer. Prefer "Who on the buyer side has said this is a priority, and when?" over "Are you sure they are serious?" Avoid yes or no questions, leading questions, and anything that sounds like an accusation. One question should test one thing.
4. **Group by risk type.** Sort the questions into a small number of buckets so the manager can pick by concern rather than scan a long list. Useful buckets:
   - Buyer and sponsor: who wants this, who signs, who can block.
   - Problem and value: what happens if the buyer does nothing, and how they measure success.
   - Competition and alternatives: what else is being considered, including the status quo.
   - Process and timing: approval steps, legal, security, procurement, and the event that drives the date.
   - Commercial: scope, price pressure, budget ownership, terms.
   - Momentum: last two-way contact, next dated step, history of date changes.
5. **Tag each question by stage and by use.** Mark which stages it applies to, and whether it is a core question asked every time or an optional probe used when a risk shows up. Keep the core list short enough that a review can cover it without rushing.
6. **Add a follow-up prompt for weak answers.** For each core question, write what a thin answer looks like and one natural next question. For example, if the answer is "the champion said it looks good," the follow-up asks what the champion will do next and by when.
7. **Define how deals get selected.** Decide which deals get a full inspection and which get a short check. Choose by size, uncertainty, and age in stage, not by whoever speaks first. State this rule so reps know what to expect.
8. **Design the log.** Create a simple record per deal per review: date, stage, questions asked, the answers in a line or two, gaps found, commitments made, owner, and due date. Add a field for the manager's confidence change, if any.
9. **Trial in two reviews.** Use the question set in two real reviews, ideally with several managers taking part. Note which questions produced useful discussion, which got rote answers, and which were confusing or redundant.
10. **Cut and revise.** Remove questions that never changed a conversation or a decision. Merge overlaps. Reword anything reps found unclear or loaded. Keep a short list of retired questions and why.
11. **Close the loop each week.** At the start of the next review, check last week's commitments before asking anything new. Unfinished commitments become the first topic for that deal.
12. **Revisit on a schedule.** After a few cycles, compare the log with outcomes. Which unanswered questions preceded losses or slips? Promote those into the core list.

## Output format

```
## Evidence by stage
| Stage | Evidence that should exist | Commonly missing |

## Question bank
| ID | Stage | Risk type | Core or probe | Question | Thin answer looks like | Follow-up |

## Deal selection rule
[how deals are chosen for full inspection versus a short check]

## Review log template
| Date | Deal | Stage | Questions asked | Answers (short) | Gaps found | Commitment | Owner | Due | Status |

## Trial notes
| Question ID | Kept, reworded, or cut | Reason |

## Open items
[commitments carried into the next review]
```

## Quality checklist

- Every stage has a written list of observable evidence, not opinions.
- Each question asks for a fact, tests one thing, and is phrased neutrally.
- Questions are grouped by risk type and tagged by stage.
- The core list is short enough to cover in the time available.
- Every core question has a thin-answer description and a follow-up.
- The deal selection rule is stated and applied to everyone alike.
- The log captures commitments with an owner and a due date.
- The set was trialed in two reviews and weak questions were cut.
- The start of each review checks prior commitments.

## Common mistakes

- **Copying CRM fields into questions.** Asking "what is the close date?" repeats what is already on screen. Ask what event the date depends on.
- **Interrogation tone.** Questions that sound like doubt make reps hide risk. Keep wording curious and specific.
- **Too many questions.** A long list turns the review into a checklist reading. Keep a small core and use probes only when a risk appears.
- **One list for every stage.** Early deals need problem and sponsor questions; late deals need process and commercial questions.
- **Accepting opinion as evidence.** "It feels good" is a prompt for a follow-up, not an answer.
- **No record.** Without a log, commitments vanish and the same questions get asked again with no memory of the last answer.
- **Never pruning.** Questions that stopped producing insight still eat time. Cut them on purpose.
- **Managers freelancing.** If each manager adds their own pet questions without sharing them, consistency disappears. Route additions through the owner of the bank.
- **Ignoring the wins.** Closed deals show which questions would have surfaced the right signals early; use them too.

## Example prompts

- "Build a question bank for our pipeline review. Our stages are discovery, evaluation, proposal, negotiation, and closing. Here are the exit criteria we use today."
- "Turn these three lost deals into questions we should have asked at each stage, grouped by risk type."
- "Rewrite these review questions so they are neutral and ask for evidence instead of opinion."
- "Design a one page log for recording answers and commitments after each deal review."
- "We trialed this question set in two reviews. Here are the notes. Tell me which questions to cut, merge, or reword."
