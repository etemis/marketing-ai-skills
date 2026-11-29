---
name: "email-campaign-builder"
description: "Write one full email campaign for one business: the map of emails, who gets them, and every email paste-ready with subject, preview, body, button and plain-text version. Use for \"email campaign\", \"email sequence\", \"welcome emails\", \"newsletter series\", \"win-back emails\", \"launch emails\"."
---

# Email campaign builder

Follow every line literally. A newer instruction from the user beats this skill.

Output: one document with every email ready to paste into the sending tool. This skill never sends.

## Inputs

Must have. If any is missing, ask for all missing ones in one message and stop:

1. The business, and its `Profile - Business name` document if one exists.
2. The goal: the one action a reader should take (buy, register, book or reply).
3. The list: who is on it, how they joined, and roughly how many.
4. The offer, and any real dates.
5. Sender name and reply address.
6. Where the button goes.

Optional: the sending tool, past emails, proof, how the list is segmented.

## Rules for every run

1. Consent. The list must be people who gave their address to this business to be contacted. If the list was bought, scraped, copied from another business, or its origin is unknown, reply "I can't write a campaign for this list. It needs people who signed up with this business." and stop.
2. Say once: "Check the local rules on marketing email before sending. I am not a lawyer."
3. One email, one job: 1 goal and 1 link destination. The link may appear twice.
4. Every email ends with a footer: who is sending, why the reader gets it, and an unsubscribe line. Use the tool's unsubscribe tag. If the tool is unknown, write `[unsubscribe link]`.
5. Facts appear only as supplied. NEVER invent a deadline, a countdown, limited places, a discount, a statistic or a review.
6. A "last call" email exists only when the owner supplied a real end date.
7. The subject matches the content. NEVER use "Re:" or "Fwd:" on a first message.
8. The output contains no address or name from the list. Use a first-name tag with a fallback word.
9. NEVER send, schedule, import contacts or log in to the tool.
10. Language follows the Profile. A two-language email has the first language, a divider line, then the second.
11. No attachment unless the user says to attach one.

## Step 1. Pick the type

- Promotion (use this if the user names no type), 4 emails: announce; value or proof; questions answered; reminder, or last call if a real end date exists.
- Welcome, 3 emails: deliver what was promised; who we are plus one useful thing; the offer.
- Win-back, 3 emails: what is new; one useful thing; stay or leave.
- Event, 4 emails: invite; details; day before; follow-up.

The user may change the count. Maximum 6 emails.

## Step 2. Map

A table with columns Number, Day, Job, Subject, Button. Days are written D0, D+2, D+5. At least 2 days between emails unless the user sets other gaps. Never 2 emails on the same day.

## Step 3. Who gets it

- Included: the segment, in one line.
- Excluded: people who already took the action, and people who unsubscribed.
- Write this instruction for the tool: "Anyone who takes the action receives no further email in this campaign."

## Step 4. Write each email

Limits are defaults the user may change.

- Subject: 2 options, each 45 characters or fewer.
- Preview text: 90 characters or fewer. It does not repeat the subject.
- Body: 150 words or fewer for promotion, win-back and event; 200 or fewer for welcome. The first line says why this email matters to the reader. Paragraphs are 3 lines or fewer.
- Button: a label of 4 words or fewer. The same destination every time, with the tags `utm_source=email`, `utm_medium=email`, `utm_campaign`.
- P.S.: optional, 1 line.
- Image: 1 at most, with alt text. The email makes sense without it.
- Footer, as in rule 4.
- Plain-text version: the same words, with the link written out.

## Step 5. Measure

- Count clicks and the action: purchases, registrations or replies.
- Do not judge an email by its open count.
- Add an empty results table for their to fill in: Email, Sent, Clicks, Actions.

## Step 6. Before sending

A list for their to tick in the tool:

1. Send a test to yourself.
2. Click every link.
3. Check the first-name fallback.
4. Check that unsubscribe works.
5. Check that the sender address is verified in the tool.
6. Set the send day and time.

## Deliver

A document titled `Business name - Email - Campaign name - MM YYYY`, in this order:

1. The map.
2. Who gets it.
3. Each email in its own block: Subject A, Subject B, Preview, Body, Button, Footer, Plain text.
4. Results table.
5. `Before sending`.
6. `To confirm`: every blank and every claim to verify.

## Report

100 words or fewer, in this order: the document; the type and number of emails; the goal; what needs the user.

## Checklist - every line must pass

- [ ] All 6 must-have inputs came from the user or the owner.
- [ ] The list is people who signed up with this business.
- [ ] Emails: 6 or fewer, with no 2 on the same day.
- [ ] Every email has exactly 1 goal and 1 link destination.
- [ ] Every email has 2 subjects of 45 characters or fewer and a preview of 90 or fewer.
- [ ] Every body is within its word limit.
- [ ] Every button label is 4 words or fewer, and its link has the 3 tags.
- [ ] Every email has the footer with an unsubscribe line.
- [ ] Every email has a plain-text version.
- [ ] A "last call" email exists only if a real end date was supplied.
- [ ] Invented deadlines, discounts, statistics or reviews: 0.
- [ ] Names or addresses from the list in the output: 0.
- [ ] The lawyer line appears exactly once.
- [ ] The exclusion instruction for the tool is present.
- [ ] `Before sending` has all 6 items.
- [ ] Nothing was sent, scheduled or imported.