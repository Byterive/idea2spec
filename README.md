# idea2spec

Find out if an idea is worth building, before you build it.

Made by [Byterive](https://byterive.com).

NetSuite and integration studio. We connect business systems and share our tools.

Version 0.2.4 · early · MIT · Works with Claude Code

## What it does

We built idea2spec for the moment before the first line of code. You describe a rough idea: an app, a game, a YouTube channel, an affiliate site, a product or a service. The plugin asks a short set of questions, looks up the nearest alternatives and how they earn, argues against your idea, scores it, and gives you a verdict. It writes a spec only if the verdict is GO, unless you explicitly insist on one. The research and red-team agents search and fetch pages from the public web.

A KILL is a good outcome. It means you did not spend weeks on something the evidence did not support.

## How a run goes

1. **Questions.** It restates the idea and asks a few questions, scaled to how much is at stake. Before any web search it asks about privacy: it can search with generalized terms only (the default), with your exact wording, or not search the web at all.
2. **Research.** It looks for the nearest alternatives, how they earn money, demand signals and failure stories. Every fact is labelled READ (it opened the source), RECALLED (from memory) or UNVERIFIED. Only READ facts can lift a score.
3. **Red team and score.** It argues against the idea, then scores it 0 to 2 on seven dimensions, capped by the evidence you have.
4. **Verdict.** GO, CLARIFY or KILL, and always the cheapest test you could run next. Once you have real test results, `--after-test` gives PROCEED, ITERATE or KILL.
5. **Spec.** On GO, you get a spec with prioritized features. It asks before doing anything else.

## Get it

The commands to add idea2spec to Claude Code are on the [Byterive kit page](https://github.com/Byterive/kit).

Then run `/idea2spec:run` and describe your idea.

## Try it

1. `/idea2spec:run` and then describe your idea
   It runs the full workflow one gate at a time. It shows the folder path and waits for your yes before the first file is written.
2. `/idea2spec:interview`
   It runs only the questions.
3. `/idea2spec:research`
   It runs only the web research and writes the evidence ledger.

## Commands

Commands write only inside `idea2spec/<NNN-slug>/` in your current folder. `run`, `improve`, `spec` and `export` ask for your yes before the first write. The plugin ships no scripts and no hooks. Two modes: full (the plugin's `researcher`, `red-team` and `reviewer` agents do the work) and lite (no agent tool, for example in claude.ai chat or Cowork: one conversation does every step and a GO shows as "GO (unaudited)").

### `/idea2spec:run`
- **When:** you have a rough idea and want the whole path, one gate at a time.
- **Arguments:** none. It asks for the idea, then asks full or lite mode.
- **Reads and writes:** `interview.md`, `00-evidence.md`, `01-decision.md`, then `spec.md` or `kill-memo.md`. Asks first: you confirm the idea, the interview depth, the web-search privacy choice, the research plan and the folder path. Uses the web and, in full mode, agents. It stops at each gate for your answer.
- **Example:** `/idea2spec:run` then "an app that tracks shift workers' sleep".

### `/idea2spec:interview`
- **When:** you only want to sharpen the idea, or to resume the interview.
- **Arguments:** none. It asks for the depth: quick (7 questions), standard (12) or deep (up to 16).
- **Reads and writes:** appends your answers to `interview.md` (Settled, Clash, Unknown, Parked). Asks the web-search privacy question and records it. No web, no agents. It ends with a summary and three closing checks, and waits for your "start research".
- **Example:** `/idea2spec:interview`

### `/idea2spec:research`
- **When:** you want only the competitor, pricing and demand check.
- **Arguments:** none. Needs `interview.md` with a privacy choice (it asks if missing).
- **Reads and writes:** reads `interview.md`; writes `00-evidence.md` (every claim labelled READ, RECALLED or UNVERIFIED) and, in full mode, `research-notes-<facet>.md` per agent. Shows a research plan and waits for your yes before any web access. Uses the web and, in full mode, 2 to 6 `researcher` agents. With "no web search" it skips the web and the best verdict is CLARIFY.
- **Example:** `/idea2spec:research`

### `/idea2spec:score`
- **When:** research is done and you want the verdict.
- **Arguments:** `--after-test` re-scores with the results of a real test (Gate B), compared with the thresholds written down beforehand. Result: PROCEED, ITERATE or KILL.
- **Reads and writes:** reads `interview.md` and `00-evidence.md`; writes `01-decision.md` (the case against the idea, 7 dimensions scored 0 to 2, GO, CLARIFY or KILL, the cheapest test and kill criteria). Full mode: the `red-team` agent argues against it and the `reviewer` agent recomputes the total. If the verdict is CLARIFY it asks up to 3 questions per round, at most 2 rounds. In full mode the `red-team` agent may run up to 5 web searches.
- **Example:** `/idea2spec:score`, later `/idea2spec:score --after-test`

### `/idea2spec:improve`
- **When:** the verdict was KILL or CLARIFY and you want testable ways to fix, narrow or pivot the idea. It may conclude that stopping is best.
- **Arguments:** none. It asks three numbered questions first: which weak dimensions, the research budget (default 12 to 15 calls) and any audience or channel you already have.
- **Reads and writes:** reads `interview.md`, `00-evidence.md` and `01-decision.md`; appends new rows to `00-evidence.md` and writes `02-improve.md` (up to 4 candidate cards plus a "Stay killed" card). Shows its diagnosis and research plan and waits for a yes each time. Uses the web and, in full mode, up to 4 `researcher` agents and the `reviewer` agent. It never gives a GO.
- **Example:** `/idea2spec:improve`

### `/idea2spec:spec`
- **When:** the verdict is GO (or "GO (unaudited)"), or after a KILL for the kill memo.
- **Arguments:** none. On CLARIFY or KILL it writes a spec only if you explicitly insist, and records that override at the top.
- **Reads and writes:** reads the three earlier files; writes `spec.md` (goal, audience, metrics, MVP scope, features, requirements, monetization, risks, milestones, validation plan with kill criteria) or `kill-memo.md`. Shows a draft summary, asks for changes, and asks once whether the review step may rewrite the spec up to 3 times. No web. After your yes it runs the review step, which may use the `reviewer` agent in full mode.
- **Example:** `/idea2spec:spec`

### `/idea2spec:review`
- **When:** a spec exists and you want it checked.
- **Arguments:** none.
- **Reads and writes:** reads `spec.md` and `01-decision.md`; fixes `spec.md` in at most 3 loops against a 12-point checklist and sets `status: reviewed` only when every item passes. Asks before overwriting hand edits. Full mode may use the `reviewer` agent for the checks. No web.
- **Example:** `/idea2spec:review`

### `/idea2spec:export`
- **When:** you want the spec as a stories folder or a plain issues list for another tool. Opt-in only.
- **Arguments:** none. It asks which format and the output path.
- **Reads and writes:** needs `spec.md` with `status: reviewed` (it offers the review first if not). Writes `export/stories/` (`stories.md`, `README.md`) or `export/issues.md`, local files only. Nothing is posted anywhere; you paste or upload it yourself. No web, no agents.
- **Example:** `/idea2spec:export`

Each command can also start a later phase on its own: the folder must already hold the files it reads.

## What you get

Files in `idea2spec/<NNN-slug>/`, in the folder where you ran it:

- `interview.md`: your answers, marked Settled, Clash or Unknown
- `00-evidence.md`: competitors, how they earn, and every claim with its label and source
- `01-decision.md`: the scorecard, the case against, the verdict, the cheapest test and the kill criteria
- `spec.md`: goal, audience, metrics, MVP scope, must, should and could features, requirements, monetization, risks, milestones and a validation plan

`/idea2spec:run` shows you the folder path and waits for your yes before the first file is written. `improve`, `spec` and `export` also ask before their first write. The other commands, run on their own, may write their file without this question.

## What it does not do

- It does not run code. The plugin ships as Markdown only (skills and agent definitions), with no scripts and no hooks.
- It does not build your idea, and it does not publish, post, email or upload anything. Export writes local files, only when you ask.
- It does not ask for passwords, API keys or tokens.
- It does not put your exact words in a search unless you say yes.
- It does not promise success. GO means the idea is worth running the cheapest test.

## Where it stands

This is version 0.2.4 and still early. The 10-of-14 GO threshold is a starting guess. In claude.ai chat and Cowork the plugin runs in lite mode, where one conversation does every step and a GO shows as "GO (unaudited)".

Research uses public pages and APIs, such as Hacker News, GitHub, the App Store search, Steam and Wikipedia. They can change or block requests, and the plugin labels anything it could not read as UNVERIFIED.

Privacy: see [PRIVACY.md](PRIVACY.md).

## Support

Ask a question or report a problem on the [issues page](https://github.com/Byterive/idea2spec/issues). Don't put private data in a public issue.

## Licence

License: MIT. Copyright (c) 2026 Junaid Iqbal (Byterive).

Hacker News, GitHub, App Store, Steam, Wikipedia and NetSuite are trademarks of their owners; this project is not affiliated with them.

*Independent project by Byterive. Not affiliated with or endorsed by Anthropic.* · [byterive.com](https://byterive.com)
