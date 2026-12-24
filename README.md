# walk-with-me

A Claude Code skill that walks you through every open question in your current work, then
records what you decided.

Long sessions pile up loose ends: questions you never answered, TBDs in the plan, assumptions Claude made along the
way. Type `/walk-with-me` and Claude collects them and asks you with structured prompts instead of a wall of text.

## Install

Install it as a plugin in Claude Code. Or copy `SKILL.md` into a skill folder of your own, named `walk-with-me`.

## Use

```
/walk-with-me          every open question
/walk-with-me auth     only the questions about auth
```

Installed as a plugin, the command is `/walk-with-me:walk-with-me`.

Or ask in your own words: "walk me through the open decisions".

## What it does

1. **Gathers** open questions from the conversation, the spec and plan files in play, and subagent reports. It looks up
   what the code can answer, and picks a default where a wrong guess would be cheap. It lists those defaults before the
   first question, so you can object.
2. **Asks** the rest, blocking questions first. Weighty questions get their own prompt; small ones are grouped. You can
   always type your own answer, and a question you skip stays open. Pushing, merging, deploying, publishing or deleting
   always needs your explicit yes.
3. **Records** the decisions in the spec, plan or notes file they belong to, sums up, and carries on with the task.

It edits your spec and plan files without asking separately. It never creates one just to hold the answers.

It is instructions only: it runs no code of its own, installs nothing, and sends nothing to any other service.

The whole skill is one file: [SKILL.md](SKILL.md).

## License

Public domain, under the [Unlicense](LICENSE). Copy it, change it, share it; no credit needed.
