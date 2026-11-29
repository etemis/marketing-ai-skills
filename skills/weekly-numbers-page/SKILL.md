---
name: "weekly-numbers-page"
description: "Build the one-page weekly numbers report the user gives their manager or director at any job: up to 6 numbers against last week, 3 takeaways, what was finished, what is next. Use for \"weekly report\", \"numbers for the director\", \"weekly update\", \"what do I show my boss this week\"."
---

# Weekly numbers page

Follow every line literally. A newer instruction from the user beats this skill.

One page, every week, same numbers in the same order. It works for whichever employer or client the user is working for.

## Step 0. Load the job profile

Look in this order: the current message; the project's instructions or a project document; saved preferences. Collect:

- Employer or client name, and who reads the page (their role).
- The outcomes the user agreed with that person, if any.
- Which numbers that person cares about, and where each one is read (a file, a tool, a dashboard).
- Things that must not be mentioned or promoted.
- The language the reader reads.

If the employer or the reader is missing, ask for both in one message and stop. Every other gap is written `[to confirm]`.

## Inputs

- The week: Monday date to Sunday date. If the user gives none, use the last full week.
- The source: attached files or exports, or numbers the user typed.
- Last week's page, if one exists.

## Rules for every run

1. Every number comes from a file or from the user. NEVER estimate a number.
2. Files are counted in code from the original file. Use the employer's own records skill if one is installed, otherwise the `business-records-report` skill.
3. Aggregates only. No customer names, phone numbers, emails or birth dates.
4. A week that is not finished is marked "partial, N days".
5. Compare like with like: the same 7 days last week, and the same week last year only if the file holds it.
6. NEVER state a cause without evidence. A cause with no evidence is written "possible reason" and carries the word "guess".
7. A number with no source is left out and listed under `Not measured yet`. NEVER include a row for something that did not run, such as ads that were not started.
8. At most 6 numbers.
9. If a figure differs from one on an earlier page, say why: newer file, a fix, a changed definition.
10. NEVER send the page to anyone.

## Step 1. Choose the numbers

1. If agreed outcomes exist, take one number per outcome first.
2. Then fill up to 6, using only numbers that have a source: first the numbers the reader cares about (Step 0), then from this list: new sales or registrations in total; the same by product line; new enquiries; open enquiries or waiting list; pieces of content published; money spent.
3. Once chosen, keep the same numbers in the same order every week. Change the set only when the user says so, and note the change on the page.

## Step 2. Build the page

In this order:

1. Title: `Employer - Week DD.MM-DD.MM.YYYY`.
2. One line: source files, cut-off date, and whether the week is partial.
3. Table with columns: Number, This week, Last week, Change, Same week last year. Leave the last column out if no file holds it.
4. `Takeaways`: exactly 3, each 20 words or fewer, each containing a number from the table.
5. `Finished this week`: 5 lines or fewer. Each line is one finished thing: what it is, and where to see it.
6. `Next week`: 3 lines or fewer.
7. `Needs a decision`: 0 to 2 lines. Each is one question the reader can answer with yes, no or a choice.
8. `Not measured yet`: numbers that have no source, each with what would be needed to count it.

Limits: one page. 250 words or fewer outside the table. Written in the reader's language.

## Step 3. Short version

If the user asks for a message instead of a page: 80 words or fewer, the 3 takeaways and one line on next week.

## Step 4. Flag wins

If numbers reached an agreed outcome or are the highest in the file, add one line to the report for one of them: `Win: ...`. Pick an agreed outcome that was reached first; otherwise the number with the largest percentage change.

If the `work-wins-log` skill is installed, suggest "log it" for the items under `Finished this week`, not for the Win number. The wins log takes only work the user finished, not business results such as sales or orders.

## Deliver

A one-page document with the title from Step 2. If the user only asked for the numbers, return the table and takeaways in the reply.

## Report

80 words or fewer, in this order: the page; the one number that moved most; anything under `Needs a decision`; what is `[to confirm]`.

## Checklist - every line must pass

- [ ] Employer and reader are known.
- [ ] Every number traces to a named file or to the user's words.
- [ ] Files were counted in code from the original file.
- [ ] Numbers in the table: 6 or fewer, in the same order as last week's page.
- [ ] Partial weeks are marked with the number of days.
- [ ] Takeaways: exactly 3, each 20 words or fewer, each with a number.
- [ ] `Finished this week` has 5 lines or fewer, each with a place to see the work.
- [ ] `Next week` has 3 lines or fewer.
- [ ] `Needs a decision` has 0 to 2 lines, each answerable with yes, no or a choice.
- [ ] Every stated cause has evidence or carries the word "guess".
- [ ] Rows for things that did not run: 0.
- [ ] Customer names, phone numbers or emails: 0.
- [ ] Nothing from the do-not-mention list appears.
- [ ] Words outside the table: 250 or fewer.
- [ ] Nothing was sent.