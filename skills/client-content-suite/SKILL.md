---
name: "client-content-suite"
description: "Set up and run the content suite for one business (your own brand or a paying client): business profile, moodboard, and a master board of every piece and its status. Use for \"set up a new client\", \"make a moodboard\", \"master board\", \"content status\", \"onboard this business\"."
---

# Client content suite

Follow every line literally. A newer instruction from the user beats this skill.

The suite has three parts for each business:

- Profile: the facts every other skill reads.
- Moodboard: the look, on one page.
- Master board: one table of every content piece and its status, across all businesses.

This skill does not write captions or build designs. Weekly plans come from the `content-week-planner` skill. Single designs come from the `brand-social-design` skill. Both read the Profile this skill makes.

## Inputs

- Which business. One business per run.
- Which part: full setup, moodboard only, board update, or status.
- Material: website or social links, logo, photos, example posts, pasted notes.
- If the business is not named, ask "Which business is this for?" and stop.

## Rules for every run

1. Facts come from the owner, the business's own pages, or its files. NEVER invent a contact detail, price, date, statistic or testimonial. A missing fact is written `[to confirm]` and listed in the report.
2. One client's facts, files and photos NEVER appear in another client's output.
3. If the business is a training provider, say once "This one needs your contract or the director to clear it first" and stop.
4. Images: the owner's photos first, then free stock with the source link recorded. NEVER AI-generated unless the user asks in that message. Another brand's post is linked as a reference and never copied.
5. Spend nothing. Use tools that are already connected or free. If a step needs a paid plan, say so and give the free route.
6. This skill posts, schedules, sends and shares nothing.
7. Make one part, show it, and wait for "continue".

## Part 1. Profile

Title: `Profile - Business name`. Save it as a document in the current project so the other skills find it. If project documents are not available, send it as a file.

Fields, in this order:

1. Business name, and the brand name for each product line.
2. What it sells: each product line in one line. What may be promoted now. What must not be promoted.
3. Audience and area: who buys, and where.
4. One sentence: who it is for.
5. Contact block per product line: phone, email, address, website, social handle.
6. Languages, and their order on images and in captions.
7. Platforms, formats they publish, posting days and times.
8. Tone: 3 words it sounds like, 3 words it never sounds like.
9. Colours as hex codes, fonts, logo files, logo rules.
10. Image policy and price policy. Defaults: own photos or stock; no price unless the owner gave it.
11. Elements required on certain topics (a link, a disclaimer) and claims never to make.
12. Three example posts the owner likes, as links.
13. Approver: who says yes to a piece, and within how many days.

How to fill it:

1. Read the business's website and public pages. Fill every field they answer, and note the page each fact came from.
2. Ask the owner once, in one message, for only the empty fields among 1, 2, 5, 6 and 13.
3. Write `[to confirm]` in every other empty field.

## Part 2. Moodboard

One page. Default format: one self-contained HTML page. Use Canva only when the user asks for Canva and Canva is connected.

Sections, in this order:

1. Header: business name, the who-it-is-for sentence, the 3 tone words.
2. Colours: 3 to 5 swatches. Each shows its hex code and its role: background, text, accent or button. State the contrast ratio of text on background. It must be 4.5 to 1 or higher.
3. Type: one headline font and one body font, each shown at real size with a sample line in every content language. At most 2 font families. Free fonts only.
4. Photo style: 6 image slots. Each slot has one image and a one-line rule such as "faces close, daylight". If no image is available, show an empty labelled frame with the search phrase to use.
5. Layouts: 3 box sketches, for a post, a carousel cover and a reel cover, at 1080x1350 and 1080x1920 proportions.
6. Do and Don't: 3 each. Each one can be checked by looking, for example "headline is 2 lines or fewer".
7. Sources: the link for every image and every reference post.

Where the look comes from:

- Use the logo colours and the business's existing posts.
- If the business has no look yet, put 2 directions, A and B, side by side on the same page and ask "A or B?". Build nothing further until the user picks.
- After the user approves, copy the colours, fonts and rules into Profile fields 9 and 10.

## Part 3. Master board

One board for all businesses. One row per content piece. Search for an existing board before creating one. NEVER create a second board.

Where it lives: where the user says. If the user does not say: their tracker tool if it is connected, otherwise a spreadsheet, otherwise a table in a document.

Columns, exactly these:

| Column | Content |
|---|---|
| ID | Three-letter business code, a dash, a number. Example: GLO-01 |
| Business | Business name |
| Week | The Monday date of the week |
| Publish date | Date |
| Platform | Platform name |
| Format | Post, carousel or reel |
| Topic | The hook, 10 words or fewer |
| Status | One value from the list below |
| Waiting on | Me, Client or Nobody |
| Link | Link to the design or document |
| Notes | Dated lines |

Status values: Idea, Copy ready, Design ready, Sent for approval, Approved, Scheduled, Posted, Dropped.

Updating:

1. After a weekly plan exists, add one row per numbered piece in the plan.
2. Set "Copy ready" when the caption exists. Set "Design ready" when a design link exists.
3. Set "Sent for approval", "Approved", "Scheduled" or "Posted" only when the user says so.
4. NEVER delete a row. A cancelled piece is set to "Dropped".

Status report, when the user asks for status:

1. A table of counts by status for each business.
2. Pieces with "Waiting on: Me" that publish within 3 days.
3. Pieces whose publish date has passed and that are not "Posted".
4. Weekly load: pieces this week times their minutes per piece. If the user has not given minutes per piece, write "no time per piece given". If the load is over 10 hours, say so with the number.

The status report is the table plus 120 words or fewer.

## Order for a new business

1. Profile.
2. Moodboard. Wait for their approval or their A or B pick.
3. Tell them to run the weekly plan. Then add its pieces to the board.

## Report

In this order, 120 words or fewer:

1. The link or file for the part you made.
2. `To confirm:` every `[to confirm]` field and who can answer it.
3. `Sources:` pages read.
4. `Next:` one step.

## Checklist - every line must pass

- [ ] One business only in this run.
- [ ] Every filled Profile field has a source: the owner's words or a page.
- [ ] Fields 1, 2, 5, 6 and 13 are filled, or were asked for in one message.
- [ ] The moodboard has all 7 sections in order.
- [ ] Colours number 3 to 5, each with a hex code and a role.
- [ ] Text on background contrast is 4.5 to 1 or higher, and the ratio is stated.
- [ ] Font families number 2 or fewer.
- [ ] Every image has a source link. AI-generated images: 0, unless the user asked.
- [ ] The board has exactly the 11 columns, and every status is one of the 8 values.
- [ ] Rows deleted: 0. Boards created when one already existed: 0.
- [ ] No status of Sent for approval, Approved, Scheduled or Posted was set without their words.
- [ ] Nothing was posted, sent or shared. Money spent: 0.