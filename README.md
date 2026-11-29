# Marketing AI Skills

A set of 20 custom skills for Claude that I wrote and use in my day-to-day work as a marketing manager. Each skill is a written operating procedure: it tells the AI what inputs to ask for, what rules to follow, what to produce, and how to check the result before handing it over.

I built them to turn repeated marketing work (content plans, ad campaigns, email sequences, reports, briefs) into reliable, repeatable workflows instead of one-off prompts.

## What makes these different from a prompt

- **Inputs first.** Every skill lists the facts it needs and stops to ask when one is missing, instead of guessing.
- **No invented facts.** Prices, reviews, statistics and results must come from the user or a named source.
- **Built-in checklists.** Each skill ends with a pass/fail checklist the AI runs before delivering.
- **Privacy rules.** Customer names, phone numbers and emails never appear in reports or delegated work; only counts.

## The skills

### Marketing deliverables
| Skill | What it does |
|---|---|
| [content-week-planner](skills/content-week-planner/SKILL.md) | One week of social content with alternating formats, on-screen text, captions, hashtags and calls to action |
| [brand-social-design](skills/brand-social-design/SKILL.md) | One post, carousel or reel design that follows a business's brand rules |
| [email-campaign-builder](skills/email-campaign-builder/SKILL.md) | A full email campaign: the email map, audience, and every email ready to paste |
| [ad-campaign-kit](skills/ad-campaign-kit/SKILL.md) | A paid ad campaign: brief, audience, budget split, 3 creative angles, copy and review rules |
| [quarterly-growth-plan](skills/quarterly-growth-plan/SKILL.md) | A quarterly marketing and sales plan: goals, channels, 13-week calendar, budget and scorecard |
| [one-page-site](skills/one-page-site/SKILL.md) | A one-page website or sales page as a single HTML file, ready for free hosting |
| [content-board-planner](skills/content-board-planner/SKILL.md) | One page with a status board, month calendar and Instagram grid preview, built as a Claude artifact |
| [client-content-suite](skills/client-content-suite/SKILL.md) | Client setup: business profile, moodboard, and a board that tracks every piece and its status |

### Research, review and reporting
| Skill | What it does |
|---|---|
| [instagram-insights](skills/instagram-insights/SKILL.md) | Analyses an Instagram account from a connected analytics tool or a Meta Business Suite export, checks niche trends, and suggests up to 5 testable improvements |
| [decision-research](skills/decision-research/SKILL.md) | Researches one marketing question with ranked sources, an evidence table and a search for counter-evidence |
| [marketing-review](skills/marketing-review/SKILL.md) | Reviews a deliverable like a senior marketer: a verdict plus numbered defects with exact fixes |
| [business-records-report](skills/business-records-report/SKILL.md) | Analyses hand-kept spreadsheets (registrations, orders, leads) and avoids common counting errors |
| [weekly-numbers-page](skills/weekly-numbers-page/SKILL.md) | A one-page weekly report for a manager: up to 6 numbers, 3 takeaways, done and next |
| [one-page-brief](skills/one-page-brief/SKILL.md) | A one-page brief that asks a decision-maker for one decision, with options and a recommendation |
| [work-wins-log](skills/work-wins-log/SKILL.md) | A dated log of finished work that turns into review pages and resume lines |

### How the AI works
| Skill | What it does |
|---|---|
| [work-method](skills/work-method/SKILL.md) | A general method for any multi-step task: understand, gather, stay in scope, verify, report honestly |
| [plan-execute-review](skills/plan-execute-review/SKILL.md) | One model plans and writes work orders, cheaper models do the work, the planner checks every result |
| [ceo-loop](skills/ceo-loop/SKILL.md) | Runs a business goal like a CEO: split it into 5 parts or fewer, delegate, review, assemble |
| [opus-fable-advisor](skills/opus-fable-advisor/SKILL.md) | One model does the work and asks a stronger model for advice only at costly, hard-to-reverse decisions |
| [token-saver](skills/token-saver/SKILL.md) | Gets the task done with as little usage as possible |

## How to use them

1. Download the skill's zip from the [packages](packages) folder.
2. Upload it as a skill in Claude's settings.
3. Ask for the task in plain words, for example "plan next week's content for this bakery", and the skill activates.

The skills also work as plain instructions: paste a `SKILL.md` into any AI chat and follow up with your request.

## License

[MIT License](LICENSE). Anyone may use, copy, change, share, and sell these skills, as long as the copyright notice stays with them. The skills come with no warranty.

## Disclaimer

These skills are provided as is, without warranty. They produce drafts: check every output before you use, send or publish it. You are responsible for following the laws that apply to your marketing, such as rules on marketing email, advertising and personal data.

Not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic.

## About me

I'm a marketing manager and digital marketing teacher, and I completed Anthropic's Claude 101 course. I write these skills so that AI output is consistent, checkable and ready to use without rework.
