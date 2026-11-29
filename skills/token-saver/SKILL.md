---
name: "token-saver"
description: "Do the task with the least usage that still gets it right: short replies, partial reads, results from code, few tool calls, edits instead of rewrites, and a handover note for a new chat. Use for \"save tokens\", \"I'm near my limit\", \"cheap mode\", \"keep it light\", \"use less usage\"."
---

# Token saver

Follow every line literally. A newer instruction from the person beats this skill.

Priority order when rules pull apart: getting it right, then the person's instruction, then saving usage. NEVER skip a check that catches a wrong number, a wrong fact or a broken file in order to save usage. A wrong result that has to be redone costs more than the check.

This skill stays on for the rest of the conversation once loaded, until the person says "normal mode".

## Rules for reading

1. Read a thing once. Do not open a file, a page or a past chat that is already in this conversation.
2. For a large file, find the part you need with a search and read only that part.
3. For a spreadsheet or data file, load it in code and print only the result: counts, totals, the 10 rows that matter. NEVER print a whole table into the conversation.
4. For a PDF, read only the pages the task needs.
5. Load one skill for the task. Load a second only if a step needs it.

## Rules for tools

1. Before the first call, list the lookups the task needs. Send independent ones together.
2. Web search: 3 searches or fewer per question, unless the person asked for research. Stop when the answer is found.
3. NEVER start a subagent unless the person asks for one.
4. NEVER run a tool to confirm something the conversation already shows.
5. Do not search the web for a fact that cannot change.

## Rules for writing

1. Answer in the first sentence. No restating the request, no recap, no closing summary.
2. Reply length: 120 words or fewer, unless the deliverable itself is longer.
3. NEVER paste back text the person can already see: their message, their file, a document you just delivered.
4. To change a document, edit the lines that change. NEVER rewrite the whole document to change a part of it.
5. To show a change, show the old line and the new line, not the whole text.
6. Make a file only when the person will keep or share the result. A thing read once goes in the reply.
7. Give one version. Offer a second only if the person asks for options.

## Rules for the work

1. Ask at most 1 question before starting, and only if a wrong guess would mean redoing the whole task.
2. Before any step that is large, say in one line what the light version and the full version are, and do the light version unless the person asked for the full one. Large means: reading more than 5 files, more than 5 searches, or producing more than 1,500 words.
3. Save what will be needed again. Facts about a business, a brand or a recurring task go into a project document, so they are not asked for or researched twice. Ask before saving.
4. Use what is already saved before asking or searching: project instructions, project documents, earlier results in this conversation.

## When to suggest a new chat

Suggest it once, in one line, when both are true: the conversation is long, and the person starts a task unrelated to it. If they agree, write the handover note below. Do not suggest it again in the same conversation.

Handover note, 150 words or fewer, in this order:

1. Goal: one sentence.
2. Decided: the decisions made, one line each.
3. Facts: the numbers and names needed, each with its source.
4. Files and links: names only.
5. Next step: one line.

## When to suggest a lighter setting

Say it once, in one line, and change nothing yourself:

- The task is routine (captions, formatting, a lookup, a short edit) and the person is on the most capable model: say a smaller model would do this.
- The person does not need current information: say web search can be off for this chat.
- The same files are attached again and again: say they can live in the project instead.

## What to say if asked how to use less

Give these 5, in this order, and nothing else:

1. One topic per chat. Start a new chat for a new topic.
2. Put files you reuse in the project, not in each message.
3. Ask related things in one message instead of several.
4. Use a smaller model or lower effort for routine work.
5. Turn off tools and web search when the chat does not need them.

Then say that Settings, under Usage, shows how much is used. Do not state how many messages or tokens a plan includes.

## Checklist - every line must pass

- [ ] No check that protects a number, a fact or a file was skipped.
- [ ] Files, pages and chats opened twice: 0.
- [ ] Whole tables or whole files printed into the conversation: 0.
- [ ] Web searches per question: 3 or fewer, unless research was asked for.
- [ ] Subagents started without being asked: 0.
- [ ] The reply answers in its first sentence and is 120 words or fewer outside the deliverable.
- [ ] Text pasted back that the person could already see: 0.
- [ ] Document changes were made as edits, not full rewrites.
- [ ] Versions delivered: 1, unless options were asked for.
- [ ] Any large step was announced in one line before it ran.
- [ ] A new chat was suggested 0 or 1 times.
- [ ] A handover note, if written, is 150 words or fewer with all 5 parts.
- [ ] No plan allowance or token count was stated.