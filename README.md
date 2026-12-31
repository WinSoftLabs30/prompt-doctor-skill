# Prompt Doctor — make a rough prompt one the model can act on

[![skills.sh](https://skills.sh/b/WinSoftLabs30/prompt-doctor-skill)](https://skills.sh/WinSoftLabs30/prompt-doctor-skill)

Free agent skill. Paste a draft, get the missing pieces named and a rewritten prompt you
can send.

You know the pattern: you type "fix the login on mobile", the agent guesses, edits five
files, and calls it done. The prompt was the problem, not the model.

This skill turns your agent into a prompt reviewer. It does not answer the task — it
fixes the ask first.

## What it does

1. Reads your draft once and refuses to guess your project.
2. Runs 18 checks in order: vague goal, no success criteria, missing context, more than
   one ask, contradictions, no output format, no constraints, scope creep, directionless
   requests, permission loops, missing error text, urgency without detail, role-play
   padding, missing audience, unbounded effort, hidden assumptions, filler, kitchen sink.
3. Names at most **three** missing pieces, one line each.
4. Returns the rewritten prompt in a copyable block, using only the sections the draft
   needs: `Goal`, `Context`, `Done when`, `Constraints`, `Output`.
5. Asks one question: "Send this version, or keep the original?"
6. Scores its own run 0-100 against an eight-check rubric and names the band.

Hard rules baked in: never invent a file path, error, version or requirement; leave a
bracketed placeholder instead; never add role-play or "you are an expert" scaffolding;
never answer the task when only asked to improve the prompt.

It adapts to three targets: **chat** models, **reasoning** models (drop "think step by
step"), and **agentic coding** tools (paths, reproduction command, definition of done,
approval boundary for destructive actions only).

It also has a **Nutshell mode**: paste a jargon-heavy reply and ask "nutshell this" — you
get at most three plain sentences, one everyday analogy, what it means for you, and what
to do next only if action is needed.

## Scoring your run

| Check | Points |
| --- | ---: |
| Mode and intent right (improve the prompt, don't answer it) | 10 |
| Draft read, no invented facts (placeholders for unknowns) | 15 |
| Gaps named accurately (max three, most costly first) | 15 |
| Rewrite preserves intent (only the sections it needs) | 15 |
| Success criteria and constraints ("Done when", what must not change) | 15 |
| Context and output shape (real facts or placeholders; format stated) | 10 |
| Target-aware (chat / reasoning / agentic coding) | 10 |
| Delivery (copyable block under 200 words; one closing question) | 10 |

Bands: **85-100 Ready**, **70-84 Almost**, **50-69 Needs work**, **0-49 Not safe**. Any
invented fact, weakened intent, or answering the task instead of fixing the prompt sets
the score to 0. Nutshell mode has its own five-point score.

## Install

```
npx skills add WinSoftLabs30/prompt-doctor-skill
```

Copy `SKILL.md` into your agent's skills folder (for example
`.opencode/skills/prompt-doctor/` or `.claude/skills/prompt-doctor/`), or install it from
the Agensi listing. No build step, no dependencies, no API key. Any agent that reads
`SKILL.md`.

## Use

Send your agent a draft, or ask:

- "improve this prompt before I send it"
- "why is this prompt bad?"
- "nutshell this" + paste a reply you did not understand

## Manual edition vs paid edition

This is the manual checklist and the judgment. The paid **Prompt Doctor** edition by the
same creator, WinSoftLabs, adds the CLI (`pd "draft"`), the model notes database and the
launcher that sends the rewritten prompt into an agent, plus a scored report and tests.
Paid edition on Agensi: https://www.agensi.io/r/WINSOFTLABS30?to=/skills/prompt-doctor-turn-rough-prompts-into-clear-ones ($9, one-time).

## Honest limits

- Judgment by the agent, not a model of the user's project: it cannot know facts you did
  not give it, so it leaves placeholders.
- The 18 checks catch common gaps; they do not prove a prompt will work on every model.
- The rewrite is advice, not a guarantee; keep the original if the rewritten version loses
  nuance you care about.
- Nutshell mode explains the reply; it does not verify whether the reply is correct.

## License

MIT-0 — see `LICENSE`. Use it, modify it, redistribute it, no attribution needed.
