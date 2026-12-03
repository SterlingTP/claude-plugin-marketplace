# Review guide

<!--
Project review guide for the code-reviews plugin (its pre-push-review skill). Copy this file to `.claude/review-guide.md` in your project and
fill in what applies. Each reviewer reads the overview and its own section, so keep sections short and specific:
rules, traps and pointers to the documents that hold the rest. Delete a section's placeholder text rather than leaving
it in. A section you leave out makes that reviewer fall back to CLAUDE.md, the README and nearby code.
-->

<!-- Two or three sentences: what the project is, its stack, who uses it. -->

## Checks

<!--
For the main session, not the reviewers: the commands to run before every push and after every round of fixes.
Example:
- Build: `dotnet build`
- Tests: `dotnet test`
- Format: `dotnet format --verify-no-changes`
-->

## Correctness

<!--
Known traps in this codebase that a reviewer should check for. Examples:
- Async UI results that land after the page's data was replaced; how pages guard against it.
- "Validate everything before changing anything" in write paths.
- Values normalized before storing that must be compared normalized.
-->

## Domain

<!--
The business rules the code must keep, stated briefly, with pointers to the specs or decision records that hold the
detail (file and section). Also who reads the user-facing text and how plain it must be.
Leave this section out if the project has no domain rules beyond general correctness.
-->

## Safety

<!--
What counts as real or private data for this project and must never be committed, and what made-up test data looks
like. Rules for shared files or storage. Migration rules (for example "never edit a shipped migration; extend the
upgrade tests when a table is rebuilt"). Untrusted inputs and how they must be parsed.
-->

## Conventions

<!--
Layers and which way dependencies point, the patterns new code must follow (error handling, data access, UI
structure), and one or two example files to compare new code with. Point to the docs that hold the full standards.
-->

## Tests

<!--
Test frameworks, shared helpers and fixtures new tests should use (with paths), and the rules for test data.
-->

## Lanes

<!--
Optional. Lanes to skip for this project, one per line with a reason, for example:
- Skip domain: no business rules beyond general correctness.
-->
