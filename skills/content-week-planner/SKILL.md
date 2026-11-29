---
name: "content-week-planner"
description: "Plan one week of social media content for any business, alternating formats, with on-screen text, captions, hashtags and calls to action ready to design."
---

# Content week planner

Follow every line literally. A newer instruction from the person always beats this skill.

Turns 'I need content for next week' into a numbered plan that can go straight to design, for whichever business you are working for.

## Step 0. Load the business profile

Look in this order: the current message; the project's instructions or a project document (operating manual, CLAUDE.md, brand guide); saved preferences. Collect:

- Product lines, and the brand name, tone, languages and contact block for each.
- What may be promoted now, and what must not be.
- Platforms, formats they publish, posting days and times.
- Target area and audience.
- Price policy (default: no price unless given in this conversation) and image policy (default: their own photos or stock, no AI-generated images unless they say so).
- Elements required on certain topics, and claims never to make.

If a field the plan needs is missing, ask once, in one message, for only those fields. Never guess contacts, prices or dates.

## Inputs

- The week (dates) and what to cover. Default: every active product line.
- Anything they want pushed: a launch, an event, a deadline.

## Step 1. Gather from their files, not from memory

1. The current list of products or services that may be promoted.
2. What is running or in stock now (schedule, calendar, inventory).
3. Demand signals: enquiries, waiting lists, best-performing past posts. Use counts only, never names or contact details.
4. The previous week's plan, so hooks and topics do not repeat.
5. Dated hooks (holidays, industry dates, product changes): verify each date on an official source and cite it. If you cannot verify it, drop it.

## Step 2. Lay out the grid

- Use their posting days. Default: Monday-Friday, everything scheduled in advance.
- Alternate formats (for example reel, carousel, post). No format twice in a row.
- Mix product lines across the week so none is bunched on one day.
- If there are fewer posting slots than product lines, the pushed line gets at most half the slots (rounded up), then the other lines take the rest in turn. List every line left out as 'not this week'.
- Use only the formats and platforms in the profile.
- One piece serves every platform in the profile, unless the profile says otherwise. A piece goes only to platforms whose profile lists its format; leave the others out for that piece and say so. Note any platform-specific change on the piece, such as the link going in the first comment.

## Step 3. Write each piece

Number the pieces 01, 02, ... Each one has:

- Date, format, product line, brand name
- Hook: the headline, at most 2 lines. It says who it is for, what they get and what to do.
- On-screen text. Post: intro line + 3-4 bullets. Carousel: every slide (3-5; a list carousel is cover + one per item + closing). Reel: 3-4 scenes, scene 1 is the hook.
- Caption, hashtags, call to action, contact block
- Photo needed, following the image policy

Caption format:

- Hook line: it says who it is for, what they get and what to do. 2-4 short value lines. Call-to-action line. Contact block.
- Several languages: one block per language in the profile's order, separated by a divider line, hashtags once at the end.
- 5-8 hashtags tied to the place, the brand and the topic. No generic global hashtags.
- The call to action is a real next step: apply, book, call, visit, buy. No engagement bait such as 'comment below' or 'tag a friend' unless they ask for it.
- If a platform limits reach for links in captions, put the link in the first comment and say so.
- Alt text per image, without naming or identifying anyone, and without details nobody has given (materials, colours, settings).

Never write:

- A price, fee or discount not given in this conversation.
- A date, statistic or testimonial they did not supply. Use a placeholder.
- A guarantee of results, or a legal or regulatory claim that did not come from them or the official text.

## Step 4. Deliver

- A document titled with the business name and the week's dates: in the person's document tool if one is set up, otherwise a Markdown (.md) file. Publishable text in the content languages; production notes in the language the person is writing in.
- First screen: a grid of day, piece number, format and product line.
- Last section `Before posting`: the placeholders only they can fill, and every claim to verify.
- If they asked only for captions, return them in the reply in the same format, without a document.

## Checklist - every line must pass

- [ ] Every product line they named is covered, or listed as 'not this week'.
- [ ] No format appears twice in a row.
- [ ] Each piece has all its fields; every carousel slide and reel scene is written out.
- [ ] Every Hook headline and every caption's hook line says who it is for, what they get and what to do.
- [ ] Contact block matches the product line on every piece.
- [ ] Every required language present on every piece that needs it.
- [ ] Search for currency symbols and codes: none unless the price was supplied.
- [ ] Nothing from the do-not-promote list.
- [ ] Required elements present on the topics that need them.
- [ ] Every external fact has a source link; anything unverified is under `Before posting`.
- [ ] Alt text and photo notes describe only what is known; no invented details such as materials or colours.

## Report

One line saying what the plan covers, then the grid, then what they must fill in or check. No recap of steps.