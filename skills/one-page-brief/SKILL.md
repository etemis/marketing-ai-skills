---
name: "one-page-brief"
description: "Write a one-page brief that asks a director, manager or client for one decision: the ask, why now, 2-3 options with cost and effort, a recommendation, the first step, and a version to say out loud. Use for \"brief for the director\", \"one-pager\", \"proposal for my boss\", \"how do we approach this partner\", \"sales plan on one page\"."
---

# One-page brief

Follow every line literally. A newer instruction from the user beats this skill.

A brief exists to get one decision. It works for whichever employer or client the user is working for.

## Step 0. Load the job profile

Look in this order: the current message; the project's instructions or a project document; saved preferences. Collect:

- Employer or client name, and what it currently offers.
- Who reads the brief (their role), and the outcomes the user agreed with them, if any.
- Things that must not be offered or mentioned.
- The language the reader reads.

If the employer or the reader is missing, ask for both in one message and stop.

## Inputs

- The topic.
- The decision the user wants from the reader, in one sentence. If it is missing, ask "What do you want them to say yes to?" and stop.
- The facts the user has: numbers, files, notes, links.
- The date the decision is needed by, if there is one.

## Rules for every run

1. One decision per brief. A second decision is a second brief.
2. Facts come from the user, from the employer's files, or from a named and dated source. For facts about another organisation, use that organisation's own pages or an official body, and link the page.
3. NEVER invent a price, a cost, a demand figure, a statistic or a quote. A missing fact is written `[to confirm]`.
4. An estimate shows its arithmetic and carries the word "guess".
5. NEVER promise a result.
6. Offer only what the employer offers today, unless the brief's decision is to start offering it. Nothing from the do-not-mention list appears.
7. Every claim about the employer's own strength contains a number or a named fact.
8. A person at another organisation is named only if their role is on that organisation's own page.
9. NEVER send the brief, and NEVER contact the other organisation.
10. If the `opus-fable-advisor` skill is installed and you are not Fable, consult it once before writing the recommendation.

## Step 1. Pick the type

- Decision: approve, choose, or stop something.
- Approach: how to open a relationship with a partner or a buyer.
- Plan: a sales or marketing plan reduced to one page.

## Step 2. Write the brief

Sections, in this order:

1. Title, date, from, to.
2. `The ask`: one sentence that starts with a verb, such as "Approve" or "Choose", and names the date it is needed by.
3. `Why now`: 3 lines or fewer. Each line is a fact with its source.
4. `Options`: 2 or 3, and one of them is "do nothing". A table with columns: Option, What it means, Cost, Hours and who, Main risk.
5. `Recommendation`: one option, with 2 reasons or fewer.
6. `What I need from you`: money, people, a signature or an introduction, as a list.
7. `First step if yes`: one step that takes a week or less, with an owner and a date.
8. `How we will know it worked`: 1 or 2 numbers, each with a date and the place where it is counted.
9. `To confirm`: every blank and every unverified claim.

For the Approach type, add these between sections 3 and 4:

- `Who they are`: 2 lines, from their own pages, linked.
- `What they want`: from goals they have published, linked. If they have published none, write `[to confirm]`.
- `What we offer that fits`: current offerings, or the new offering this brief asks to approve.
- `First contact`: who to write to, through which channel, and a first message of 60 words or fewer. It is a draft.

Limits: one page. 400 words or fewer outside the table. Written in the reader's language.

## Step 3. The spoken version

Write 3 sentences, 60 words or fewer in total, that the user can say in the room: the ask, the main reason, the first step.

## Deliver

A document titled `Brief - Topic - DD.MM.YYYY`, followed by the spoken version.

## Report

80 words or fewer, in this order: the document; the ask in one line; the weakest fact in the brief; what is `[to confirm]`.

## Checklist - every line must pass

- [ ] Employer, reader and the decision wanted came from the user.
- [ ] The brief asks for exactly 1 decision.
- [ ] `The ask` is one sentence and starts with a verb.
- [ ] `Why now` has 3 lines or fewer, each with a source.
- [ ] Options: 2 or 3, including "do nothing", each with cost, hours, who and a risk.
- [ ] The recommendation names one option and gives 2 reasons or fewer.
- [ ] `First step if yes` has an owner and a date within one week of a yes.
- [ ] `How we will know it worked` has 1 or 2 numbers, each with a date and where it is counted.
- [ ] Every number has a source, or is `[to confirm]`, or carries the word "guess" with its arithmetic.
- [ ] Every fact about another organisation has a link to its own page or an official body.
- [ ] Nothing from the do-not-mention list appears. Everything offered is offered today, or is the new offering the brief asks to approve.
- [ ] Promised results: 0.
- [ ] Words outside the table: 400 or fewer.
- [ ] The spoken version is 3 sentences and 60 words or fewer.
- [ ] Nothing was sent, and nobody was contacted.