# Feedback

`docs/feedback/` records what the user said about how work was done:
corrections, objections and the reasons for them, in the user's own words.
It is the source the other documents answer to. A plan states intended work, a
tracker states what happened, the agent files state durable rules; a feedback
record states what the user found wrong and what was asked for instead.

Read the record of a workstream before planning, resuming or reporting on
it. A plan that a record applies to links to it in its first lines.

## Conventions

- One record per workstream, with the stem of its plan and tracker:
  `docs/feedback/<stem>.md`. Feedback that is not about one workstream goes
  in `docs/feedback/general.md`.
- Newest entry first. Each entry gives the date and local time, then the
  user's words quoted exactly and in full. A paraphrase never stands in for
  the quote.
- Under the quote: **Context**, what had been done or said that the feedback
  answers, stated as fact; and **What it changes**, the consequence for the
  work. The second is the writer's reading and is labelled as such.
- An entry is not edited to soften it and is not deleted. When the user
  withdraws or revises feedback, add a dated line saying so.
- A record holds no job status, results or plans. When feedback becomes a
  standing rule, the rule goes into `CLAUDE.md` and `AGENTS.md` and cites the
  entry.
- Each record opens with a short list of what recurs across its entries, so
  a reader sees the pattern before the chronology.
- Record feedback when it is given, in the same session, without being
  asked.

## Entry skeleton

```markdown
# Feedback: <workstream>

[Plan](../plans/<stem>.md) · [Tracker](../tracking/<stem>.md)

## What recurs

1. **<Pattern>.** Which entries show it (dates and times).

## YYYY-MM-DD

### HH:MM

> <the user's words, exact and in full>

**Context.** What had been done or said that this answers.

**What it changes.** The consequence for the work (the writer's reading).
```

## Records

TODO(template): list the feedback records here, each with its plan.
