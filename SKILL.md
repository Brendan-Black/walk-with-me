---
name: walk-with-me
description: Walk the user through the open questions in the current work using structured AskUserQuestion prompts, then record the decisions. Use when the user invokes /walk-with-me (optionally with a topic), asks to be walked through outstanding decisions, or says things like "ask me what you need", "what do you need from me?" or "what's still undecided?".
---

# Walk With Me

Resolve the open questions with the user through `AskUserQuestion`, never as a prose list.

## Step 1: Gather

If the user named a topic (e.g. `/walk-with-me auth`), cover only that topic.

Look in:

- **The conversation:** unanswered questions, deferred or "TBD" decisions, unresolved trade-offs, ambiguities that affect the work, anything the user said they'd decide later.
- **The spec, plan or notes files in play:** TBDs, TODOs and open-question sections. Earlier questions may have been lost when the conversation was compacted.
- **Subagent reports:** questions they raised that never reached the user.

Then sort each item:

- **Already answered**, in the conversation or on disk: drop it.
- **Answerable from the code or docs:** look it up.
- **A wrong guess would be costly or hard to reverse, or it is a matter of the user's taste or intent:** ask. This includes assumptions already made.
- **Whether to push, merge, deploy, publish, delete, or do anything else that is hard to undo or that others will see:** ask, unless the user has already approved that specific action. Never make it a default.
- **Anything else:** pick a sensible default.

Before the first question, list the defaults you chose, one line each, so the user can object. If they object to one, use their answer or ask about it. Don't wait for approval of the list.

If nothing is left to ask, say so, list any defaults you chose, and go to Step 3.

## Step 2: Ask

**Order:** questions that block work or shape other answers come first, then by impact.

**Pacing:** give a weighty question its own call. Group small, independent questions, up to 4 per call. Never put a question in the same call as one it depends on; ask it afterward, reworded or dropped to fit the answer.

**Each question:**

- **Must stand on its own.** The user may see only the dialog, so put what it is about and why it matters in the question text. Spell out any label or ID they may not remember.
- **Offers real options** that state the trade-off or consequence. Recommend one if you have a view.
- **Relies on the built-in "Other"** for freeform answers. Don't add your own. For open-ended questions, offer concrete suggestions.
- **Shows concrete artifacts** (code, layouts, configs) in the options' `preview` field if the tool's schema has one, otherwise as a short excerpt in the text.

If an answer is unclear or raises a new question, follow up the same way. If the user skips or dismisses a question, leave it open: don't guess and don't ask it again in this walk. If they dismiss a whole prompt, stop asking and go to Step 3.

## Step 3: Record and continue

1. **Save the decisions** in the spec, plan or notes file they belong to, following its conventions and replacing the TBD they settle. If no such file exists, don't create one; the summary is the record.
2. **Summarize briefly:** each decision and where it was saved, the defaults you chose, and what is still open.
3. **Carry on with the task** using those decisions, unless the user asked to stop. Don't start work that depends on a question still open. A skipped question is not a yes, and settling how to do something is not approval to push, merge, deploy, publish or delete.
