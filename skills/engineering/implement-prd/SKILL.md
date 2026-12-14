---
name: implement-prd
description: Implement a parent PRD by working through all of its child sub-issues across phases on the current feature branch. Use only when the user explicitly invokes /implement-prd with a path to a Markdown PRD or a GitLab / GitHub / Jira issue URL or ID.
---

Implement the parent PRD identified by the user's argument by running each of its child sub-issues through the `/implement-issue` per-phase loop, then applying tracker bookkeeping at the end.

**Do not write code yourself.** Coordinate coder and code-review agents. Keep your context lean — delegate everything.

## Tracker detection

Match the argument shape, in this order, to pick the adapter:

| Argument shape | Tracker |
|---|---|
| Filesystem path to a directory or `.md` (e.g. `.scratch/<slug>/`, `.scratch/<slug>/PRD.md`, `spec/<date>-<slug>/`) | **Markdown** |
| URL on `*.atlassian.net`, OR argument matches `^[A-Z][A-Z0-9]+-\d+$` (e.g. `PROJ-123`) | **Jira** |
| URL on `github.com` | **GitHub** |
| URL on a host containing `/-/issues/` | **GitLab** |
| Bare `#<iid>` (no host) | Resolve from the cwd repo's `git remote -v` — GitHub or GitLab |

If the argument is ambiguous or no shape matches, ask the user which tracker before continuing.

Once detected, **read the matching adapter file** before doing any tracker I/O:

- Markdown → `./adapters/markdown.md`
- GitLab → `./adapters/gitlab.md`
- GitHub → `./adapters/github.md`
- Jira → `./adapters/jira.md`

Adapter paths are relative to this skill's directory — resolve against the location of this SKILL.md before passing to the Read tool.

Each adapter defines the five operations the orchestrator uses: **fetchParent**, **listChildren**, **fetchChildBody**, **postComment**, **markStatus**.

## Branch model — single feature branch

Operates on **the branch you are currently on**. All child results land as commits on that branch.

This skill **does not push, open an MR/PR, or interact with the code host.** The user owns those steps after the run. The skill prints a summary they can paste into the MR/PR description.

**Pre-condition:** the user opens a feature branch off `main` before invoking. Example: `git checkout -b feature/<parent-id>-<slug>`.

**First action: refuse if the current branch is `main` / `master` / the project's default branch.** Ask the user to open a feature branch and re-invoke.

## Phase 0 — Discover sub-issues and build the plan

1. Use the adapter's **fetchParent** to load the parent PRD. Confirm it exists.
2. Use the adapter's **listChildren** to enumerate children. If the adapter has a primary discovery mechanism (linked-items API, JQL, sub-issues), use it; fall back to body-parse on `Parent PRD: #<iid>` when the primary returns zero edges. Warn the user when fallback was used.
3. For each child, use the adapter's **fetchChildBody** to read the spec. Parse its `## Blocked by` section AND any tracker-native dep edges the adapter exposes. Merge both sources.
4. Build a dependency graph. Detect cycles — abort with a clear error if one exists.
5. Topologically sort. Children with no inbound deps on others in the same set group into one wave; serialize across waves. Within a wave, children still run sequentially in this single-branch model.

## Phase 0.5 — Pre-flight (REQUIRED)

Before spawning any coder:

1. **Branch guard.** Confirm `git branch --show-current` is NOT `main` / `master` / the project's default branch. If it is, refuse: "Open a feature branch off main before running /implement-prd" and stop.
2. **Baseline capture.** Run the project's test / build / lint commands on the current branch and record the failure set (file list + counts). This becomes the "known-failing" baseline — any coder that later claims a failure is "pre-existing" must be checkable against this baseline. For large projects use a fast subset.
3. **Advisor sanity check.** Call `advisor()` once with the plan (tracker name, child list + wave order + baseline). This catches misreads of the PRD, missed dependencies, and shared-file risks before any code is written. Adopt its concrete fixes; surface conflicts back to it.
4. **Print the plan to the user.** Tracker name, child list, discovery source (primary API vs body-parse fallback), wave order, baseline-failing set, advisor's headline. Do not ask for confirmation — proceed unless the user interrupts.

## Phase 1 — Per-sub-issue implementation

For each child, in topological order (sequential — no parallel coders sharing the working tree):

