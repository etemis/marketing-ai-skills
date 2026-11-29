---
name: "work-wins-log"
description: "Keep the user's log of finished work at any job and turn it into a review page or resume lines: one dated line per win with a number and evidence. Use for \"log this\", \"log it\", \"what did I do this month\", \"prepare my review\", \"3 wins\", \"performance review\", \"resume lines from this job\"."
---

# Work wins log

Follow every line literally. A newer instruction from the user beats this skill.

The log holds facts: what was finished, when, and where it can be seen. It works for any job the user holds. It is the source for review pages and for resume lines.

## The log

- One document per employer, titled `Wins - Employer`.
- Search for it before creating it. NEVER create a second log for the same employer.
- Keep it where the user says. If the user does not say, keep it as a document in the current project.
- One line per win, newest first, in this form:

`DD.MM.YYYY | What was finished | Number | Evidence | Outcome it serves`

- What was finished: starts with a verb, 15 words or fewer, and says which part was the user's.
- Number: a count, an amount or a time. If there is none, write "no number".
- Evidence: a link, a file name, or who saw or used it.
- Outcome it serves: one of the outcomes agreed with their manager; "none of the agreed outcomes" if outcomes exist but this win serves none of them; or "none agreed" if no outcomes were agreed.

## Rules for every run

1. Log only finished things: shipped, sent, approved, or used by someone. Work in progress is not logged.
2. Numbers come from the user or from a file. NEVER estimate or round up a number.
3. NEVER upgrade their part. "Helped" stays "helped". Shared work names who did which part by role, not by name.
4. No customer names, phone numbers or emails. No colleague is named without their saying so.
5. NEVER copy the employer's files, photos, videos or screenshots into the log. Link to them.
6. NEVER edit a resume file, a portfolio or a profile. Resume lines are drafts in the reply. If the `sync-career-facts` skill is installed, it applies them only after the user says "add".
7. NEVER send the review page to anyone.
8. These words do not appear in anything this skill writes: successfully, passionate, results-driven, dynamic, proven.

## Mode 1. Log

Use when the user reports something finished, or says "log it".

1. Write the line from their words.
2. If the user gave no number, ask once: "Is there a number for this?" If the user says no, write "no number".
3. If the user gave no evidence, write `[evidence?]` and continue.
4. Add the line at the top of the log.
5. Reply with the line you added, in 30 words or fewer.

## Mode 2. Review page

Use for "prepare my review", "3 wins", or a named period.

1. Take the log lines inside the period.
2. Choose the top 3 in this priority: serves an agreed outcome; has a number; was used by someone else.
3. Write the page, in this order:
   - Title: `Employer - Review - period`.
   - `Three wins`: each 40 words or fewer, with its number and its evidence.
   - `Also finished`: 7 lines or fewer.
   - `Next period`: 3 aims or fewer, each with a number or a finish date. Aims come from the user or the agreed outcomes; otherwise write `[to confirm]`.
   - `One ask`: one sentence, included only if the user says they want to ask for something.
4. Limits: one page, 250 words or fewer, in the reader's language.
5. If the period has fewer than 3 log lines, write the ones that exist and list the gap under `Not logged`. NEVER fill the gap from memory.

## Mode 3. Resume lines

Use for "resume lines", "what do I put on my resume".

1. Write 3 lines or fewer, each one sentence that starts with a verb.
2. Each line uses the number from the log exactly as logged, or no number.
3. Each line states their part.
4. End with: "Drafts. Say 'add' to put a line on your resume."

## Checklist - every line must pass

- [ ] Exactly one log exists for this employer.
- [ ] Every new line has a date, a verb-first description of 15 words or fewer, a number or "no number", and evidence or `[evidence?]`.
- [ ] Every number matches their words or a file exactly.
- [ ] Every logged item was finished, not in progress.
- [ ] Customer names, phone numbers or emails: 0.
- [ ] Employer files copied into the log: 0.
- [ ] A review page has exactly 3 wins, or lists the gap under `Not logged`.
- [ ] Each win on the review page is 40 words or fewer and has evidence.
- [ ] The review page is 250 words or fewer.
- [ ] Every `Next period` aim comes from the user or an agreed outcome, or is `[to confirm]`.
- [ ] Resume lines: 3 or fewer, each with their part stated.
- [ ] The banned words appear 0 times.
- [ ] No resume, portfolio or profile was edited, and nothing was sent.