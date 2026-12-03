---
name: pre-push-review
description: Review a change before it is pushed, with up to five parallel read-only reviewer subagents (correctness, domain, safety, conventions, tests), then verify each finding against the code, fix the real ones, re-run the project's checks and re-review once. Use before opening a PR or pushing a branch, or with --quick before pushing a small fix.
argument-hint: "[--model session|sonnet|opus|haiku|fable] [--lanes correctness,tests,...] [--quick] [base branch | files | commit | PR number]"
---

# Pre-push review

You (the main session) orchestrate the review. The reviewers are read-only subagents shipped with this plugin; they
find problems, and you decide what is real and fix it. Follow the steps in order.

Arguments: `$ARGUMENTS`

## 0. Read the arguments

- `--model <value>`: the reviewer model. `session` means the model of this session. Any other value is passed as the
  Agent tool's `model` (`sonnet`, `opus`, `haiku`, `fable`).
- `--lanes <list>`: run only these lanes (any of `correctness`, `domain`, `safety`, `conventions`, `tests`).
- `--quick`: a small-fix check, such as fixes for PR review comments or CI. Run only the correctness lane, on the
  changes since the last push (`git diff @{upstream}` when there is an upstream, else since the last reviewed commit),
  with one round and no re-review.
- Anything else is the target: a base branch, a list of files, a commit or range, or a PR number (read it with
  `gh pr diff <n>` and `gh pr view <n>`).

## 1. Pick the reviewer model

If `--model` was given, use it. Otherwise, if the user already picked a reviewer model earlier in this session, use the
same one and say so in one line. Otherwise ask with AskUserQuestion, one question:

- Question: "Which model should the reviewers use? Five reviewers run per full review, so a smaller model saves usage."
- Header: "Reviewers"
- Options, in this order:
  1. "Same as this session (Recommended)": name the session's model in the description; best findings, highest usage.
  2. "Sonnet": good findings at lower usage.
  3. "Haiku": cheapest; best for --quick checks.
  4. "Opus": strong findings; more usage than Sonnet.
  (The user can type another alias, such as `fable`, under "Other".)

If no one can answer (an unattended run), use the session's model. Remember the choice for the rest of the session.

When the choice is the session's model, launch the reviewers **without** a `model` parameter (the agents inherit the
session's model). Otherwise pass the chosen alias as the Agent tool's `model` parameter on every reviewer launch,
including re-review rounds.

## 2. Scope, checks and brief

1. **Base.** Unless the target names one: the PR's base branch if this branch has an open PR
   (`gh pr view --json baseRefName`), else the remote's default branch
   (`git symbolic-ref --short refs/remotes/origin/HEAD`), else `main`.
2. **Diff.** `git diff <base>...HEAD`, plus `git diff` and `git diff --staged` for uncommitted work. List the changed
   files (`--stat`). If there is nothing to review, say so and stop. The change is **docs-only** when every changed
   file is prose for people to read (Markdown, plain text or images) and none is code, config, build or test. Files
   that Claude or a tool follows as instructions are not docs, whatever their extension or folder: skills, agent and
   command definitions, prompts, hooks, `CLAUDE.md` and review guides. When unsure, the change is not docs-only.
3. **Project guide.** Read `.claude/review-guide.md` if it exists. If it doesn't, say in one line that the reviewers
   will fall back to `CLAUDE.md`, the README and nearby code, and that a guide can be started from
   `${CLAUDE_PLUGIN_ROOT}/templates/review-guide.md`. Don't stop to write one.