1. Treat the child's body as the spec. Sections expected: `## What to build`, `## Acceptance criteria`, `## Blocked by`.
2. Run the `/implement-issue` per-phase loop for this child:
   - Identify phases within the child if its acceptance criteria suggest more than one logical step; otherwise the whole child is a single phase.
   - Pick the coder agent from the agents currently available in this session: read each candidate's `description` and choose the closest specialist for the child's primary language / framework. If no specialist clearly matches, default to `coder`. Examples are non-exhaustive and illustrative — always verify the agent exists before using it: C++ → `coder-cpp`; Next.js → `coder-nextjs`; Python / Django → `coder-python` / `coder-django`; Go → `coder-go`.
   - Spawn the coder with the child's spec and the relevant phase scope. **Coders work directly on the current feature branch — no per-child branch, no worktree.** Tell each coder the exact test command the project uses (`bun run test`, `npm test`, `pytest`, etc., NOT generic `bun test`).
   - When the coder returns, spawn one code-review agent on the phase diff (`git diff` since the phase's start point). Pick from the review agents currently available: read each candidate's `description` and prefer specialists relevant to the diff (security-, performance-, or UX-focused reviewers when present); default to `code-reviewer`.
   - CRITICAL / HIGH findings: continue the same coder via SendMessage with the findings. Cap at 3 cycles per phase. If still blocked, stop and surface the situation to the user.
   - MEDIUM / LOW findings: record as TODOs, do not block.
   - Commit at phase boundaries. Each commit message references the child issue ID.
3. After the child's last phase passes review, re-run tests / build / lint. Diff the failing set against the Phase 0.5 baseline; net-new failures block the run and route back to the coder.
4. After the child's last phase passes review and verification, record its acceptance evidence per "Marking an issue's acceptance criteria" below and commit the issue-file update as bookkeeping. Defer `Status: implemented` until Phase 3 close-out.
5. Use the adapter's **postComment** to record the commit SHA list on the child.

If a child fails repeatedly (3-cycle cap hit), record it, surface to the user, and choose: continue with later children (the failed child's slice is missing from the final state) or abort the run (`git reset --hard <pre-child-sha>`). Do not silently skip.

## Marking an issue's acceptance criteria

Run this once, after the child's last phase passes review and its verification commands have run (Phase 1 step 3):

1. For each `- [ ]` item in the child's `## Acceptance criteria`, find evidence **a check actually ran this run**: command → result, grep counts, review verdict, lint exit code, the commit's file set. Never from the plan, and never from a sibling criterion.
2. Tick only the criteria with real evidence (`- [ ]` → `- [x]`; for trackers without checkboxes, record the same evidence in the adapter's comment mechanism). Leave the criterion text untouched. Criteria that are not yet met remain unchecked.
3. A criterion you cannot check for real (needs staging credentials, a manual browser step, an owner action) stays `- [ ]`; say why in the comment.
4. A criterion that cannot be met as written: do not reinterpret it silently and do not tick it; record the change and the reason under `## Comments`.
5. Add one dated entry under `## Comments` (`### YYYY-MM-DD — acceptance`): one line per criterion, "criterion → how checked (command → result)". Never a blanket "all verified" without per-criterion evidence.
6. Do not set the child's `Status: implemented` here. Phase 3 applies that status only after every child's acceptance criteria pass and the final sweep returns READY. Convention source: the workspace flow spec `agentdocs/flow/spec.md` — `implemented` means "Done; acceptance criteria checked", and its "How an agent picks an issue" steps 4–5 forbid the earlier status.
7. Commit the acceptance evidence as a bookkeeping update after the child's last phase. Apply the status update only in Phase 3 close-out.

## Phase 2 — End-of-run final sweep

After every child finishes and the feature branch is in a green state vs the Phase 0.5 baseline, spawn 3–4 review agents **in parallel** (one per axis below — prefer per-axis specialists from the agents currently available, default each unfilled axis to `code-reviewer`). Each is scoped to `git diff <main>..HEAD`. Axes:

- **Security** — input validation, auth, secrets, injection, OWASP-relevant concerns.
- **Performance** — re-render control, N+1, bundle size, caching, async correctness. (Skip if the PRD is a pure mechanical refactor with no algorithmic / rendering / I/O changes — say so explicitly.)
- **Architecture / code quality** — separation of concerns, abstractions, reuse, dead code, adherence to the PRD's scope.
- **Cross-cutting concerns** — logging, error handling at boundaries, observability, accessibility.

CRITICAL / HIGH findings route back to a coder. MEDIUM / LOW surface as TODOs.

## Phase 3 — Close out (tracker bookkeeping only — no push, no MR/PR)

Only after **all** of the following are true:

- Every discovered child's acceptance criteria are ticked in its issue file with per-criterion evidence recorded (see "Marking an issue's acceptance criteria") and pass on the feature branch.
- The cumulative test / build / lint result has no new failures vs the Phase 0.5 baseline.
- The final sweep returned READY from every reviewer, with no unresolved CRITICAL / HIGH findings.

Then:

1. Use the adapter's **markStatus** to apply `implemented` to each child and to the parent PRD. If the adapter supports a two-marker model (`implemented` + `to-validate`), apply both to the parent. Remove `ready-for-agent` if the adapter records it. Do NOT close the parent — it stays open for human validation.
2. Use the adapter's **postComment** on the parent PRD with a completion summary: child list with one-line summaries, commit SHA range, final-sweep verdict, outstanding MEDIUM / LOW TODOs.
3. **Print a final summary to the user.** Include:
   - Branch name (clean, committed, NOT pushed)
   - Parent PRD ID + tracker name
   - Child list with per-child status (implemented / failed)
   - Suggested MR/PR title and body (so they can copy-paste when opening it themselves)
   - Outstanding MEDIUM / LOW TODOs

## Acceptance criteria for the implement-prd run

- Current branch was NOT `main` / `master` at invocation time.
- Every discovered child ended its per-phase loop with a READY verdict from its code-review agent.
- All CRITICAL and HIGH findings (per-phase + final sweep) resolved.
- Tests, type-check, and lint on the feature branch have no new failures vs the Phase 0.5 baseline.
- Final-sweep reviewers all returned READY (or the user explicitly accepted outstanding TODOs).
- Tracker bookkeeping (status, comments) applied via the adapter to the parent and every child.
- Branch left clean and committed for the user to push and open the MR/PR themselves.

## Additional requirements

- ALWAYS use the `swat-typescript-best-practices` skill.
- ALWAYS use the `swat-react-best-practices` skill.
- **CRITICAL: rules from `swat-*` skills take precedence over any other skill.**
- Commit per repo at phase boundary (sibling repos are independent — never stage across repos). For a multi-repo PRD, each repo gets its own feature branch.
- Never skip hooks (`--no-verify`) or bypass signing unless the user explicitly asks. Fix hook failures; do not amend across them.
- Tell each spawned coder the exact test command the project uses (`bun run test`, `npm test`, `pytest`, etc.). Generic `bun test` invokes Bun's native runner, which can behave differently from `vitest` / `jest` and produce misleading "pre-existing failure" reports.
