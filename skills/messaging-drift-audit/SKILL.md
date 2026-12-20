---
name: messaging-drift-audit
description: "Use this skill to compare how the team actually describes the product across the website, decks, emails and rep calls against the agreed messaging, then rank and assign fixes. Run it after a launch or repositioning, or whenever buyers seem to receive mixed signals."
license: MIT
metadata:
  title: "Messaging Drift Audit"
  category: "content-copy"
  author: "noah"
  summary: "Compare how the team actually describes the product across channels against the agreed messaging, then fix the gaps that confuse buyers."
  tags: "messaging, consistency, audit, brand voice"
  version: "1.0"
  updated: "2026-12-19"
---
# Messaging Drift Audit

## When to use

- Buyers repeat different descriptions of what the product does, or ask questions that show they received mixed signals.
- A launch, rebrand or repositioning has shipped and you need to confirm the new language reached every surface.
- Sales, marketing and customer success each tell the story their own way and nobody can say which version is correct.
- The messaging framework exists, but pages, decks and templates were edited over time without reference to it.
- You are handing messaging ownership to a new owner and want a clear baseline first.

Use a different skill when you need to build the core narrative from scratch or when you only need to edit a single piece of copy. This skill checks consistency across all surfaces, and it is meant to be repeated.

## What you need

Ask for these before starting:

1. **The agreed messaging:** the core narrative, the value pillars, approved product and feature terms, the named audiences, and any claims that are allowed or banned. If this is out of date or disputed, say so now, because the audit measures against it.
2. **A list of surfaces:** website pages, product pages, pricing page, sales decks, outbound email sequences, ads, social profiles, review-site listings, partner pages, onboarding emails, support articles, and call recordings or call notes from reps.
3. **Access to samples:** current live copy, not remembered copy. For rep calls, recordings, transcripts or call summaries.
4. **Audience segments:** who each surface is meant for, so you can tell intentional adaptation from accidental drift.
5. **Owners:** who controls each surface, even if informally.
6. **Constraints:** which surfaces are locked, which need legal review, and what the team can realistically change soon.

## Process

1. **Fix the reference.** Restate the core narrative in a short paragraph, list the value pillars, and write a glossary of approved terms (product names, feature names, category label, audience labels). Note any ambiguous items in the framework. If readers interpret the same pillar differently, resolve it before you tag anything.
2. **Define what counts as drift.** Agree on the categories you will log:
   - *Claim drift:* a promise or benefit that is not in the framework, or one that contradicts it.
   - *Term drift:* different names for the same thing, or the same name for different things.
   - *Audience drift:* copy that speaks to a different buyer, company size or use case from the one intended.
   - *Category drift:* the product placed in a different market category from surface to surface.
   - *Emphasis drift:* a pillar that is missing, buried or replaced by a minor point.
   - *Tone drift:* a voice that clashes with the agreed brand voice.
3. **Collect samples per surface.** Pull a representative set from each channel. Capture the exact wording, the location, the date you captured it and the intended audience. For rep calls, pull how the opening pitch, the problem statement and the differentiators are actually spoken. Do not paraphrase while collecting; paraphrase hides drift.
4. **Tag each sample.** For every sample, record which pillar it supports, which terms it uses, which audience it addresses and which claims it makes. Mark each item as aligned, adapted on purpose, or drifted. Quote the divergent phrase next to the matching line in the framework.
5. **Look for patterns.** Group the drifted items. Often one old phrase appears in many places, or one team consistently uses its own vocabulary. Patterns point to a root cause such as an old template, a missing glossary or an unowned surface. Fix the root cause first, then handle the remaining instances.
6. **Rank the gaps.** Score each gap on how visible it is to buyers, how early in the buying journey it appears, how strongly it contradicts the core narrative, and how hard it is to fix. Put high-visibility, high-contradiction, low-effort items at the top. Contradictions of claims that carry legal or compliance risk go to the top regardless of effort.
7. **Decide the right fix.** For each ranked gap choose one: rewrite the surface to match the framework, update the framework because the surface reflects a sounder message, add a term to the glossary, or accept the variation as a deliberate adaptation and document it. Drift is sometimes a signal that the framework is wrong, so treat that as a legitimate outcome.
8. **Assign owners and dates.** Every surface gets a named owner and every fix gets a single accountable owner. Agree on realistic due dates with the owners instead of announcing them.
9. **Share findings without blame.** Present the drift log with quoted examples side by side. Focus on what buyers would experience, not on who wrote what.
10. **Set a recurring check.** Choose a cadence, a light sample set for routine checks, and a trigger list (launch, pricing change, new segment, rebrand) that forces an extra pass. Put the check on the owners' calendars and keep the glossary as the shared reference.

## Output format

```
Messaging Drift Audit

Reference
Core narrative: [short paragraph]
Value pillars: [list]
Approved terms: [term: meaning, one line each]

Scope
Surfaces reviewed: [list]
Samples per surface: [description]
Date captured: [date]

Drift log
| ID | Surface | Quoted wording | Framework item it conflicts with | Drift type | Buyer visibility | Verdict |
|----|---------|----------------|----------------------------------|------------|------------------|---------|

Patterns and root causes
- [pattern]: [likely cause]

Ranked fixes
| Rank | Gap ID(s) | Fix chosen | Owner | Due | Notes |
|------|-----------|------------|-------|-----|-------|

Framework questions
- [places where the framework itself is unclear or outdated]

Surface ownership
| Surface | Owner | Check cadence |
|---------|-------|---------------|

Recurring check
Cadence: [description]
Sample set: [description]
Triggers for an extra pass: [list]
```

## Quality checklist

- Every drift item quotes the actual wording and names the framework item it conflicts with.
- Samples come from live copy and real calls, not from memory or from documents that were never published.
- Intentional adaptation for a segment is separated from accidental drift.
- Each ranked fix has a single owner and a due date.
- Rankings explain the reasoning in terms of what the buyer sees.
- Patterns and root causes are named, not just individual instances.
- Framework problems are reported as framework questions instead of being forced into surface fixes.
- Every surface in scope has an owner and a check cadence.
- Nothing in the report assigns fault to individuals.

## Common mistakes

- **Auditing against a framework nobody agrees with.** If the reference is disputed, the log becomes an argument. Settle the reference first.
- **Skipping spoken channels.** Websites are easy to read, so teams audit only them. Rep calls and demos often carry the largest divergence, so sample them too.
- **Treating all variation as an error.** Different segments need different emphasis. Log it as adaptation and keep the core claims intact.
- **Fixing instances, not causes.** Rewriting one page while the old template keeps producing new copies guarantees the drift returns. Repair the template and the glossary.
- **Flat lists with no ranking.** A long list without priorities is not acted on. Rank by what buyers see first.
- **Paraphrasing samples.** Summaries smooth over the exact words that cause confusion. Quote them.
- **No owner for a surface.** Unowned surfaces drift unchecked. Name someone, even if the role is shared.
- **One-off audits.** Without a recurring check and triggers, the next launch resets the problem.
- **Public blame.** Naming authors makes teams defensive and hides future drift. Show buyer impact.

## Example prompts

- "Here is our messaging framework and samples from the site, the main deck and our email sequences. Build a drift log and rank the gaps."
- "Our reps describe the product differently from the homepage. Use these call transcripts to tag where the language diverges from our value pillars."
- "We just repositioned. Audit these surfaces for old category language and give me a fix list with owners."
- "Turn this drift log into a ranked fix plan and propose a recurring check we can run each quarter."
- "Review these pages and tell me which differences look like deliberate segment adaptation and which look like accidental drift."
