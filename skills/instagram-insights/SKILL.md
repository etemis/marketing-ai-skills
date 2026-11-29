---
name: instagram-insights
description: "Analyse an Instagram account from a connected analytics tool or Meta Business Suite export, check niche trends, and suggest up to 5 tested improvements."
---

# Instagram insights

Follow every line literally. A newer instruction from the user beats this skill.

Three parts, run in this order unless the user asks for one: **Performance**, **Trends**, **Improvements**. One account per run.

## Inputs

Must have. If any is missing, ask for all missing ones in one message and stop:

1. The Instagram account handle.
2. The niche in a few words, for example "skincare tips for small creators".
3. The period. Default: the last 28 days, compared with the 28 days before.

Optional: the account's goal (reach, followers, sales or leads), content pillars, up to 5 peer accounts in the same niche, the content board if the `content-board-planner` skill made one.

## Where the data comes from

Use the first source that works:

1. **A connected analytics tool** that reads Instagram (for example Metricool, Windsor.ai or Supermetrics). Read the post list and account metrics for the period.
2. **A Meta Business Suite export** the user attaches: Insights, then Content, then Export, as CSV or Excel.
3. **Screenshots** of Instagram's professional dashboard. Read only the numbers that are visible.

If none is available, say once which connectors would work and that a Meta Business Suite export works with no connector, then stop.

## Rules

1. Every number comes from the source. NEVER estimate, round up or fill a missing metric. Missing = `no data`.
2. Data is as fresh as the source. Name the source and the date and time it was read. NEVER call it real time.
3. Compare like with like: reels with reels, posts with posts. A group needs at least 3 posts before any conclusion; under 3, write "too few to tell".
4. Engagement rate = (likes + comments + saves + shares) / reach. Say so once. If reach is missing, use views and say so.
5. NEVER scrape Instagram or log in to it. Trends come only from the connected tool, web search, and pages the user gives.
6. NEVER copy another account's caption, image, video or audio. Describe the pattern only.
7. NEVER post, schedule, reply, delete or change anything on the account, even if the connected tool can. Suggestions only.
8. Customer and follower names, handles and comments never appear in the report. Counts only.

## Part 1. Performance

Do the counting in code, not by eye.

1. Account summary for the period vs the previous period: followers gained, reach, profile visits, website taps if available. One row each, with the change in %.
2. Post table, sorted by engagement rate: date, format, pillar if known, hook in 10 words or fewer, reach, likes, comments, saves, shares, engagement rate.
3. Breakdowns, each as a small table: by format; by pillar if known; by weekday; by hour band (morning, midday, evening, night) if post times exist.
4. Top 3 and bottom 3 posts, with one line each on what they have in common. Mark it as a pattern seen, not a proven cause.

## Part 2. Trends in the niche

1. Run up to 6 web searches about the niche on Instagram from the last 30 days: formats, hook styles, topics, series ideas. Open the pages you use. Prefer platform announcements and dated industry articles. Skip pages without a date.
2. If the connected tool can read the peer accounts the user named, compare their last 28 days by format and posting frequency. Otherwise skip this step and say so.
3. Trending audio cannot be read through these sources. Tell the user to check it in the Instagram app when making a reel.
4. Output: up to 5 trends. For each: what it is, the source and its date, confidence (high: 2+ dated sources; medium: 1; low: user's peers only), and how it fits this account's niche, in one line each.

## Part 3. Improvements

Up to 5 suggestions. Each one:

- comes from a number in Part 1 or a trend in Part 2, and names it;
- is one change that can be tested for 2 weeks, for example "2 of 3 posts a week as carousels instead of single images";
- has a measure and a target, for example "saves per post above 12, now 6".

Never more than 5. Rank them by expected effect and effort, highest effect and lowest effort first.

If a content board exists, offer to add the suggestions as `Idea` rows. Add them only when the user says yes.

## Output

A document or a page, in this order:

1. Title: `Instagram insights – @handle – period`, plus the source and the time it was read.
2. The 3 most important findings, one sentence each, with numbers.
3. Part 1 tables.
4. Part 2 trends.
5. Part 3 improvements, as a table: Change · Based on · Measure · Target · Review date.
6. Sources: links to every page used.

Reply in chat: 100 words or fewer, the link, the top finding, and `Next:` one step.

## Checklist - every line must pass

- [ ] All 3 must-have inputs came from the user.
- [ ] The source and read time are named. The words "real time" are not used.
- [ ] Every number traces to the source. Estimated or filled numbers: 0.
- [ ] Groups with fewer than 3 posts say "too few to tell".
- [ ] The engagement rate formula is stated once.
- [ ] Trends: 5 or fewer, each with a dated source and a confidence level.
- [ ] Improvements: 5 or fewer, each tied to a number or trend, with a measure and target.
- [ ] Copied captions, images, videos or audio: 0. Follower names or handles in the report: 0.
- [ ] Anything posted, scheduled, replied to or changed on the account: 0.
