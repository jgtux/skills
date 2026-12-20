---
name: style-profile
description: Build an ENGINEERING_STYLE.md-style profile of a developer by reading their own repos, git history and published writing, with their permission. Use when someone wants a written reference of how they code, name things, test, commit, structure repos and write, generated from evidence instead of guesses. Asks first which sources to scrape.
source: original
---

# Style profile

Turn a developer's code and writings into one reference document: the code
conventions, architecture habits, testing and CI discipline, git and GitHub
habits, and writing voice they actually have, with evidence and confidence
for each finding. The output is meant to be read by agents and humans, not to
flatter anyone.

## 1. Ask before reading anything

Never scan a repo or article until the user answers. Ask in one short
message:

1. **Code sources**: which GitHub user or org? Include private repos, or
   only public? Include forks? Any known primary repos to weight heavier?
2. **Writing sources**: blog repo, articles folder, READMEs, notes, posts?
   Which pieces are authored by them, and which were drafted by an AI or
   written by someone else? Exclude drafts and edits that are not theirs.
3. **Scope**: how many repos, a time window, only languages they care about?
4. **Privacy**: names, employers, clients, tokens or personal details that
   must never appear in the output. Default: no secrets, no client code, no
   concrete project names unless they say it is fine.
5. **Output path**: default `docs/ENGINEERING_STYLE.md` (or the agent's
   config dir if they say so).

If they answer "just do it", use public sources only, exclude forks and
generated code, and keep the profile anonymized.

## 2. Inventory

- List repos (GitHub API or `gh repo list`) and clone what is in scope to a
  scratch dir. Read only; never push.
- Count files per language per repo, skipping `node_modules/`, vendor
  directories, generated code and lockfiles.
- Sort the sources into audience tiers the user can confirm: portfolio or
  production apps, client work, coursework, demos/scaffolds, and writing.
  The profile states this split early, because rigor usually tracks audience
  more than language or project size.

## 3. Extract evidence

Do read-heavy extraction in parallel subagents. Give each one the same
rubric and the repo or writing path, and tell it to return file paths, commit
SHAs and counts for every claim, plus "unknown" where the source says
nothing.

- **Code**: naming conventions, folder/layer taxonomy, file and function
  size, error-handling idiom, dependency injection, config loading, logging,
  concurrency primitives, test presence and style, comment register (WHY vs
  WHAT), build tooling, Docker, Makefile, dependency weight.
- **Performance and operations**: profilers and benchmarks kept (and
  baselines under `docs/bench/`), N+1 or batch-loading patterns, cache and
  single-flight use, SQL hygiene (sargable predicates, implicit conversions,
  `SELECT *`, indexes from real plans, short transactions, fresh stats),
  timeouts and bounded reads on external I/O, connection pools and backpressure
  on long-lived connections, runtime concurrency vs container CPU quota,
  transport choice, HTTP server timeouts, graceful shutdown,
  liveness/readiness routes, rate limiting, list pagination and `ORDER BY`
  tie-breakers, reproducible artifacts and idempotent build scripts,
  clean-runner verification, Dockerfile stages and user, `.dockerignore`.
- **Git history**: commit message style over time (`git log`), granularity,
  license commits, branch names, PR habits, release tags.
- **GitHub surface**: LICENSE types by repo, README investment per repo,
  CI workflows, badges, issue/PR templates, CODEOWNERS, repo naming.
- **Writing**: title shape, section order, code block lead-ins and output
  blocks, voice (I/we/you), recurring phrases, punctuation habits, topics,
  lengths. Sample only pieces the user confirmed are theirs.

## 4. Synthesize

- Separate **observed habits** from **stated rules**. A stated rule
  overrides observations where they disagree; tag which is which.
- Confidence per finding: **High** when corroborated independently across
  three or more repos or contexts, **Medium** for two, **Low/single** for
  one. No statistical claims; the levels are the analyst's estimate.
- Record evolution over time (older vs recent patterns) instead of averaging
  it away.
- Absence counts: no TODO markers, no badges, no Makefile, no tests. Check
  with grep before claiming absence, and say what was searched.
- Name trade-offs neutrally. Do not turn "he does X" into "X is best".
- Never invent evidence. If the sources cannot answer a section, write that
  it is unknown.

## 5. Output

Use [`references/format.md`](references/format.md) as the skeleton. Every
claim carries its confidence and at least one piece of evidence (path,
SHA, command output). End with a dated footer saying what changed since the
previous version if any.

## 6. Updating an existing profile

Keep the file append-only for rules and decisions: verify only the sections
touched, amend their confidence and evidence, and add a dated `Updated`
line at the bottom. Do not silently rewrite old findings.
