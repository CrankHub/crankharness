# Progress: ten measured dispatches (ROB-407)

Trust comes from evidence before parallelism. Ten issues go through `dispatch/dispatch.mjs` with Rob merging, and
every time someone has to step in, that becomes a hard rule: a test, a lint rule, a CI check, a template line or an
`AGENTS.md` line. This file holds one row per dispatch. The run records are in each project's
`.harness/runs/<ISSUE-ID>/` (`dispatch.json`, `evaluation.json`) on the machine that ran it.

An intervention is any time a person or a session had to step in: a restart, a hand fix, a changed prompt or
setting, a refused hook worked around, a step done by hand. Rob's own interventions are marked **Rob**.

## The table

| # | Issue | Worker model | Cycles | First-pass verdict | Interventions (what was changed or said) | What each became | PR |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | CMD-21 (project-cmd): harvest the engine from CrankMagic by script | claude-opus-5-5 (tier A asks claude-fable-5-2) | 7 in two attempts: 5 (stopped), then 2 | Gate FAIL (attempt 1). First evaluator verdict NEEDS_WORK, then PASS. | 1. Dispatch never gave the evaluator the issue or the test results. 2. The tier A model needs a newer Claude Code; ran Opus 5.5. 3. The same gate failure looked new each cycle (test timings), in dispatch and in the Stop hook. 4. Dispatch does not push on a stop; pushed and opened the PR by hand. 5. **Rob** widened CMD-21's Touches to the project's gate, so the worker could fix its secret scan. 6. A resumed run would have failed on the PR already open. 7. The evaluator's Touches check refused folders written as `engine/` and the worker's `for-rob/` file. 8. The PR body was 815 KB, over GitHub's limit; set by hand. | 1. A test. 2. Nothing yet (follow-up A). 3. Two tests. 4. Nothing yet (follow-up B). 5. A CI check: the worker's fix to the project's secret scan, which now also catches a key shape it missed. 6. A test. 7. Two tests. 8. A test. | [project-cmd#15](https://github.com/CrankHub/project-cmd/pull/15) (merged Nov 20) |
| 2 | CMD-62 (project-cmd): three candidate looks for the world, one chosen | Codex, gpt-6.1-sol (its config default; the project's GPT tiers are unset). Judged by Claude. | 1 | NEEDS_WORK (Rob, Nov 21: the recheck counts). The run's own PASS came from an evaluator whose Touches check was not running. | 1. `--provider gpt` was refused: the project says gpt, the harness said codex. 2. The evaluator would have judged Codex's work with Codex; the project asks for Claude. 3. The dispatch could not read Codex's output (no summary, turns or usage). 4. Main moved during the run (CMD-33 merged), and the PR body showed CMD-33's files as deleted here. Body corrected by hand. 5. The evaluator's Touches check had silently never run, in this dispatch or in dispatch 1: it read Touches only as a list, and both issues write it on one line. Fixed, and the evaluator run again by hand. | 1. A test. 2. A test (closes follow-up F). 3. A test. 4. A test. 5. A test. | [project-cmd#31](https://github.com/CrankHub/project-cmd/pull/31) (merged Nov 22) |
| 3 | CMD-86 (project-cmd): `tools/qa`: close the three remaining ways a commit can hide a skipped test | claude-opus-5-5 (tier A asks claude-fable-5-2; Claude Code 2.1.282 cannot run it). Judged by Codex. | 3 in two attempts: 1 (stopped before the verdict), then 2 more on resume | NEEDS_WORK (cycle 1's work, judged on resume), then NEEDS_WORK, then PASS. | 1. The dispatch and the hooks read only `WORKFLOW.md`'s 90 minutes; the issue asks for 150. 2. A set-aside issue (no `agent-ready`, on purpose) was refused. 3. The dry run leased `tests/qa/approved-exceptions.json`, the one file the issue forbids, from a "Not `x`" line beside the Touches list. 4. The tier A model needs a newer Claude Code; ran Opus 5.5. 5. After the worker's 134-minute cycle and a passing gate, the evaluator read no acceptance criteria (CMD-86 numbers them) and the run stopped unjudged. Fixed, then resumed so the worker did not run again. | 1. Two tests. 2. A test (`--ready-note`). 3. A test. 4. Nothing yet (follow-up A). 5. Three tests (numbered lists; the dry run refuses criteria the evaluator cannot read; `--resume`). | [project-cmd#41](https://github.com/CrankHub/project-cmd/pull/41) (merged Nov 26) |
| 4 | CMD-9 (project-cmd): the figure record schema, a validator and four worked examples | Codex, gpt-6.1-sol (its config default; the project's GPT tiers are unset). Judged by Claude. | 1 | NEEDS_WORK (the project's own judge, Dec 3). The run's evaluator said PASS, but the worker's two hand-back pages were untrue. The code met all five criteria. | 1. Before the run: nothing asked the worker for the project's hand-back pages (dispatch 3 merged without them). 2. Codex's sandbox refused the commit and parts of the gate, so the worker handed back STOPPED. The dispatch then committed the work and the gate passed, and the pages stayed wrong. 3. **Rob** had a Claude worker correct the two pages, outside the harness; the project's judge passed them on its third round. | 1. Three tests (closes follow-ups D and L). 2. Three tests. 3. Nothing yet (follow-up M). | [project-cmd#43](https://github.com/CrankHub/project-cmd/pull/43) (merged Dec 3) |

First-pass PASS rate so far: 0 of 4. Interventions: 21, two by Rob. Turned into a rule: 17 of 21 (tests in this
repository, plus one CI check in the project). Four are follow-ups (A twice, B, M).

Dispatch 4 is counted the way Rob ruled on dispatch 2: when a later check finds what the run's evaluator missed, the
later verdict counts.

## Dispatch 1: CMD-21, Nov 18 and 19, 2026

- **Command:** `node dispatch/dispatch.mjs --repo <project-cmd> --issue CMD-21 --issue-file <issue file> --provider claude --model claude-opus-5-5`,
  after a `--dry-run` each time. The issue file was written from the Linear issue into the run folder, outside
  both repositories.
- **Attempt 1 (Nov 18, 14 minutes, 5 cycles, stopped at the turn cap):** the worker wrote the harvest script, the
  copy (about 13,000 files from one CrankMagic commit, with a manifest), the two deck lists, the whole-game test
  and `for-rob/CMD-21.md`. All three tests passed. The gate did not: its secret scan matched inside one card's
  file name, which the manifest has to list. The gate is shared ground in that project, so the worker stopped and
  proposed the one-line fix. That was the right call.
- **Rob's decision:** widen CMD-21's Touches to the gate, for the secret-scan pattern only.
- **Attempt 2 (Nov 19, 33 minutes, 2 cycles):** the run resumed the same worktree. Cycle 1: the worker fixed the
  pattern, the gate passed, and the evaluator said NEEDS_WORK because no test ran the harvest script itself
  (running it twice, the refusals, a missing deck). Cycle 2: the worker added four fixture tests and fixed a bug
  they found. The gate passed with 7 tests and the evaluator said PASS. The push worked. Updating the PR body
  failed: see intervention 8.
- **What the run showed about the harness:**
  - The evaluator earned its place. The gate was green, and it still found the script's own behavior untested.
  - The evaluator, the dispatch and the hooks did not agree on what Touches means. Three seams, each fine alone,
    each tested against fakes that agreed with themselves. Two of the three bugs were found by running the real
    evaluator's check against the real branch before the second attempt. Rule: before a real run, run each part's
    check against the real branch.
  - The same-failure cap did not work: test output carries timings, and both the dispatch and the Stop hook counted
    every timing change as a new failure. Cycles 2 to 5 of attempt 1 were wasted.
  - The worker had no way to say "I am blocked". It said so in plain words, and the dispatch ran it again four
    times (follow-up C).
  - GitHub's error for an oversized PR body is "GraphQL: Something went wrong", which says nothing about size.
  - The hooks refused `handback/CMD-21.md`, a file that project's rules give to the worker (follow-up D).
  - A refusal also fired on the worker's own scratch file in the OS temp folder, written by a Bash `cat >` with a
    `/c/Users/...` path. The temp folder is meant to be writable (follow-up E).
  - The evaluator ran on Claude, the same provider as the worker (follow-up F).
  - The project's own `.claude/settings.json` allow rules were ignored because the worktree folder was never
    trusted. Harmless here (the dispatch passes its own allowed tools). Worth knowing.

## Dispatch 2: CMD-62, Nov 21, 2026

- **Why this issue:** project-cmd's own sessions finished the Claude issues that opened after CMD-21 (CMD-22,
  CMD-27, CMD-28, CMD-71, CMD-75) outside the harness. The only issues still ready were GPT design issues, and
  Rob picked CMD-62 on GPT. It was the first real run of the Codex worker.
- **Command:** `node dispatch/dispatch.mjs --repo <project-cmd> --issue CMD-62 --issue-file <issue file> --provider gpt`,
  after a `--dry-run`. No `--model`: the project's GPT tiers are `unset`, so Codex used its own default.
- **The run (45 minutes, 1 cycle):** Codex worked for 31 minutes in 74 steps. It drew the three looks as SVG
  from a script, rendered them in a headless browser, chose look A, and wrote the README table, `for-rob/CMD-62.md`
  and `handback/CMD-62.md`. Its sandbox refused its own `git commit` (the worktree's git folder is outside the
  sandbox), so the dispatch committed the files. The gate passed, Claude's evaluator said PASS, and the draft PR
  opened.
- **The verdict:** NEEDS_WORK. Rob ruled on Nov 21 that the recheck counts, because the run's own PASS came from
  an evaluator whose Touches check was not running.
- **The recheck:** after the run, I found that the evaluator's Touches check had never run, in either dispatch.
  For dispatch 1 it would have found nothing: its branch was checked by hand before the second attempt. Run again
  on CMD-62 with the check working, the evaluator said NEEDS_WORK on two points:
  - `handback/CMD-62.md` is outside the Touches. The project gives that file to the worker, so this is
    follow-up D, not the worker's fault.
  - "Verification gap": no test checks the pictures, only the worker's own account. The first run judged the same
    evidence as met. The issue's own Verification asks for nothing more than is there.
- **What the run showed about the harness:**
  - The Codex path works end to end on a subscription login: no keys, one cycle, a draft PR.
  - Each part needs the project's names. The project says gpt, the harness said codex, and three places had to
    learn it.
  - An evaluator's verdict on a judgment point is not reproducible from one run (follow-up G).
  - The hooks are Claude Code settings. They did not fence the Codex worker; its sandbox did (follow-up H).
  - Main moves while a worker runs. Every comparison must be against where the branch left main.

## Dispatch 3: CMD-86, Nov 25, 2026

- **Why this issue:** project-cmd's orchestrator (CMD-65) set CMD-86 aside for the harness on Nov 24. It kept it
  out of `agent-ready` on purpose, so the project's own workers would not take it. Rob gave the go on Nov 25.
- **Before the run:** three harness gaps, each found by the dry run or by reading the issue, each fixed with a
  test that fails on the old code: the issue's own caps, a set-aside issue's readiness, and the lease (interventions
  1 to 3).
- **Command:** `node dispatch/dispatch.mjs --repo <project-cmd> --issue CMD-86 --issue-file <issue file> --provider claude --model claude-opus-5-5 --ready-note "<who set it aside>"`,
  after a `--dry-run`. Then the same with `--resume`.
- **Attempt 1 (145 minutes, 1 cycle, stopped):** the worker worked for 134 minutes and made three commits, all
  inside the Touches. The gate passed. Then the evaluator stopped the run: it read no acceptance criteria, because
  CMD-86 numbers them and it read only `-` lists. The dry run had not checked this.
- **Attempt 2 (138 minutes, resumed):** `--resume` judged the work the branch already held, without running the
  worker again.
  - Cycle 1 (the first attempt's work): NEEDS_WORK. No real `node tools/qa run HEAD`, the criterion-2 break not
    shown, and the `unused` notes incomplete.
  - Cycle 2 (55 minutes): the worker fixed all three. NEEDS_WORK again: the real run was still not where the
    evaluator could see it.
  - Cycle 3 (42 minutes): the worker merged main, ran the real QA run (GREEN, 378 of 378) and committed its whole
    output as `tests/qa/fixtures/suites/real-run.txt`, home folder hidden. PASS, push, draft PR.
- **What the run showed about the harness:**
  - The evaluator was right both times. The worker had ended its first cycle on "Waiting for the real run.", with
    that run still going. The Stop hook let it stop, because the gate passed (follow-up I).
  - The evaluator sees the gate output and the diff, nothing else. The worker's only way to show a run the gate
    does not do was to commit it into the project (follow-up J).
  - The worker's own report counted 3 or 4 turns for cycles of 42 to 134 minutes. The turn cap cannot see that
    work; only the wall-time cap can (follow-up K).
  - The worker wrote neither `for-rob/CMD-86.md` nor `handback/CMD-86.md`, though project-cmd's `AGENTS.md`
    asks for both. The dispatch prompt does not name them (follow-up L).
  - A cycle of this issue is 20 to 60 minutes, and the gate alone is 10 to 13. A 150-minute cap left room for
    three cycles at most.
  - Check each seam on the real issue text before a long run. The dry run now does this for the criteria.

## Dispatch 4: CMD-9, Nov 26, 2026

- **Why this issue:** the second issue project-cmd's orchestrator set aside for the harness. Rob gave the go on
  Nov 25. It ran on GPT to keep the mix of providers.
- **Before the run:** the prompt, the dry run and a check now ask for the project's hand-back pages, and the hooks
  and the evaluator let the worker write them (intervention 1).
- **Command:** `node dispatch/dispatch.mjs --repo <project-cmd> --issue CMD-9 --issue-file <issue file> --provider gpt --ready-note "<who set it aside>"`,
  after a `--dry-run`.
- **The run (48 minutes, 1 cycle):** Codex worked for 34 minutes in 79 steps. The gate passed in 13 minutes, Claude's
  evaluator said PASS, and the draft PR opened with both hand-back pages in it.
- **What was wrong with it:** the worker could not commit inside its sandbox, and its own gate run failed there. It
  said so in both pages, truthfully at the time. The dispatch then committed the work and the gate passed, so the pages
  were untrue by the time the PR opened.
- **The fix, not yet used on a real issue:** the prompt tells a Codex worker what its sandbox cannot do, a hand-back
  page that opens with STOPPED goes back to the worker when the gate passes, and `--feedback <file>` gives a rerun a
  person's note. A rerun on CMD-9 was prepared but never started.
- **What happened instead:** on Dec 2 and 3 the project's own judge said NEEDS_WORK twice, both times on the pages
  (the first time also because its own gate run hit an unrelated failure), and PASS once a Claude worker had corrected
  them. Merged on Dec 3.
- **What the run showed about the harness:**
  - The evaluator passed a branch whose own pages said the work was stopped and the gate had failed (follow-up M).
  - Codex's sandbox stays closed to the project's git folder on purpose: hooks and config in it run outside the sandbox.
  - Only `--resume` keeps an earlier run's records (follow-up N).

## Follow-ups the dispatches found

- **A. The model tier.** Dispatch does not read `providers.<name>.tiers` from `WORKFLOW.md`, and it does not check
  that the installed CLI can run the model. Tier A for Claude in project-cmd needs Claude Code 2.1.290 or newer.
  The hooks were proven on 2.1.282, so updating means proving them again.
- **B. Push on a stop.** project-cmd's `AGENTS.md` asks that every stop leaves the branch pushed, a draft PR open
  and the issue Blocked. Dispatch stops without pushing. Proposed: on a stop with commits, push and open the draft
  PR with the stop reason in its body.
- **C. A blocked signal.** A worker that cannot go on should be able to say so (a line in its progress file, or a
  marker file), and dispatch should stop at once instead of running it again.
- **D. The worker's own files.** Done in dispatch 4: `handback/**` is the worker's own, beside `for-rob/**`, in the
  hooks and in the evaluator's Touches check. It is not part of the Touches.
- **E. Temp-folder writes from Bash.** Check the `outside-touches` rule against MSYS-style paths (`/c/Users/...`)
  under the OS temp folder.
- **F. The evaluator's provider.** Done in dispatch 2: dispatch follows `WORKFLOW.md` `providers.evaluate`, and
  `--evaluator` overrides.
- **G. One verdict is one sample.** The same branch and evidence got PASS, then NEEDS_WORK on "verification gap".
  Options: run the evaluator twice and take NEEDS_WORK when they disagree, or say in the issue template what
  verification a picture or document issue needs.
- **H. A fence for Codex.** The hooks are Claude Code settings. Codex has hooks of its own; until they are wired,
  a Codex worker is held by its sandbox, the gate and the evaluator's Touches check only.
- **I. Stopping with work still running.** A worker that started a long check in the background can stop before
  it ends, and the Stop hook allows it when the gate passes. Proposed: the prompt says to wait for every check it
  starts, and the Stop hook refuses a stop while the worker's background tasks run, if Claude Code exposes them.
- **J. A place for evidence.** The evaluator reads only the gate output and the diff. Proposed: a file in the
  worktree's run folder (outside the commit) where the worker puts the output of checks the gate does not run;
  the evaluator reads it as evidence.
- **K. The turn count.** `claude -p` reports the turns of its last stretch only. Count turns from the hooks' log,
  or drop the turn cap for Claude workers and rely on wall time.
- **L. The project's hand-back files.** Done in dispatch 4: the prompt names them, and a cycle without them goes back
  to the worker.
- **M. Untrue hand-back pages.** The evaluator judges the code against the issue and does not check what the hand-back
  pages say. Dispatch now catches a page that opens with STOPPED, and nothing else. Proposed: the evaluator reads the
  pages against the gate output and the head commit.
- **N. Records of a rerun.** A rerun without `--resume` writes over the earlier run's files. With `--resume`, every file
  in the run folder moves to `attempt-<n>/`, including an issue file kept there, which the evaluator then cannot find.
  Until this is fixed, keep the issue file outside the run folder. Proposed: always set the earlier run aside, and copy
  the issue file into the run.

## Next dispatches (5 to 10)

Paused. Rob froze project-cmd on Dec 11, 2026, and deferred the harness work the same day (ROB-631). Nothing is
dispatched until Rob says so. No issue is set aside for the harness.

## Risk list proposal

None from dispatches 1 to 4.
