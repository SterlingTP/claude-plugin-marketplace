# code-reviews

Code review skills for Claude Code. The first, `pre-push-review`, has Claude review a change *before* it is pushed. Five read-only reviewer subagents run in parallel, each in one lane.
The main session checks every finding against the code, fixes the real ones, re-runs the build and tests, and
re-reviews the fixes once. A hosted PR reviewer (such as Copilot code review at a lighter setting) becomes a second net
rather than the main one.

Adapted from [Code reviews with Claude subagents](https://hamy.xyz/blog/2026-02_code-reviews-claude-subagents):

| The post | This plugin |
|---|---|
| 9 parallel reviewers | 5 lanes |
| Tests and linters run as agents | The main session runs the build, tests and formatter itself |
| No verification step | The main session checks each finding against the code before acting on it |
| No limit on the fix-and-review loop | At most two review rounds |

## Use

```
/code-reviews:pre-push-review
```

Claude can also run it on its own when you ask it to review before pushing. Arguments, all optional:

| Argument | Meaning |
|---|---|
| `--model session\|sonnet\|opus\|haiku\|fable` | Reviewer model. Without it you're asked once per session (default: the session's model). |
| `--lanes correctness,tests` | Run only these lanes. |
| `--quick` | Small-fix check: correctness lane only, on the changes since the last push, one round. |
| a base branch, files, a commit or range, or a PR number | What to review. Default: the branch against its base, plus uncommitted changes. |

### What a run does

1. **Model.** Asks which model the reviewers use (the session's model is the suggested default), unless `--model` was
   given or you already chose this session.
2. **Scope and checks.** Finds the base, reads the diff and the project guide, runs the build, tests and formatter,
   and writes one brief for all reviewers. A docs-only change skips the build and tests.
3. **Lanes.** `--lanes` or `--quick` picks them outright. Otherwise a narrow diff runs only the lanes it can touch:
   docs-only runs domain and safety (plus conventions when the docs state code rules), tests-only runs tests, safety
   and correctness, and config-only runs safety and correctness. Skills, agents, prompts, `CLAUDE.md` and review
   guides are instructions, not docs, so they get the full set. When unsure, a change isn't docs-only.
4. **Fan out.** Launches the reviewers in one message so they run in parallel.
5. **Verify.** Reads the cited code for each finding: real, not real (with a one-line reason), or real but out of scope
   (a follow-up). Outside-lane leads are checked the same way. A finding from several lanes is merged under its
   owning lane and counted once.
6. **Fix** the real findings and re-run the checks.
7. **Re-review**, only if something was Critical or High or the fixes changed more than a few lines of code, config,
   tests or instruction files (docs fixes don't count), with only the lanes that had findings, on the fix delta. Two
   rounds at most.
8. **Report** a table of findings and verdicts, then push if you asked it to. The PR description gets a
   "Pre-push review" section with counts and kinds only.

## The lanes

| Lane | Agent | Looks for |
|---|---|---|
| Correctness | `review-correctness` | Wrong results, lost or duplicated data, races, boundaries, async and UI-state bugs, code that doesn't do what its docs say |
| Domain | `review-domain` | Broken business rules, wrong numbers, untrue user-facing text, docs that are wrong about the code |
| Safety | `review-safety` | Secrets or real-looking data anywhere (test data included), unsafe file handling, risky migrations, untrusted input |
| Conventions | `review-conventions` | Layering, patterns, duplicated production helpers, over-engineering, misleading names and code comments |
| Tests | `review-tests` | Missing tests for risky behaviour, tests that pass for the wrong reason, flakiness, duplicated test setup |

Each concern has exactly one owning lane, and each agent's "What not to report" names the owner of the nearby
concerns it leaves alone. This keeps the same problem from being reported by several lanes. A reviewer lists problems
outside its lane as one-line leads under `Outside my lane:` (always when the owning lane isn't running, otherwise only
serious ones), and the main session checks them. The shared brief describes the change only, never what to look for,
so it doesn't pull every lane onto the same check.

Each reviewer is read-only (Read, Grep, Glob, and Bash for git only), reports at most 5–6 findings in a fixed format
(severity, file:line, problem, concrete scenario, smallest fix), and replies `No <lane> issues found.` when clean.

## Project review guide

The reviewers are generic. Project rules go in `.claude/review-guide.md` in each project, with a section per lane
(`## Correctness`, `## Domain`, `## Safety`, `## Conventions`, `## Tests`), plus `## Checks` for the build and test
commands and an optional `## Lanes` to skip lanes for that project. Start from
[templates/review-guide.md](templates/review-guide.md).

Without a guide, the reviewers fall back to `CLAUDE.md`, the README and nearby code.

## Suggested workflow

- **Before opening a PR:** run `/code-reviews:pre-push-review`, let it fix, then push and open the PR.
- **Before pushing a small fix** (review comments, CI): `/code-reviews:pre-push-review --quick`.
- To make it a habit, add a line to the project's `CLAUDE.md`, such as "Run /code-reviews:pre-push-review before
  every push; use --quick for small fixes to an open PR."

## Cost

A full review is up to five subagent runs, each reading the diff and some surrounding code: a few times the tokens of
one review pass. Lane skipping, the two-round cap, `--quick` for small fixes and a smaller reviewer model keep it
bounded. After a few PRs, look at how many findings were real per lane, and skip lanes that rarely find anything
(`--lanes`, or the guide's `## Lanes` section).
