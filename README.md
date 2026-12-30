# Harness Receipts

![harness score](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FMichiel-DK%2Fdev-harness-public%2Fmain%2Fbadge.json)

**Michiel De Koninck** — I run this harness across my own projects. [GitHub profile](https://github.com/Michiel-DK) · built through it: [wilco](https://github.com/Michiel-DK/wilco), [fleet-lab](https://github.com/Michiel-DK/fleet-lab), [rlvr-lab](https://github.com/Michiel-DK/rlvr-lab) · in words: [one change traced end to end](TRACE.md), [three things that went wrong](FAILURES.md).

**In plain words.** A *harness* is the fixed set of steps an AI coding agent has to go through before its code is merged:
plan, build, get reviewed by other agents, get attacked by an agent whose only job is to find a reason not to ship, pass CI,
merge. This page is the weekly scorecard of one such harness, run by one developer across their own projects.
It shows what got shipped, what it cost, how often the gate caught something, and how healthy the setup itself is.
Every number is a count or a sum over rows the harness already writes. **No file paths, prompts, transcripts or
private repo names appear on this page or in the files it is drawn from, by construction**; the three public repos linked above are the one deliberate exception.
The `flows/` folder is separate: its result files are added by hand, not by this page's writer, and some of them name the private repo their numbers come from.
The score below is a health check of the setup, not a grade of the work.

Generated 2026-12-30 · 24 weeks since the harness went live (2026-07-20) · 1,934 merges · 22.66B tokens · $18,000 priced.
The interactive page (`index.html`) carries the same data with hover and table views. `node verify.js` re-derives every headline number below from `history.json`.

## What runs, and what each stage writes down

```
Loop 1 · one change
  stub + prediction ─► build ─► review ─► verify ─► CI ─► merge (session, operator token)
  (review-by date)    session   criterion  refuter    merge rows: merged / rejected,
                      rows      reviews    verdicts   CI colour, code vs docs
        ▲                                                   │
        └──── the prediction binds on what shipped; graded on its date ◄──┘

Loop 2 · the harness measuring itself (nightly + Monday)
  transcripts + GitHub ─► 4 miners ─► run ledger ─► scorecard ─► digest line + this page
  declared, not measured: MCP surface · counted since 2026-10-28: post-merge reverts / fix-forward candidates
```

## Outcomes — last 4 complete weeks vs the 4 before

| | last 4 weeks | prior 4 | all weeks since live |
|---|---:|---:|---:|
| credited merges (code-class + green CI at merge time) | **362** of 415 merged | 368 of 472 | 1353 of 1934 |
| CI green at merge | 100% | 98% | 97% |
| merged on red CI | 0 | 8 | 61 |
| rejected / superseded | 22 / 0 | 89 / 1 | 132 / 17 |
| sessions abandoned (edits, no PR) | 11% of 556 | 17% of 603 | 20% of 1630 |
| gated lane runs (distinct runs with ≥1 refuter verdict) vs code merges | **256** runs · 362 code merges | 243 · 376 | 823 · 1386 |
| refuter kill rate (verify gate) | 22% of 931 verdicts | 15% of 1125 | 27% of 3472 |
| reverted after merge (of which credited) | 0 (0) | 0 (0) | 0 (0) (1 earlier week: n/a) |
| fix-forward candidates (weak link) | 0 | 5 | 28 (1 earlier week: n/a) |

The two windows are not the same population: the session roster grew on 2026-10-28 (two busy repos added), which is most of the jump in sessions and in the abandoned share. The all-weeks column is there so a bad early week cannot hide behind a good recent one.

**Predictions on the harness itself.** Every behavioural change ships with a pre-registered prediction and a review date. **78 grades so far over 64 stubs: 24 pass · 23 partial · 9 fail · 22 ungradeable.** 0 stubs are open with a date and 8 wait on an event, out of 94 stubs in all; the groups overlap, because a graded stub can be re-armed with a new date, and closed or parked stubs are in none.

**Claims re-measured after merge.** Each number or test claim in the text of a merged pull request is re-run at the merge commit; one that does not reproduce counts as wrong. *Gated* = built on a lane branch, or matched to a gate verdict, mostly by repo and day only; *plain* = the rest. Week of 2026-12-21: gated 51 wrong of 1325 claims in 107 PRs · plain 1 wrong of 253 claims in 25 PRs. The two groups can not be compared: a pull request can count as gated without going through the gate itself, and a number that was true when written but out of date by the merge can still count as wrong. One-off audit 2026-11-09 (plain arm, one repo): 4 wrong of 75.

## Same task, built twice: with the gate and without

*Exploratory, no verdict; builds finished 2026-11-14. 8 small tasks (new automation flows from a written spec), each built from one starting commit by the same model: once in a plain session, once through the harness. Scored on 5 test cases per task that the builders never saw. At this size only a very large difference can show.*

| builder | arm | builds that produced a project | hidden cases passed | wrong claims in PR text | median cost per build | median time |
|---|---|---:|---:|---:|---:|---:|
| Opus | plain | 8 of 8 | 40 of 40 | 3 of 101 | $3.99 | 14 min |
| Opus | gated | 8 of 8 | 40 of 40 | 3 of 149 | $8.52 | 34 min |
| Sonnet | plain | 8 of 8 | 40 of 40 | 1 of 82 | $0.82 | 5 min |
| Sonnet | gated | 7 of 8 | 35 of 40 | 2 of 119 | $2.87 | 22 min |
| Haiku | plain | 8 of 8 | 35 of 40 | 1 of 103 | $1.07 | 12 min |
| Haiku | gated | 5 of 8 | 22 of 40 | 3 of 85 | $1.62 | 14 min |

- **Pairs.** Of 24 plain/gated pairs, the gated build scored higher in 0, lower in 4 and the same in 20.
- **Gated builds that did not finish the gate.** 3 halted at the gate's review of the task criterion with nobody there to answer, and built nothing; 1 stopped before building for another reason; 1 skipped the gate. Every run was unattended.
- **Ceiling.** 42 of 48 builds passed every hidden case, so on these tasks the cases separate the arms only through builds that are missing or broken outright.
- **Cost.** Median dollars per build, gated over plain: Opus 2.1× · Sonnet 3.5× · Haiku 1.5×.
- **Findings left open.** 2 gated builds ended with a finding from the gate still standing, unfixed because nobody was there to act on it. The hidden cases test a flow's logic, not its wiring or its own tests, so they neither credit nor debit such findings.
- **Limits.** One repo and one task type. The reviewers are the same model family as the builder. 14 of 16 Haiku sessions called a stronger advisor model, so those cells are not Haiku alone. For the Opus rows the hidden cases were written after the builds existed, by an author who did not see them.

## Harness score over time

![score over time](score.svg)

A weighted roll-up over five structural checks (skills validate, routing fires, consumers sit at the pin, self-tests pass, the files every session reads stay within their line budget).
The fifth has been scored since 2026-11-09. It has no mark below: it scored 100 on its first run, so the drop on that date is consumers off the pin, not the instrument.
Hollow points were reconstructed by re-running the scorecard at past commits; filled points are live runs, about one a week.
Dashed marks are changes to the instrument — a drop at a mark is a correction, not decay:

- ▲1 2026-08-25 — scorecard first wired (4 of 5 dimensions; drift scored on zero consumers)
- ▲2 2026-10-20 — skill validator fixed (#82) — skillsValid 66 → 91
- ▲3 2026-10-28 — drift measured over real consumers (S-166, #85) — 100-on-nothing becomes 0-of-7

Latest 2026-12-30: **77/100 B** — skillsValid 65 (w25) · triggersRouting 98 (w25) · reposInSync 63 (w20) · selfTested 87 (w15) · proseBudget 63 (w10) · mcpSurface not measured (w15). Inactive dimensions are renormalised out and shown as "not measured", never scored full.

## Cost per credited merge

![cost per credited merge](cost.svg)

| week of | cost | credited | $ / credited | sessions priced | tokens | cache read |
|---|---:|---:|---:|---:|---:|---:|
| 2026-10-05 | $484 | 23 | $21 | 28 / 28 | 358.5M | 96% |
| 2026-10-12 | $1,076 | 48 | $22 | 75 / 75 | 973.7M | 97% |
| 2026-10-19 | $946 | 102 | $9 | 311 / 311 | 1.05B | 96% |
| 2026-10-26 | $1,026 | 112 | $9 | 146 / 147 | 1.36B | 97% |
| 2026-11-02 | $843 | 82 | $10 | 141 / 148 | 1.00B | 97% |
| 2026-11-09 | $1,592 | 113 | $14 | 337 / 337 | 1.93B | 96% |
| 2026-11-16 | $1,921 | 97 | $20 | 943 / 943 | 2.31B | 96% |
| 2026-11-23 | $1,572 | 76 | $21 | 297 / 297 | 2.39B | 97% |
| 2026-11-30 | $1,919 | 94 | $20 | 427 / 427 | 2.66B | 97% |
| 2026-12-07 | $1,641 | 109 | $15 | 393 / 395 | 2.48B | 97% |
| 2026-12-14 | $1,282 | 62 | $21 | 240 / 240 | 1.93B | 97% |
| 2026-12-21 | $2,506 | 97 | $26 | 325 / 326 | 2.95B | 96% |

12 complete weeks with token rows: $16,809 over 1015 credited merges, **$17 each**. The priced total in the header ($18,000) also includes the current, incomplete week. Dollars come from the CLI's own cost line; sessions without one are counted but not priced.

## Cost per scheduler queue

| week of | ra | mi | site | as | rd | hr | lab | other | not a job | not looked |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-02 | $102 · 27 | $3 · 4 | $33 · 15 | $19 · 8 | $14 · 9 | $2 · 2 | $107 · 27 | $10 · 12 | $551 · 44 | — |
| 2026-11-09 | $400 · 102 | — | $32 · 13 | $90 · 23 | $47 · 20 | — | $125 · 29 | $207 · 60 | $691 · 90 | — |
| 2026-11-16 | $308 · 51 | — | $52 · 18 | $63 · 29 | $73 · 24 | — | $322 · 96 | $302 · 70 | $802 · 655 | — |
| 2026-11-23 | $282 · 41 | — | $37 · 17 | $27 · 24 | $64 · 20 | — | $225 · 63 | $213 · 68 | $724 · 64 | — |
| 2026-11-30 | $218 · 38 | — | $30 · 11 | $11 · 11 | $51 · 17 | — | $250 · 60 | $536 · 169 | $822 · 121 | — |
| 2026-12-07 | $280 · 53 | — | $21 · 16 | $7 · 10 | $19 · 10 | — | $365 · 69 | $316 · 143 | $634 · 94 | — |
| 2026-12-14 | $106 · 29 | — | $41 · 15 | $10 · 14 | $25 · 7 | — | $322 · 25 | $161 · 60 | $618 · 90 | — |
| 2026-12-21 | $467 · 52 | — | $6 · 9 | $9 · 8 | $37 · 11 | — | $31 · 7 | $559 · 118 | $1,397 · 121 | — |

Each cell is dollars · token sessions. A *queue* is the laptop scheduler's job-id prefix: one per project or chore stream, codes only.
A session counts for a queue when it ran in the job's repo and started inside exactly one of that repo's job windows. *Not a job* = the join looked and found none, two overlapping jobs (ambiguous, left unassigned rather than guessed), or an interactive session. *Not looked* = mined before the join existed.

## Tokens per harness part

![tokens per part](parts.svg)

A turn is charged to its first tool call, and most tokens are cache reads, so this is the cost of *carrying context*
through a stage, not of generating output there. Classes are fixed: shell turns, edit/write turns, read/search/fetch,
scheduled loops and waits, the verify-gate agent, other agents (reviewers, explorers), workflow scripts + skills, text-only turns.

## Definitions

- **merge** — a pull request merged on GitHub in one of the repos the harness is mounted in. The build lane opens it and stops; after CI the main loop or the developer merges it, always under the developer's own account, so the page cannot tell the two apart. Most are opened by the lane, which is why a week can hold a hundred.
- **credited merge** — a merge that is code-class (by its changed paths, branch prefix as fallback) and whose CI was green at merge time. Merges older than the path data carry no class and count as neither code nor docs: 197 of 1934 in this file.
- **merged on red CI** — merged while CI was failing. Whoever merged it, the gate was not green.
- **gate coverage** — review and refuter rows exist only for changes built through the lane workflow. A merge from a plain session has none, so a week can show credited merges with zero verdicts; "credited" does not require a verdict. That is a gap in the definition, kept visible rather than papered over.
- **session** — one interactive or lane session in a roster of repos, mined from the CLI's own transcripts; **token session** — any session with token usage, mined from every project directory including workflow worktrees. The second set is larger; the two are not the same population.
- **abandoned** — a session that edited files and opened no PR. This includes sessions that committed directly without a PR (documentation goes direct in some repos), so it over-counts true abandonment.
- **refuter verdict** — one lens of the verify gate on one change; *refuted* means it found a reason the change should not ship.
- **reverted after merge** — a later merged PR carries GitHub's own revert stamp (`Reverts owner/repo#N`) or is titled `Revert "<title>"`; counted in the week of the revert. **Fix-forward candidate** — a later PR on a fix/ or hotfix/ branch, merged within 14 days, touching a code file the credited merge touched; a weak link, shown separately and never added to reverted. The detector first ran on 2026-10-28 over the previous 90 days of merges, so candidates appear from 2026-07-30 on; weeks before that carry n/a (null in `history.json`), because nothing looked.
- **reconstructed score point** — the scorecard re-run at a past commit in today's environment, plotted as the instrument scored it then, vacuous drift included; the note on each point gives the three-dimension number.
- weeks with no rows at all are absent from the series rather than drawn as zero.

## Limits, stated

- One developer, one harness, a few months of rows. Two controlled comparisons exist, neither with a verdict: the built-twice table above, on easy tasks only, and a run on real coding tasks that stopped at 32 of a registered 80 pairs (plain 19/32 resolved, gated 12/32; row gate-anchor-stage1 in [`flows/RESULTS.md`](flows/RESULTS.md)). Nothing here says what the weekly numbers would be without the harness.
- The three linked repos are public snapshots of work built through the harness; most merges counted here happened in repos that stay private.
- Before the harness went live, the same repos had 1609 merges over 25 weeks (2026-01-19 to 2026-07-13): 93% green at merge, 110 merged on red. No build lane, no gate, partly different repos — not a control arm, shown so the cut at 2026-07-20 is visible rather than hidden.
- The badge and the latest score point are the last published run. The number can move between runs (it did on 2026-10-28, see TRACE.md); the next Monday run publishes the new one.
- The score measures structure, not outcomes. The outcome numbers stop at merge time.
- The "reverted after merge" and "fix-forward candidates" rows are known to under-count: the detector last wrote a row on 2026-11-13, so later weeks show 0 without having been looked at, and it misses a revert written by hand (no GitHub revert stamp, no `Revert "<title>"` title).
- Token history begins when transcript mining started; earlier sessions are gone.

## Files

| file | what |
|---|---|
| `history.json` | every number here — counts and sums per ISO week, score points per run, dated instrument changes, the prediction tally, the built-twice counts, the claim re-run counts |
| `index.html` | the interactive page (hover, table views, dark mode) |
| `badge.json` | shields.io endpoint with the latest grade |
| `score.svg`, `cost.svg`, `parts.svg` | the charts above, rendered by the writer — no JS |
| `verify.js` | re-derives every headline number on this page from `history.json`; run `node verify.js` |
| `TRACE.md` | one harness change followed from observation to grade |
| `FAILURES.md` | a refuter kill, a prediction that failed and fired its own kill clause, the nine-week vacuous score |
| `flows/` | result files of experiments, most of them on demo automation flows; counts only, added by hand, not rendered by the writer and not covered by `verify.js` |
| `flows/README.md`, `flows/RESULTS.md` | what the files in `flows/` hold, and one row per experiment |

Generated after the Monday digest by a writer that lives in the private harness repo, so its redaction tests cannot be checked from here.
What can be checked: every number on this page re-derives from `history.json`. No field in that file carries a path, a repo name, a prompt or a transcript; the only prose is the note on each score point and the label on each instrument change.
