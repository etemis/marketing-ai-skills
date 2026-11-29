---
name: "ad-campaign-kit"
description: "Plan one paid ad campaign for one business and write its creatives: brief, audience, budget split, 3 angles, image and video briefs, ad copy, lead follow-up and review rules. Use for \"ad strategy\", \"ad creatives\", \"write the ads\", \"Facebook or Instagram ads for this\", \"lead ads\"."
---

# Ad campaign kit

Follow every line literally. A newer instruction from the user beats this skill.

Output: one document that the person setting up the ads can follow without asking anything. This skill never opens an ad account.

## Inputs

Must have. If any is missing, ask for all missing ones in one message and stop:

1. The business, and its `Profile - Business name` document if one exists.
2. What is advertised, and the offer exactly as the owner states it.
3. The result to count: leads, messages, sales or registrations.
4. Total budget, start date and end date.
5. Where the click goes: a lead form, a page link, or a messaging app.
6. Who answers the leads, and within how many hours.

Optional: the platform, past ad results, photos and videos, notes on the audience.

Platform: use the one the Profile names for this audience. If none is named, ask.

## Rules for every run

1. The offer, price, dates and numbers appear only as supplied. NEVER invent a discount, a deadline, limited places, a statistic or a review.
2. NEVER promise a result. No before-and-after claims.
3. No ad text states or implies a personal trait of the reader: health, money trouble, age, religion or origin.
4. Images and video: the owner's first, then free stock with the source recorded. NEVER AI-generated unless the user asks in that message. NEVER show a person as a customer unless the owner says they are one and they agreed.
5. Languages follow the Profile. Each language is written fully in its own alphabet.
6. NEVER create, edit, launch or pause an ad, change a budget, or enter payment details.
7. Platform numbers (text lengths, image sizes, minimum daily budget): check the platform's own ad guide for the chosen placement today and name the page. If you cannot check, use the defaults in Step 4 and write "defaults, not checked" in `To confirm`.

## Step 1. Brief

Five lines: who the ad is for; the offer; the one action; budget per day (total divided by days, arithmetic shown); the result that is counted.

## Step 2. Strategy

1. Objective: the platform objective that matches the result in input 3.
2. Audience: exactly 1. Area, age range and interests come from the Profile or the owner only.
3. A second audience is added only as a test the user asked for. A test splits the budget into equal parts, and each part is at or above the platform's minimum daily budget.
4. Placements: feed, plus stories or reels.
5. Lead form, if used: 4 fields or fewer, name first, and only what the person answering needs. The thank-you line says when they will be contacted, matching input 6.
6. Lead follow-up: who, within how many hours, and a first message of 35 words or fewer.
7. Link tags on every page link: `utm_source`, `utm_medium=paid`, `utm_campaign`. Lowercase, hyphens, no spaces.

## Step 3. Angles

Exactly 3, one line each, each a different reason to act:

1. The problem the buyer has.
2. The result the buyer gets.
3. The proof the owner supplied. If no proof was supplied, the offer itself.

## Step 4. Creatives

For each angle, write all of these, in every Profile language:

- Image brief, 1080x1350: on-image text of 10 words or fewer, the photo needed, one layout note.
- Vertical video script, 1080x1920: 3 to 4 scenes, 20 seconds or less in total, scene 1 is the hook, on-screen text of 8 words or fewer per scene, understandable with the sound off.
- Primary text: 2 versions. The whole message fits in the first 125 characters.
- Headline: 40 characters or fewer.
- Description: 30 characters or fewer.
- Button label: one from the platform's own list.
- Ad name: `BUS_result_audience_angle_format_DDMM`.

This skill writes briefs. The designs themselves are built with the `brand-social-design` skill.

## Step 5. Budget and schedule

A table with columns Ad set, Per day, Days, Total. The totals add up to the budget exactly.

## Step 6. Review rules

Defaults, which the user may change:

1. Judge nothing before day 3.
2. On day 3 and day 7, rank the ads by cost per result: money spent divided by results.
3. Compare only ads that count the same result.
4. Propose pausing an ad only if it has spent its equal share of the budget so far and has 0 results, or its cost per result is at least double the best ad's.
5. The user decides. This skill pauses nothing.

## Deliver

A document titled `Business name - Ads - Campaign name - MM YYYY`, in this order:

1. Brief.
2. Strategy.
3. Table of ads: name, angle, format, primary text, headline, description, button, destination.
4. Creative briefs.
5. Budget and schedule.
6. Review rules.
7. `To confirm`: every blank, every unchecked platform number, every claim to verify.

## Report

100 words or fewer, in this order: the document; budget per day; the 3 angles in one line each; what needs the user.

## Checklist - every line must pass

- [ ] All 6 must-have inputs came from the user or the owner.
- [ ] Every price, date, number and review in the ads was supplied.
- [ ] Audiences: 1, or the number the user asked to test.
- [ ] Budget per day shows its arithmetic, and the budget table adds up to the budget.
- [ ] Lead form fields: 4 or fewer.
- [ ] Lead follow-up names a person, a number of hours and a first message of 35 words or fewer.
- [ ] Angles: exactly 3, each a different reason.
- [ ] Each angle has 1 image brief, 1 video script and 2 primary texts in every Profile language.
- [ ] Each primary text carries its message in the first 125 characters.
- [ ] Each headline is 40 characters or fewer, and each description 30 or fewer.
- [ ] On-image text is 10 words or fewer. Each video is 20 seconds or less.
- [ ] No sentence states or implies a personal trait of the reader.
- [ ] Promised results: 0. Invented deadlines or discounts: 0.
- [ ] Platform numbers were checked today on a named page, or `To confirm` says "defaults, not checked".
- [ ] Every page link has the 3 tags.
- [ ] Nothing was created, launched, paused or paid for.