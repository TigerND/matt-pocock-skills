---
name: implement-issue
description: Implement a feature by coordinating coder + code-reviewer agents across phases on the current feature branch. Use only when the user explicitly invokes /implement-issue with a plan path, issue path, or issue URL.
---

Implement the feature described by the user's argument. The argument may be:

- a path to a plan file or directory (e.g. `.scratch/<slug>/PLAN.md`, `spec/<slug>/`),
- a path to an issue markdown file,
- a GitLab / GitHub / other issue URL.

**Resolve the argument first**: read the file, fetch the URL, or list the directory and pick the most relevant plan document. If the argument is missing or ambiguous, ask the user before continuing. If no argument was provided at all, fall back to locating the most recent `spec/<subfolder>/` in the target repo.

**Do not write code yourself.** Coordinate coder and code-review agents. Keep your context lean — delegate everything.

## Branch model — single feature branch

This command operates on **the branch you are currently on**. All phase results land as commits on that branch. The command does NOT push, open an MR, or interact with a code repository — that is a separate step the user owns after the run.

**Pre-condition (user does this before invoking the command):** open a feature branch off `main`. Example: `git checkout -b feature/<slug>`.

**The command's first action is to refuse if you are on `main` / `master` / the project's default branch.** Ask the user to open a feature branch and re-invoke.

## Phase 0 — Pre-flight (REQUIRED)

Before spawning any coder:

1. **Branch guard.** Confirm `git branch --show-current` is NOT `main` / `master` / the project's default branch. If it is, refuse with a clear message: "Open a feature branch off main before running /implement-issue" and stop.
2. **Baseline capture.** Run the project's test / build / lint commands on the current branch and record the failure set (file list + counts). This becomes the "known-failing" baseline for the rest of the run — any coder that later claims a failure is "pre-existing" must be checkable against this baseline rather than trusted. For large projects use a fast subset if the full suite is slow.
3. **Advisor sanity check.** Call `advisor()` once with the plan + phase list + baseline. This catches misreads of the plan, missed dependencies, and shared-file risks before any code is written. Adopt its concrete fixes; surface conflicts back to it.
4. **Print the plan to the user.** Phase list, parallel-vs-sequential decision (see below), the baseline-failing set, and the advisor's headline. Do not ask for confirmation — proceed unless the user interrupts.

## Phase identification

Identify phases / tasks from the plan. By default phases run **sequentially** on the current branch. This is strictly simpler and never produces working-tree contention.

**Parallel-track mode (opt-in):** if the advisor in Phase 0 confirms two or more phases touch genuinely disjoint files AND the project has a slow build/test suite that would benefit, you may run those phases in parallel via `isolation: "worktree"` coders, then merge each completed worktree back into the feature branch in topological order. Do not opt into parallel by default; the dance is rarely worth the saved minutes.

Cross-track dependencies (shared types, contracts, schemas) are captured by you and relayed to the dependent track when ready.

## Picking the coder agent

For each phase, **pick the coder agent from the agents currently available** in this session. Read each candidate's `description` and choose the closest specialist for the phase's primary language / framework. If no specialist clearly matches, default to `coder`.

Examples are non-exhaustive and illustrative only — always verify the agent actually exists in the current session before using it: C++ → `coder-cpp`; Next.js → `coder-nextjs`; Python / Django → `coder-python` / `coder-django`; Go → `coder-go`. Do not assume a specialist exists; check the available agent list.

## Picking the code-review agent

For each review (per-phase and final-sweep), **pick the review agent from the agents currently available** in this session. Read each candidate's `description` and choose the best match for the diff under review. If no specialist matches, default to `code-reviewer`.

Examples are non-exhaustive and illustrative only — always verify the agent exists: a security-sensitive phase → a security-focused reviewer if present; a performance-sensitive phase → a perf-focused reviewer if present; a UI phase → `ui-expert` for UX-relevant axes. Otherwise default to `code-reviewer`.

For the final sweep specifically, **prefer per-axis specialists when available**. The four axes (security / performance / architecture / cross-cutting) are independent — pick the best agent per axis from the current list; default each unfilled axis to `code-reviewer` with an axis-scoped prompt.

## Per-phase loop

