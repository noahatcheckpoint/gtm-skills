---
name: inbound-lead-first-response-review
description: "Use when inbound leads get generic or unreviewed first replies and you need to audit reply quality by request type, rewrite weak templates, assign owners and set a recurring spot-check routine."
license: MIT
metadata:
  title: "Inbound Lead First-Response Review"
  category: "revops-crm"
  author: "noah"
  summary: "Audit how inbound requests are first answered: tone, relevance, routing, next step offered and follow-through, then rewrite the weakest responses."
  tags: "inbound, response, lead handling, audit"
  version: "1.0"
  updated: "2026-12-21"
---
# Inbound Lead First-Response Review

## When to use

- Inbound leads receive generic replies that ignore what the person actually asked for.
- Nobody reads the first responses that go out, so quality drifts unnoticed.
- Routing and timing rules exist, but the content of the first reply has never been reviewed.
- A new request type, form, channel or team is about to go live and needs reply standards.
- Prospects reply to the first message with clarifying questions that the message should have answered.
- Different reps answer the same kind of request in very different ways.

## What you need

Ask for these first:

1. **Access to recent inbound requests and the replies sent**, from the CRM, shared inbox or sequencing tool. Exports or pasted samples are fine.
2. **The list of inbound request types** in use: demo request, pricing question, contact form, support-flavored question, partnership inquiry, event follow-up, content download, trial signup, and so on.
3. **Current templates and automations**, including auto-replies, canned snippets and sequence first steps.
4. **Who sends first replies today**: SDRs, AEs, a shared inbox, automation, or a mix.
5. **Routing rules in brief**, so you can tell a bad reply from a misrouted request.
6. **Brand voice notes** and any wording that legal or compliance requires.
7. **Constraints**: what the team can realistically commit to in a first reply, such as booking meetings, sending material or answering pricing questions.

If the user cannot provide real samples, say so and offer to build the review framework only, clearly marked as untested against live data.

## Process

1. **Define the scope and the sample.** Group requests by type. Pull a recent, mixed sample from each type, including replies sent by different people and at different times. Include some that converted and some that went quiet, without letting the outcome decide your score. Note any type with too few examples to judge.
2. **Record what each person asked for.** For every sampled request, write one line stating the explicit ask (a question, a meeting, a document, a price) and any implied need from the form fields, the message text or the page they came from.
3. **Record what the reply did.** For each reply, note whether it addressed the explicit ask, whether it used details the person supplied, what next step it offered, who it came from, and whether any follow-through happened after it (a booked meeting, a promised document actually sent, a second touch).
4. **Score each reply on three dimensions.** Use a simple scale with strong, acceptable and weak levels for each dimension, and write the rubric down so reviewers apply it consistently.
   - **Relevance:** does the reply answer or acknowledge the specific request, or could it have been sent to anyone?
   - **Clarity:** is it plain about who is writing, what happens next and what the sender needs from the reader?
   - **Ease of replying:** can the person respond with one short message, a single click or a clearly offered time? Penalize replies that ask several questions at once or hide the next step.
5. **Check routing and tone as separate flags.** Mark replies where the wrong person answered, where the request belonged with support or another team, or where the tone mismatched the request (cold pitch to a simple question, casual banter to a formal procurement inquiry). Keep these flags apart from the three scores so you can see which problem is which.
6. **Check follow-through.** Compare what the reply promised against what happened. A promised call, document or intro that never arrived is a serious defect even if the reply read well.
7. **Find the weak patterns.** Cluster low scores by request type and by cause: template too generic, form data ignored, no next step, too many asks, missing handoff, wrong sender. Name each pattern in plain words and show a few anonymized examples.
8. **Rewrite the weakest patterns.** For each request type with a weak pattern, draft a replacement first reply. Open with the answer or acknowledgment, reflect one detail from the request, offer exactly one next step with an easy way to take it, and say who is sending it. Add short rules for what must be personalized and what may be fixed text. Keep drafts in the brand voice and within legal wording constraints.
9. **Write the rules per request type.** Pair each template with: who sends it, what information must be read before sending, what the reply may commit to, what to do when the request is unclear, and when to hand off to another team.
10. **Assign owners.** Each template and rule set gets a named owner who maintains it, and a reviewer who runs the spot-check. If nobody can own a request type, flag it as an open gap rather than leaving it blank.
11. **Set the spot-check routine.** Define cadence, sample size per request type, who reviews, which rubric they use, where results are logged and how findings turn into template changes. Include a rule that a reviewer who also sends replies does not score their own.
12. **Plan the feedback loop.** Decide how scores are shared with senders, how recurring defects trigger coaching or template edits, and when the rubric itself is reviewed.

## Output format

```
Inbound First-Response Review: [team / period]

## Scope and sample
[request types covered, how samples were chosen, gaps in coverage]

## Scoring rubric
| Dimension | Strong | Acceptable | Weak |
|---|---|---|---|
| Relevance | | | |
| Clarity | | | |
| Ease of replying | | | |
Flags: routing, tone, follow-through

## Findings by request type
| Request type | Typical ask | Common reply pattern | Scores | Main defect |
|---|---|---|---|---|

## Weak patterns
1. [Pattern name] - cause - anonymized examples - effect on the reader

## Rewritten first responses
### [Request type]
Subject: [...]
Body: [...]
Rules: [personalize / fixed / commit to / hand off when]

## Owners
| Request type | Template owner | Reviewer | Open gaps |
|---|---|---|---|

## Spot-check routine
Cadence: [...]  Sample: [...]  Reviewer rules: [...]
Log location: [...]  Action path: [...]

## Open questions and assumptions
[...]
```

## Quality checklist

- Every sampled reply is compared with the actual ask, not with a generic ideal.
- The rubric is written down and uses the same three dimensions for every request type.
- Routing, tone and follow-through are flagged separately from the scores.
- Rewrites open with the answer or acknowledgment and offer a single clear next step.
- Each rewritten template has a rule for what must be personalized.
- Every request type has an owner and a reviewer, or is listed as an open gap.
- The spot-check routine has a cadence, sample method, log and a path from finding to change.
- Examples are anonymized and no personal data is copied into the deliverable.
- Claims about results are not invented; findings come only from the supplied sample.
- Assumptions and thin samples are stated plainly.

## Common mistakes

- **Reviewing only speed.** Timing is covered elsewhere; this review is about what the reply says and does.
- **Scoring on outcome.** A reply that happened to convert can still be poor, and a good reply can meet silence. Judge the reply against the ask.
- **Sampling only the best or worst.** Pull a mix, or the findings will mislead.
- **One template for every request type.** A pricing question, a partnership inquiry and a content download need different openings and next steps.
- **Stacking asks.** Several questions and links in one reply make answering hard. Offer one step.
- **Fake personalization.** Inserting a name or company field is not relevance. Reflect something the person actually said.
- **Ignoring follow-through.** A promise in the first reply that nobody tracks damages trust.
- **Rewrites without owners.** New templates decay when nobody maintains them.
- **A one-off audit.** Without a scheduled spot-check the same drift returns.
- **Reviewers scoring their own replies.** Keep scoring independent.

## Example prompts

- "Review a sample of our recent demo request replies and tell me which ones missed what the person asked."
- "Score our first responses to pricing questions and rewrite the weakest template."
- "Build a rubric and a recurring spot-check routine for inbound first replies, with owners."
- "Our contact-form replies all sound the same. Audit them and draft request-type-specific versions."
- "Here are some inbound requests and the replies sent. Find the weak patterns and propose rules for each request type."
