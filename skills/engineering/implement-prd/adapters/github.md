# GitHub adapter for /implement-prd

Uses the `gh` CLI for read/write operations. `gh` must be installed and authenticated.

## fetchParent(argument)

`argument` is a GitHub issue URL (e.g. `https://github.com/owner/repo/issues/123`) or a bare `#<num>` when invoked inside a repo with a GitHub `origin`.

- For a URL: parse `owner/repo` and the issue number.
- For `#<num>`: resolve `owner/repo` from `git remote get-url origin`.

Command: `gh issue view <num> --repo <owner/repo> --json number,title,body`. Return: `{ id: <num>, title, body }`.

## listChildren(parentId)

**Primary discovery — native sub-issues (if the `gh-sub-issue` extension is installed).**

```
gh sub-issue list <parent-num> --repo <owner/repo>
```

If the extension is not installed, query the REST API directly:

```
gh api repos/<owner>/<repo>/issues/<parent-num>/sub_issues
```

**Fallback — body parse.** If neither returns sub-issues, search for issues whose body contains `Parent PRD: #<iid>`:

```
gh issue list --repo <owner/repo> --search "Parent PRD: #<parent-num> in:body" --json number,title,body --state open
```

Warn the user that link backfill is needed and continue.

Return ordered list of `{ id: <num>, title, body }`.

## fetchChildBody(childId)

`gh issue view <num> --repo <owner/repo> --json body`, extract `body`.

## Dep edges

GitHub does not have a first-class "blocked by" link type. Two sources, merge them:

1. **Task-list parse** — if the parent's body uses task-list syntax (`- [ ] #<num>`) and the child appears as a task, treat the order as a hint (not a hard dependency).
2. **Body parse** — the child's `## Blocked by` section is authoritative.

In practice, treat the `## Blocked by` section as the source of truth.

## postComment(issueId, body)

```
gh issue comment <num> --repo <owner/repo> --body "<body>"
```

For multi-line bodies use `--body-file -` and pipe via HEREDOC to preserve formatting.

## markStatus(issueId, statusName)

GitHub uses labels for w5's state vocabulary:

- Apply `implemented` (and `to-validate` on the parent only).
- Remove `ready-for-agent` if present.

Commands:

```
gh issue edit <num> --repo <owner/repo> --add-label implemented --remove-label ready-for-agent
# parent only:
gh issue edit <parent-num> --repo <owner/repo> --add-label implemented --add-label to-validate --remove-label ready-for-agent
```

If a label does not exist on the repo, `gh issue edit` fails. Pre-flight: list repo labels with `gh label list --repo <owner/repo> --json name` and `gh label create <name> --repo <owner/repo>` for any missing label in {implemented, to-validate}. Do not create `ready-for-agent` if it does not exist — its absence just means the remove is a no-op.

Do NOT close the parent — leave it open. The user closes it after validating.
