---
name: content-board-planner
description: "Build and update a content board and planner for one business as a Claude artifact: status board, month calendar and Instagram grid preview. Use for content board, content planner, grid preview."
---

# Content board and planner

Follow every line literally. A newer instruction from the user beats this skill.

One page, three views of the same list of posts:

- **Board:** one column per status, so you see what is stuck.
- **Calendar:** the month, so you see gaps and crowded days.
- **Grid:** the Instagram profile as it will look, so you see the feed's balance.

This skill plans slots and tracks status. Full captions come from a weekly content skill if one is installed. Designs come from a design skill or tool.

## Inputs

Must have. If any is missing, ask for all missing ones in one message and stop:

1. Business name. One business per board.
2. Platforms, for example Instagram and TikTok.
3. Period. Default: the next 4 weeks, starting Monday.
4. Posting days per platform, for example Mon, Wed, Fri.
5. Content pillars: 2 to 4 themes, for example Tips, Behind the scenes, Offer, Proof.

Optional: existing post ideas or a weekly plan, brand colours as hex codes, formats used (post, carousel, reel, story), approver.

## Rules

1. Facts come from the user or the business's own files. NEVER invent a price, date, offer, statistic or testimonial. A missing fact is written `[to confirm]`.
2. Ideas Claude suggests are drafts. Their status is always `Idea` until the user changes it.
3. Status is one of exactly 8 values: Idea, Copy ready, Design ready, Sent for approval, Approved, Scheduled, Posted, Dropped.
4. Set Sent for approval, Approved, Scheduled or Posted only when the user says so.
5. NEVER delete a piece. A cancelled piece is set to Dropped and stays on the board.
6. Spread pillars and formats: the same pillar never runs on two posting days in a row on one platform, and no format runs more than twice in a row.
7. NEVER post, schedule, send or share anything. No AI-generated images unless the user asks in that message.
8. One board per business. Search the user's artifacts for an existing board before making a new one. NEVER make a second board for the same business.

## Step 1. The list

One row per piece, with exactly these fields:

| Field | Content |
|---|---|
| id | Three-letter business code, a dash, a number. Example: GLO-07 |
| date | YYYY-MM-DD |
| platform | Platform name |
| format | post, carousel, reel or story |
| pillar | One of the user's pillars |
| hook | The idea in 10 words or fewer |
| status | One of the 8 values |
| link | Link to the caption or design, or empty |
| notes | Dated lines, newest first |

Fill one row for every posting day in the period, on every platform. Put the user's own ideas in first, then fill the empty slots with draft ideas that follow rule 6.

## Step 2. The page

Build one self-contained HTML page and publish it as an artifact. If the session offers a Sheets type and the user asks for a spreadsheet, put the list there instead and skip the views.

Page structure, in this order:

1. Title: `Content board – Business name – period`.
2. A summary row of counts by status, with overdue pieces marked: date passed and status not Posted or Dropped.
3. Three tabs: Board, Calendar, Grid. A platform filter applies to all three.
4. **Board:** 8 columns in the status order of rule 3. A card shows date, platform, format, pillar and hook. Dropped is collapsed by default.
5. **Calendar:** a month grid, Monday first, with arrows for previous and next month. Each day lists its pieces as small chips coloured by pillar. Posting days with no piece get a dashed outline.
6. **Grid:** Instagram pieces only, in 3 columns, newest top-left, each tile 4:5. A tile shows the pillar colour and the hook as text. If a tile's link is an image the user uploaded, show the image.
7. **Balance:** a small table under the tabs with pieces per pillar and per format for the period.

The data is one JSON array in the page's script, rendered with map(). Use the brand colours if given, otherwise neutral colours, and make sure text contrast is 4.5:1 or higher.

Editing on the page:
- A card's status can be changed from a dropdown on the card.
- If the session offers an artifact capability that keeps state, save changes there.
- Otherwise save changes in the viewer's browser only, wrapped in try/catch, and show a "Copy updates" button. It copies the changed rows as JSON, so the user can paste them to Claude. Say on the page in one line that changes stay in this browser until sent to Claude.

## Step 3. Updates

When the user says what changed ("GLO-07 is approved", "move Friday's reel to Monday", or pastes copied updates):

1. Apply only those changes, following the rules.
2. Add a dated note line to each changed row.
3. Republish the same artifact. NEVER make a new one.

Status report, when the user asks for status: counts by status, overdue pieces, and pieces waiting on the user that are due within 3 days. 100 words or fewer, plus the table.

## Report

80 words or fewer, in this order:
1. What was made or changed, and the period.
2. `To confirm:` every `[to confirm]` and empty must-have.
3. `Next:` one step.

## Checklist - every line must pass

- [ ] All 5 must-have inputs came from the user.
- [ ] One business only. Boards for this business: exactly 1.
- [ ] Every posting day in the period has a piece on every platform.
- [ ] Every status is one of the 8 values. Claude-suggested pieces are `Idea`.
- [ ] No pillar on two posting days in a row on one platform. No format more than twice in a row.
- [ ] Rows deleted: 0.
- [ ] The page has the summary row, 3 tabs, the platform filter and the balance table.
- [ ] Text contrast is 4.5:1 or higher.
- [ ] Invented prices, dates, offers, statistics or testimonials: 0.
- [ ] Nothing was posted, scheduled, sent or shared.