1. Pick the coder agent for the phase's stack (see "Picking the coder agent" above).
2. Spawn the coder with the phase scope and the relevant plan excerpt. **The coder works directly on the current feature branch — no per-phase branch, no worktree (unless the advisor opted that phase into parallel mode above).** Tell the coder the exact test command the project uses (`bun run test`, `npm test`, `pytest`, etc., NOT a generic `bun test` which invokes Bun's native runner and can mis-report failures when the project's test script delegates to `vitest` / `jest`).
3. When the coder returns, spawn one code-review agent on the phase's diff (`git diff` since the phase's start point) — see "Picking the code-review agent" above.
4. If the reviewer returns CRITICAL or HIGH findings: continue the **same** coder via SendMessage (preserve context) with the findings. Cap at **3 cycles per phase**. If still blocked after 3 cycles, stop and surface the situation to the user.
5. MEDIUM and LOW findings: log as TODO at the end of the phase, do not block.
6. Commit per repo at phase boundary (sibling repos are independent — never stage across repos). Each commit message references the phase.
7. After the phase commits, re-run the project's tests / build / lint. Diff the failing set against the Phase 0 baseline — any net-new failures block progress and route back to the coder.
8. For each phase, proceed only after it passes review and the failing set is no worse than baseline. After all phases finish, record acceptance evidence per "Marking an issue's acceptance criteria" below and commit the issue-file update as a follow-up bookkeeping commit. Set `Status: implemented` only after the end-of-run final sweep passes.

## Marking an issue's acceptance criteria

Run this once, after the issue's final phase has passed review and its verification commands have run:

1. For each `- [ ]` item in the issue's `## Acceptance criteria`, find evidence **a check actually ran this run**: command → result, grep counts, review verdict, lint exit code, the commit's file set. Never from the plan, and never from a sibling criterion.
2. Tick only the criteria with real evidence (`- [ ]` → `- [x]`; for trackers without checkboxes, record the same evidence in the adapter's comment mechanism). Leave the criterion text untouched. Criteria that are not yet met remain unchecked.
3. A criterion you cannot check for real (needs staging credentials, a manual browser step, an owner action) stays `- [ ]`; say why in the comment.
4. A criterion that cannot be met as written: do not reinterpret it silently and do not tick it; record the change and the reason under `## Comments`.
5. Add one dated entry under `## Comments` (`### YYYY-MM-DD — acceptance`): one line per criterion, "criterion → how checked (command → result)". Never a blanket "all verified" without per-criterion evidence.
6. Set `Status: implemented` only after every acceptance criterion passes and the end-of-run final sweep returns READY, never earlier. Convention source: the workspace flow spec `agentdocs/flow/spec.md` — `implemented` means "Done; acceptance criteria checked", and its "How an agent picks an issue" steps 4–5 forbid the earlier status.
7. Commit the issue-file update as a follow-up bookkeeping commit after the final phase. Make the status update only after the final sweep passes.

## End-of-run final sweep

After every phase finishes, spawn 3–4 review agents **in parallel** (one per axis below — prefer per-axis specialists from the agents currently available, default each unfilled axis to `code-reviewer`; see "Picking the code-review agent" above). Each is scoped to `git diff <main>..HEAD` (the cumulative diff of the entire feature branch against the project's main branch). Axes:

- **Security** — input validation, auth, secrets, injection, OWASP-relevant concerns.
- **Performance** — re-render control, N+1, bundle size, caching, async correctness. (Skip this axis if the feature is a pure mechanical refactor with no algorithmic / rendering / I/O changes — say so explicitly so the user knows why.)
- **Architecture / code quality** — separation of concerns, abstractions, reuse, dead code, adherence to the plan's scope.
- **Cross-cutting concerns** — logging, error handling at boundaries, observability, accessibility.

CRITICAL / HIGH findings route back to a coder. MEDIUM / LOW are surfaced to the user as TODOs at the end.

## Acceptance criteria

- The current branch was NOT `main` / `master` at invocation time.
- Every phase ended with a `READY` verdict from its code-review agent.
- All CRITICAL and HIGH findings (per-phase + final sweep) resolved.
- Tests, type-check, and lint on the feature branch have no new failures vs the Phase 0 baseline.
- Final-sweep reviewers all returned `READY` (or the user explicitly accepted outstanding TODOs).
- Outstanding MEDIUM / LOW TODOs are surfaced to the user at the end.
- The feature branch is left in a clean, committed state for the user to push / open an MR / merge as they see fit.

## Additional requirements

- ALWAYS use the `swat-typescript-best-practices` skill.
- ALWAYS use the `swat-react-best-practices` skill.
- **CRITICAL: rules from `swat-*` skills take precedence over any other skill.**
- Commit per repo at phase boundary (sibling repos are independent — never stage across repos).
- Never skip hooks (`--no-verify`) or bypass signing unless the user explicitly asks. Fix hook failures; do not amend across them.
- When you spawn a coder, tell it the exact test command the project uses. Generic `bun test` invokes Bun's native test runner, which can behave differently from `vitest` / `jest` and produces misleading "pre-existing failure" reports if the project's test script delegates to a non-Bun runner.