4. **Checks.** Run the build, tests and formatter (from the guide's `## Checks` section, else `CLAUDE.md`, else the
   project's usual commands) unless they already passed on this exact state earlier in this session. Fix failures
   before reviewing; reviewers should not spend effort on what the checks catch. For a docs-only change, skip the
   build and tests (nothing they read changed) and say so; run the formatter only if it checks the changed files.
5. **Brief.** Write one brief that every reviewer gets. It describes the change, never what to look for: each lane
   already knows its job, and a check written into the shared brief is done by every lane, which duplicates findings.
   The brief holds:
   - the intent of the change in two or three sentences;
   - the base, and the exact git commands that show the diff to review;
   - the changed files;
   - the lanes running in this round, so each reviewer knows which owners are missing;
   - what has already been checked (build, tests, format, any manual check) and the result;
   - for a docs-only change, that it is docs-only;
   - for a re-review round: which earlier findings were fixed and how, so they aren't re-reported.

## 3. Pick the lanes

The five lanes, and the `subagent_type` for each:

| Lane | Agent |
|---|---|
| correctness | `code-reviews:review-correctness` |
| domain | `code-reviews:review-domain` |
| safety | `code-reviews:review-safety` |
| conventions | `code-reviews:review-conventions` |
| tests | `code-reviews:review-tests` |

`--lanes` or `--quick` picks the lanes outright: run exactly those, without the narrowing below. Otherwise start
from all five. When the diff is only one kind of file, **run only** the lanes listed for it:

| The diff is only | Run only |
|---|---|
| Docs (docs-only, step 2) | domain, safety; plus conventions when the docs state code or test rules (a contributing or style guide) |
| Tests | tests, safety, correctness |
| Config, CI or build files | safety, correctness |

Then skip:

- any other lane the diff can't touch;
- domain, when the guide and docs hold no domain rules and no user-facing text changed (docs count as user-facing
  text, so a docs-only change keeps domain);
- any lane the guide's `## Lanes` section says to skip.

Say in one line which lanes run and why any were skipped.

## 4. Fan out

Launch every chosen reviewer in **one message** (one Agent call per lane, in the same response) so they run in
parallel. Each gets the same brief, plus one line naming its lane; if you need to ask for something specific, put it
in that line, for that lane only. Apply the model choice from step 1. Wait for all of
them.

## 5. Verify every finding

Reviewers are wrong part of the time. For each finding, read the cited code yourself and decide:

- **Real:** the scenario holds. Fix it in step 6.
- **Not real:** say why in one line (the guard that already exists, the input that can't occur, the misread code).
- **Real but out of scope:** a genuine problem the change didn't introduce or that needs its own change. It becomes a
  follow-up; don't fix it here.

Each concern has one owning lane (the agents' "What not to report" sections name it), so duplicates should be rare.
When two lanes still report the same problem, merge them into one finding under the owning lane (if neither owns it,
the one that comes first in the step 3 table) and name the other lanes in the report.

A reviewer may end with an `Outside my lane:` list of one-line leads for other lanes. Check each lead like a finding.
If the owning lane already reported it, it is a duplicate; otherwise it becomes a finding under the owning lane, even
when that lane didn't run (don't launch it just for the lead).

A reply of `No <lane> issues found.` means that lane found nothing (an `Outside my lane:` list may still follow).

## 6. Fix

Before fixing, note the current commit (`git rev-parse HEAD`) and whether the working tree is clean, so the fix delta
can be named later. Fix the real findings, smallest change first. Then run the same checks as in step 2 and make them
pass.

## 7. Re-review, at most once

Re-review only if a fixed finding was Critical or High, or the fixes changed more than a few lines of code, config,
tests or instruction files (step 2); docs fixes don't count. Run only the lanes that ran and had real findings (a
verified lead counts for the lane that raised it, not for a lane that never ran), on the fix delta only:
`git diff <noted commit>` when the tree was clean before fixing, otherwise name the changed files and hunks in the
brief. Then verify and fix as in steps 5 and 6.

Two review rounds in total is the cap (one with `--quick`). Anything still open after that goes in the report as open;
don't loop on it.

## 8. Report

In chat, a short table:

| Lane | Finding | Severity | Verdict |
|---|---|---|---|
| correctness | Stale preview after async load | High | Fixed |
| tests | No test for duplicate import | Medium | Fixed |
| conventions | Helper duplicates `FormatAmount` | Low | Not real: different rounding rule |
| safety | Old parser lacks size limit | Medium | Follow-up |

Then: lanes skipped and why, the reviewer model, the number of rounds, the checks that passed after the fixes, and
how many findings were duplicates or outside-lane leads. Many duplicates mean the lanes or the brief overlap.

If the user asked to push (or this review was run as part of pushing), commit any fixes (following the project's
commit rules) and push. Otherwise ask whether to commit and push.

When a PR is opened or updated for this change, add a `## Pre-push review` section to its description with counts and
kinds only, for example "5 lanes, 1 round, Sonnet: 3 fixed (2 correctness, 1 tests), 1 rejected, 1 follow-up". A
finding several lanes reported counts once. Never copy code, data or values from the findings into the PR
description.

Offer each follow-up as its own task rather than fixing it in this change.
