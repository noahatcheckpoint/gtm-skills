---
name: taste-brief-for-ai-brainstorm-partner
description: "Use this skill when you want an AI assistant to brainstorm campaign, outreach or gifting ideas for a specific customer and the default answers are generic lists. It guides you through writing a reusable taste brief and running a round-based brainstorm that you refine over time."
license: MIT
metadata:
  title: "Build a Taste Brief for an AI Brainstorm Partner"
  category: "gtm-strategy"
  author: "noah"
  summary: "A step-by-step process for writing a taste brief that turns a generic AI chat into a opinionated brainstorming partner for customer-specific ideas."
  tags: "AI agents, brainstorming, personalization, prompt design, taste"
  version: "1.0"
  updated: "2026-12-15"
---
# Build a Taste Brief for an AI Brainstorm Partner

## When to use

- You are brainstorming a campaign, outreach angle, gift, event or follow-up for one specific customer or a tight segment, and the assistant keeps returning bland lists.
- You are an AE preparing a thoughtful touch for a champion, an executive sponsor or a renewal contact.
- You are a founder or marketer who brainstorms often with the same assistant and wants the results to stay consistent across sessions.
- You want the assistant to challenge weak ideas and ask questions before it proposes anything.
- You have taste, instincts and past reactions in your head and need to get them onto the page.

This skill covers writing the brief and running the conversation loop. It does not cover buying, shipping or executing the ideas, and it does not replace talking to the customer.

## What you need

Ask for anything missing before you start. If a point is a guess, label it as a guess inside the brief.

1. **The recipient:** role, company type, what they care about, how they communicate, and what they do outside work if you know it with confidence.
2. **Observed tastes:** things they have praised, shared, asked about or bought. Prefer behavior you saw over assumptions.
3. **Past reactions:** earlier touches, emails, gifts or campaigns, and how the person actually responded, including silence.
4. **Things to avoid:** topics, tones, formats, cliches, anything that would feel intrusive, generic or off-brand.
5. **Your quality bar:** what a good idea looks like to you, what makes you say "that is us", and what makes you roll your eyes.
6. **Constraints:** budget range in plain terms, timing, approval needs, privacy limits, and any rules about what you can offer a customer.
7. **The goal:** what the idea should accomplish, such as deepening trust, reviving a stalled thread or celebrating a milestone.

## Process

1. **State the brainstorm job.** Write one sentence: the person, the moment and the intended effect. Example shape: for [recipient], at [moment], we want [effect] without [risk].
2. **Write the recipient section.** Describe who they are in a short paragraph, then list specific signals as bullets. Mark each signal as observed, reported by someone else, or assumed. Drop anything you would be uncomfortable explaining to the recipient.
3. **Record past reactions.** For each earlier touch, write what you did, what happened and your read on why. Include flops. A flop with a reason is the most useful line in the brief.
4. **Write the avoid list.** Name concrete things to stay away from, plus the pattern behind them. For example, if branded merchandise falls flat, write that and say what feels better.
5. **Define your quality bar.** Write four to six criteria in your own voice. Good criteria are testable: Is it specific to this person? Does it show we listened? Could a competitor send the same thing? Is the reasoning easy to say out loud?
6. **Give the assistant a point of view.** Tell it to act as a opinionated collaborator with a taste of its own: prefer fewer, sharper ideas, say which one it would pick and why, and name the weakest idea in its own set. Explicitly grant permission to disagree with you, to call a premise shaky and to say "this does not fit the brief."
7. **Set the conversation rules.** Add instructions for the loop:
   - Round one: ask clarifying questions before proposing anything, and stop to wait for answers.
   - Round two: propose a small set of ideas, each with a short reason tied to a line in the brief.
   - Round three: react to your feedback, combine or discard, and sharpen the favorite into a concrete plan.
   - Always flag any assumption it had to make.
