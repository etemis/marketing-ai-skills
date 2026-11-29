---
name: "quarterly-growth-plan"
description: "Write one business's quarterly marketing and sales plan: where it stands, up to 3 goals, up to 3 channels, a sales follow-up plan, a 13-week calendar, budget and scorecard. Use for \"quarterly plan\", \"Q1 strategy\", \"marketing and sales plan\", \"90-day plan\", \"plan next quarter for this client\"."
---

# Quarterly growth plan

Follow every line literally. A newer instruction from the user beats this skill.

One business, one quarter, one document that covers marketing and sales together. The plan must fit the money and the hours the business really has.

## Inputs

Must have. If any is missing, ask for all missing ones in one message and stop:

1. The business, and its `Profile - Business name` document if one exists.
2. The quarter: start date and end date.
3. The one result the owner wants by the end, as a number: sales, registrations, leads or revenue.
4. The budget for the quarter, in money. Zero is a valid answer.
5. Who does the work, and how many hours a week each person has.

Optional: last quarter's numbers or files, products to push, how an enquiry becomes a customer today, fixed dates such as launches or enrolment periods.

## Rules for every run

1. Use only numbers from the owner, the business's files, or a named and dated source. NEVER invent a benchmark, a conversion rate, a market size or a fact about a competitor. A missing number is written `[no data]`.
2. Every forecast shows its arithmetic and carries the word "guess".
3. At most 3 goals. At most 3 channels.
4. Every action has an owner, a week and a cost. The cost may be 0.
5. Budget lines add up to the budget exactly. Hours add up to the available hours or fewer.
6. NEVER promise a result.
7. Files with customer records are counted in code, using the `business-records-report` skill if it is installed. Output aggregates only: no names, phone numbers or emails.
8. This skill sends, posts, schedules and spends nothing.
9. If the `opus-fable-advisor` skill is installed and you are not Fable, consult it once on the channel choice and budget split before writing Step 6.

## Steps

1. Read the Profile, the files and any earlier plan. List what you read.
2. Where things stand. A table with columns Metric, Last quarter, Source. Rows: people reached, enquiries or leads, conversations or calls, sales or registrations, revenue, money spent. Write `[no data]` where a number is missing.
3. Bottleneck. Name the step with the largest drop between two neighbouring rows. If two neighbouring rows have no data, the bottleneck is "not measured" and the first action of week 1 is to start counting. 3 sentences or fewer.
4. Goals. At most 3. Goal 1 is the owner's result. Each goal has a number, a date and the place where it is counted. Work backwards: result divided by last quarter's conversion rate equals enquiries needed. With no conversion data, state the rate you assume, label it "guess", and add "measure this by week 4".
5. Audience and offer. For each goal, one line each: who, the offer, the proof (supplied by the owner only), the one action.
6. Channels. At most 3. For each: its job (reach, capture or convert), the evidence for choosing it, cost per month, hours per week. A channel with no evidence from this business is labelled "test" and gets 20 percent of the budget or less.
7. Sales plan. The stages from enquiry to paid, 5 or fewer. For each stage: who acts, what they do, and within how long. Defaults, which the owner may change: first reply within 1 working day; 3 follow-ups over 10 days; then the enquiry is marked closed. List the numbers to log each week.
8. Calendar. A 13-row table with columns Week (Monday date), Marketing action, Sales action, Owner, Cost. 1 to 3 actions a week. A fixed outside date is verified on an official source and linked. If it cannot be verified, drop it.
9. Budget. A table with columns Line, Month 1, Month 2, Month 3, Total. The grand total equals the budget.
10. Scorecard. 6 numbers or fewer. For each: where it is read and who logs it. Reviews in week 4, week 8 and week 13. Each review has one rule in this form: "If [number] is below [value] by [week], then [change]".
11. Risks. Exactly 3. Each as: the sign to watch, then the response.
12. First week. 3 actions or fewer, each with a day and a number of minutes.

## Deliver

- A document titled `Business name - Plan Q[number] [year]`, in the owner's language.
- First screen: a summary of 150 words or fewer with the goal, the bottleneck, the channels, the budget and the first week.
- Then the sections in step order.
- Last section `To confirm`: every `[no data]`, every guess, every claim to verify.
- The text outside tables is 1,500 words or fewer.

## Report

100 words or fewer, in this order: the document; the goal in one line; the largest guess in the plan; what needs the user.

## Checklist - every line must pass

- [ ] All 5 must-have inputs came from the user or the owner.
- [ ] Every number in the plan has a source, or is `[no data]`, or carries the word "guess" with its arithmetic.
- [ ] Goals: 3 or fewer, each with a number, a date and where it is counted.
- [ ] Channels: 3 or fewer, each with a job, evidence or the label "test", a monthly cost and weekly hours.
- [ ] "Test" channels together take 20 percent of the budget or less.
- [ ] The calendar has 13 rows, and every action has an owner, a week and a cost.
- [ ] The budget table's grand total equals the budget.
- [ ] Weekly hours in the plan are equal to or below the hours available.
- [ ] The scorecard has 6 numbers or fewer and 3 review rules in the "If, then" form.
- [ ] Risks: exactly 3.
- [ ] First week: 3 actions or fewer, each with a day and minutes.
- [ ] Every outside date has a source link.
- [ ] Promised results: 0. Names, phone numbers or emails of customers: 0.
- [ ] The summary is 150 words or fewer, and `To confirm` is the last section.