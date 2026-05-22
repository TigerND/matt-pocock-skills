# Markdown adapter for /implement-prd

Workspace convention (from `docs/agents/issue-tracker.md` at the workspace root): issues and PRDs live as markdown files under `.scratch/<feature-slug>/`. Legacy planning artefacts also live under `spec/<date>-<slug>/`.

Standard layout for a feature:

- PRD: `.scratch/<feature-slug>/PRD.md`
- Children: `.scratch/<feature-slug>/issues/<NN>-<slug>.md` (numbered from `01`)
- Status: a `Status:` line near the top of each file
- Comments: appended at the bottom of each file under a `## Comments` heading

Refer to `docs/agents/triage-labels.md` at the workspace root for the canonical status vocabulary.

## fetchParent(argument)

`argument` may be:

- A directory like `.scratch/<slug>/` → the PRD is `<argument>/PRD.md`.
- A file like `.scratch/<slug>/PRD.md` → use it directly.
- A legacy dir like `spec/<date>-<slug>/` → look for `PRD.md`; if absent, use the most recent top-level `*.md`.

Read the file with the Read tool. Return: `{ id: <absolute path>, title: <first H1, fallback to filename>, body: <full content> }`.

## listChildren(parentId)

`parentId` is the absolute path of the PRD. Children live in `<parent-dir>/issues/*.md`, sorted by filename (the `NN-` prefix orders them).

For each child file, read the content and return: `{ id: <absolute path>, title: <first H1 or filename>, body: <content> }`.

There is no body-parse fallback for markdown — the directory layout IS the linkage.

## fetchChildBody(childId)

Read the file. Return its content.

## Dep edges

Markdown files express deps only via the `## Blocked by` section. Each item is a child filename or `NN-<slug>` reference. There is no tracker-native edge mechanism — body-parse is authoritative.

## postComment(issueId, body)

Append a new comment entry to the file. If a `## Comments` section does not exist, add one at the end of the file.

Entry format:

```
### <ISO 8601 timestamp> — /implement-prd
<body>
```

Use the Edit tool, not Write — preserve the rest of the file. Read the file first to find the right anchor for the edit.

## markStatus(issueId, statusName)

Update the `Status:` line near the top of the file. The workspace's triage-label vocabulary is the source of truth (see `docs/agents/triage-labels.md`).

For implement-prd close-out:

- On each child: set `Status: implemented`.
- On the parent PRD: set `Status: implemented` AND add or update a `Validation: pending` line if the file uses that convention. If the file does not currently carry a validation marker, leave it as `Status: implemented`.
- If `Status: ready-for-agent` is present anywhere, replace it with `Status: implemented` rather than appending a new line.

Read the file first to discover the exact existing line, then do a tightly-scoped Edit (old_string / new_string).

## What this adapter does NOT do

- No network calls.
- No labels — markdown only has the `Status:` line.
- No MR/PR mechanics — when the orchestrator's close-out summary lists "suggested MR/PR body", the user has no auto-close syntax to add (markdown issues are not closeable by a merge); they just push and open the MR/PR for code-review purposes.