8. **Run round one.** Paste the brief and answer the assistant's questions. Notice which questions it asks that you had not considered; those are gaps in the brief. Add them.
9. **Run round two.** Read the proposals against your quality bar, not against your mood. React in specific terms: keep, kill or change, with a reason for each. Ask it to explain any idea whose reasoning feels thin.
10. **Run round three.** Choose one direction and ask for the plan: what it is, why it fits, what could go wrong, and a fallback. Ask for a plain-language rationale you could tell a colleague.
11. **Pressure test.** Ask the assistant to argue against the chosen idea as if it were the recipient. Fix or drop what does not survive.
12. **Record what worked.** After the idea is used and you see the reaction, update the brief: add the new past reaction, move assumptions to observed or remove them, extend the avoid list and sharpen the quality bar. Date each change so the brief stays trustworthy.
13. **Reuse and fork.** Keep a base brief with your own voice and quality bar, and a separate recipient section for each person. Start new sessions by pasting both.

## Output format

Produce the brief as a single reusable block:

```
Brainstorm job
For [recipient], at [moment], we want [effect] without [risk].

Recipient
- Summary:
- Signals (observed / reported / assumed):

Past reactions
| What we did | What happened | Our read on why |

Avoid
- Item and the pattern behind it:

Quality bar
1.
2.
3.

Point of view and permissions
- Act as:
- You may challenge:
- Pick a favorite and name the weakest idea:

Conversation rules
- Round one: questions only
- Round two: a few ideas, each with reasoning tied to the brief
- Round three: refine one into a plan, with risks and a fallback

Constraints
- Budget, timing, approvals, privacy:

Change log
- Date, what was learned, what changed in the brief:
```

After a session, also keep a short result note: the idea chosen, the reasoning, the recipient's reaction and the edits made to the brief.

## Quality checklist

- Every signal about the recipient is tagged as observed, reported or assumed.
- Past reactions include at least one thing that did not work, with a reason.
- The avoid list names patterns, not only single items.
- The quality bar is written as testable questions in your own voice.
- The assistant has explicit permission to disagree and is told to ask questions first.
- Proposed ideas each cite the part of the brief that supports them.
- Constraints are stated, and nothing in the brief would embarrass you if the recipient saw it.
- The brief was updated after the idea was used, with a dated change entry.

## Common mistakes

- **Writing a profile instead of a taste brief.** Job titles and company facts do not guide taste. Add reactions, preferences and reasons.
- **Treating assumptions as facts.** An unmarked guess steers every idea. Label it or cut it.
- **Skipping the questions round.** Without it the assistant fills gaps with generic defaults and you get a list again.
- **Asking for many ideas.** A long list invites shallow ones. Ask for a few, with reasoning and a recommended pick.
- **Accepting agreeable answers.** If the assistant praises everything, restate its permission to challenge and ask for the weakest idea and the strongest objection.
- **Vague feedback.** Saying "not quite" teaches nothing. Say which criterion failed and why.
- **Never updating the brief.** The loop only compounds if results flow back in. Record outcomes, including failures.
- **Over-personal sourcing.** Do not include private details you were not meant to know. Personalization that feels like surveillance damages trust.
- **One brief for everyone.** Keep your voice and bar shared, but write each recipient section separately.

## Example prompts

- "Here is my taste brief for a champion at a mid-size SaaS customer. Before suggesting anything, ask me the questions you need answered."
- "Using this brief, propose a few ideas for a renewal thank-you. For each, cite the line in the brief that supports it, then tell me which one you would pick and which is weakest."
- "Argue against this idea as if you were the recipient. What would make them feel it was generic or intrusive?"
- "Help me turn these notes about past campaigns and reactions into the past reactions table and an avoid list."
- "The idea landed well and they replied warmly. Update the brief: what should move from assumed to observed, and what should I add to the quality bar?"

## Sources
Inspiration only, not evidence or endorsement.
- Post by @lennysan: https://x.com/lennysan/status/2132573122163519985
